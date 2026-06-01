# Context Economics Notes

Idea pool for measuring whether cached input savings are enough, or whether agent systems should actively prune stale and irrelevant tool context.

## Core Claim

Cached tokens are cheaper, not free. They still consume context window, can add latency, and can pollute model attention.

Context management should optimize for cost, available working memory, and reasoning quality.

Tool pruning belongs here, but has distinct layers: pruning available tool schemas, pruning current tool outputs, pruning older transcript observations, and avoiding tool calls entirely through deterministic automation.

## Negative Knowledge Is Compressible

When an agent reads a large file and decides it is irrelevant, keeping full contents in every future turn is expensive.

Better representation may be a compact marker:

```text
Read billing/exporter.go lines 1-1000 @abc123. Pruned because it only handles CSV exports and does not affect downgrade credits. Re-open if task expands to billing exports.
```

This preserves useful negative knowledge without carrying full irrelevant source forever.

## Cache Discount vs Context Pruning

Provider prompt caching changes cost math, but it does not eliminate context cost.

Caching helps with repeated input price. Pruning helps with:

- repeated input price, including cached input price
- context window capacity
- attention/salience quality
- latency
- risk of irrelevant code influencing output

Even if cached input is heavily discounted, a large irrelevant read can be worth pruning if many future turns remain.

## Simple Cost Model

Variables:

- `L`: tokens removed from context
- `M`: tokens in replacement marker
- `T`: future agent turns after pruning
- `C_cached`: cached input price per token
- `P_reread`: probability pruned content must be read again
- `R`: cost of re-reading and re-integrating pruned content
- `K`: compaction/pruning overhead

Approximate value:

```text
savings = (L - M) * T * C_cached - P_reread * R - K
```

This ignores attention and latency benefits, so dollar-only savings may understate value.

## Context Garbage Collector Pattern

Harness tracks tool outputs and replaces stale/irrelevant content with structured markers.

Candidate retention rules:

- always keep user requirements
- always keep current plan/decision state
- always keep files edited in current task, or compact to current diff plus relevant surrounding code
- keep validation failures until fixed
- keep product vocabulary and local rules currently in scope
- prune passing validation output
- prune irrelevant file reads with reason markers
- compact long exploration threads into findings
- expire markers when file hash changes

## Cache-Aware Compaction

Compaction has its own cost. If transcript rewriting happens constantly, provider prompt cache hits may drop because prior input changes.

Better pattern: checkpoint compaction in batches.

Possible triggers:

- end of agent turn
- every N tool calls
- context budget threshold
- after validation bundle
- before switching from discovery to implementation
- before final response

Use generational context:

- hot: active files, latest diff, current failures, current plan
- warm: relevant summarized discoveries and pinned decisions
- cold: raw outputs outside context with replay handles
- negative knowledge: compact irrelevant-read markers

Measure both smaller context and cache behavior. Smaller prompt with more cache misses may or may not win depending on future turn count and provider pricing.

## Marker Types

```text
PRUNED_IRRELEVANT path range hash reason reopen_if
PRUNED_SUMMARIZED path range hash summary reopen_if
KEPT_RELEVANT path range hash reason
STALE_MARKER path old_hash new_hash action
```

Markers should be machine-readable enough for harness logic and human-readable enough for agent reasoning.

## Prune Regret

Bad pruning causes re-reads or wrong edits. This needs measurement.

Useful metrics:

- tokens pruned
- future turns affected
- marker tokens retained
- re-read rate
- prune regret rate: pruned content needed later
- wrong edit rate after pruning
- hidden-test pass rate
- latency change
- total billed input with and without caching

## Tool Transcript Management Ideas

### Relevance Ledger

Maintain small ledger of what has been read, why it mattered, why it was ignored, and when to revisit it.

### Evidence Pinning

Allow agent or harness to pin context that should not be pruned: requirements, invariants, edited code, failing diagnostics, API contracts.

### Diff-First Retention

After edits, keep patch/diff and relevant surrounding code instead of entire previous file reads when safe.

### Salience Budget

Give each task a maximum context budget for exploratory reads. Past threshold, harness asks agent to summarize, pin, or prune before continuing.

### Search Result Compaction

Large grep/list outputs should compact to matching paths, match counts, and chosen next files instead of staying as raw output.

### Validation Output Compaction

Passing output disappears. Failing output normalizes into concise grouped diagnostics.

### RTK-Style Tee Recovery

Keep compact output in model context and save full raw output outside context behind replay handle.

This lets pruning and filtering stay reversible. Agent sees enough to act, but can reopen raw evidence when compact output is insufficient.

RTK uses this pattern for command failures and truncated success output.

### Tool Pruning Taxonomy

- tool catalog pruning: reduce available tools/schemas shown to model
- tool routing: select likely tools before call
- tool-output pruning: compact one current observation
- tool-transcript pruning: compact old tool observations in conversation history
- tool-call avoidance: deterministic harness does work without agent turn
- tool-call validation: strict schemas prevent malformed calls

Each layer has different failure mode. Catalog pruning can remove needed capability. Output pruning can remove evidence. Transcript pruning can cause re-read loops. Tool-call avoidance can hide harness behavior. Validation can produce schema-valid but semantically wrong calls.

## Benchmark Harness Idea

Same repo and tasks, different transcript policies:

1. Full transcript retention.
2. Manual summarization by agent.
3. Deterministic context garbage collector with relevance markers.
4. Context garbage collector plus Quiet Validators.

Questions:

- How much do cached input discounts reduce savings from pruning?
- Does pruning improve correctness by improving salience?
- What is break-even turn count for pruning large irrelevant reads?
- How often does pruning cause regret?

## Risks

- wrong relevance decisions remove needed evidence
- markers become too vague to prevent duplicate exploration
- file changes make markers stale
- hidden pruning behavior makes system hard to debug
- compaction summaries can introduce false facts

Best default: never erase; move full raw transcript outside model context, keep replay handles and compact markers inside model context.
