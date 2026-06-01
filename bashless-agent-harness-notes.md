# Bashless Agent Harness Notes

Idea: do not give coding agents raw Bash by default. Give them a small set of safe deterministic tools with structured, token-controlled output.

This can get RTK-like benefits without needing to filter arbitrary terminal output after the fact. If raw shell never enters the system, output can be compact and typed from the beginning.

## Core Claim

Raw Bash is both a security risk and a context-shaping problem.

Agent-friendly systems should expose capabilities, not shells.

Useful line:

> Bash is an escape hatch. Agent tools should be contracts.

## Why This Helps

### Token Control

Purpose-built tools can return compact structured output by design:

- list files with counts and path groups
- search with grouped matches and caps
- read file ranges with hashes and line numbers
- show diffs with semantic grouping
- run validators with silent pass and concise failure
- run tests through scoped harness, not raw runner logs

RTK compresses shell output after command execution. Bashless tools avoid producing noisy shell output in the first place.

### Security

Removing raw Bash reduces:

- arbitrary command execution
- accidental destructive commands
- network exfiltration
- secret/environment dumping
- shell injection
- repo script abuse

Security still requires careful tool design. A “run task” tool can become Bash by another name if tasks are unconstrained.

### Determinism

Focused tools can enforce:

- output caps
- stable formats
- path sandboxing
- read/write permissions
- replay handles for full output
- automatic validation selection
- audit logs

## Proposed Tool Surface

### Read-Only Discovery

- `list_paths(root, depth, filters)`
- `find_files(patterns, roots)`
- `search_text(query, roots, caps)`
- `read_file(path, range, mode)`
- `inspect_symbols(path)` where language support exists
- `show_git_status()` compact, no shell
- `show_diff(paths)` compact with full diff handle

### Mutation

- patch-only file edits
- create/delete/move through explicit patch operations
- no arbitrary file rewrite scripts by default
- generated-file updates only through approved tasks

### Validation

- `validate_changed()`
- `validate_package(package)`
- `validate_contract(contract)`
- `validate_migration()`

Default should be Quiet Validators at turn end, not manual validation calls.

### Task Runner

Use whitelisted tasks, for example through Mise, but treat task definitions as privileged.

Rules:

- agent can run approved tasks
- agent cannot modify task definitions without permission
- tasks declare inputs, outputs, network policy, write policy, and output parser
- task output is structured and capped
- raw output saved outside context with replay handle

### Escape Hatch

Some work needs raw shell. Keep Bash as permissioned break-glass:

- disabled by default
- requires user approval or trusted mode
- command preview and risk classification
- network/destructive detection
- output still filtered/capped

## Relationship To RTK

RTK is valuable when agents have shell access. It intercepts and filters common shell commands.

Bashless harness moves one layer earlier:

- RTK: raw shell command → filtered output
- Bashless tools: typed capability → structured output

These can coexist. RTK can cover escape-hatch shell commands or legacy agent environments. Bashless harness is stronger when tool platform can be controlled.

## Tool Pruning Alignment

Bashless harness makes tool pruning easier because tools are already narrow contracts.

Instead of exposing one universal Bash tool, expose a small active tool set:

- discovery tools
- patch tools
- validation tools
- domain/package context tools
- approved task runner

Then prune/gate by task phase:

- discovery phase: list/search/read
- implementation phase: read/patch/diff
- validation phase: quiet validation reports
- review phase: diff/status/summary

This reduces schema tokens and bad affordances.

## Context Compaction Strategy

Compaction can hurt prompt caching if it rewrites prior conversation every turn. Avoid constant churn.

Better: checkpoint compaction at stable intervals.

Possible triggers:

- end of agent turn
- every N tool calls
- context budget threshold
- after validation pass/fail bundle
- before plan-to-implementation transition
- before final response

Use generational context:

- **hot**: current task, plan, active files, failing diagnostics, latest diff
- **warm**: summarized relevant discoveries, pinned decisions
- **cold**: raw tool outputs outside model context with replay handles
- **negative knowledge**: compact markers for irrelevant reads

Goal: minimize cache misses while still retiring stale context before it pollutes later reasoning.

## Cache-Aware Compaction

Provider prompt caching often rewards stable prefixes. If orchestrator rewrites old messages constantly, cache hits can drop.

Principles:

- keep system/developer instructions stable
- keep repository map/vocabulary stable during run
- append raw tool outputs during active exploration
- compact in batches, not after every tiny tool call
- keep compacted summaries stable once created
- store raw outputs externally by content hash
- prefer append-only markers when API/history model allows

Benchmark needs both dollar cost and cache behavior. Smaller context with worse cache hit may or may not win depending on turn count and provider pricing.

## Risks

- missing tool capability blocks legitimate work
- agent may need shell for unexpected diagnosis
- approved task runner can become indirect arbitrary execution
- tool output may hide details needed for repair
- over-pruned tool catalog can reduce agency
- building many tools becomes maintenance burden

Good default: start with small universal safe tools, then add deterministic tasks only when repeated agent workflow proves need.

## Benchmark Harness Idea

Compare:

1. Raw Bash available.
2. Bash available with RTK-style output filtering.
3. No Bash; focused deterministic tools only.
4. No Bash plus Quiet Validators and checkpoint context compaction.
5. Focused tools plus permissioned Bash escape hatch.

Metrics:

- total/cached input tokens
- output tokens
- tool-call count
- full-context turns avoided
- cache hit/miss rate
- security/risk events
- failed command rate
- blocked-task rate
- hidden-test pass rate
- user approvals required

Primary score remains task correctness. Security and cost wins only matter if system can still complete realistic work.
