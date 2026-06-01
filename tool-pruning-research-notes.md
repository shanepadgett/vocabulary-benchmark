# Tool Pruning Research Notes

Tool pruning is overloaded. It can mean pruning available tools, pruning current tool outputs, pruning past tool transcripts, or avoiding tool calls entirely through deterministic automation.

Sources researched:

- ToolRet: https://aclanthology.org/2025.findings-acl.1258/
- ToolScope: https://arxiv.org/abs/2510.20036
- Tool Attention: https://arxiv.org/html/2604.21816
- Squeez / task-conditioned tool-output pruning: https://arxiv.org/abs/2604.04979
- The Complexity Trap / observation masking: https://arxiv.org/html/2508.21433v2
- Pi context-prune: https://github.com/championswimmer/pi-context-prune
- Gorilla / APIBench: https://gorilla.cs.berkeley.edu/leaderboard
- Gorilla paper: https://proceedings.neurips.cc/paper_files/paper/2024/hash/e4c61f578ff07830f5c37378dd3ecb0d-Abstract-Conference.html
- OpenAI Structured Outputs: https://developers.openai.com/api/docs/guides/structured-outputs
- Claude strict tool use: https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use
- RTK: https://github.com/rtk-ai/rtk

## Main Distinction

Do not use one bucket called “tool pruning.” Split by lifecycle stage.

1. **Tool catalog pruning**: reduce tools/schemas shown to model.
2. **Tool routing/retrieval**: select likely tools before call.
3. **Tool-output pruning**: compress one tool result before it enters context.
4. **Tool-transcript pruning**: compact or remove older tool calls/results already in conversation history.
5. **Tool-call avoidance**: deterministic harness does work without agent spending a tool turn.
6. **Tool-call validation**: strict schemas/guards ensure calls are syntactically valid.

RTK mostly fits **tool-output pruning**. Quiet Validators fit **tool-call avoidance**. Context GC fits **tool-transcript pruning**.

## Layer 1: Tool Catalog Pruning

Large tool catalogs spend schema tokens and can hurt tool selection. Tool retrieval benchmarks like ToolRet evaluate finding relevant tools from large tool sets. ToolScope and Tool Attention explore filtering/merging/routing tool catalogs before exposing tools to model.

Benefits:

- fewer schema tokens
- less tool-choice confusion
- lower latency and first-token time
- fewer hallucinated/unavailable calls

Risk:

- false-negative pruning removes needed tool
- stale tool index
- similar tools confuse router
- missing schema details cause bad arguments

Metrics:

- required-tool recall@k
- sufficiency/completeness@k
- active tool count
- schema tokens
- hallucinated unavailable tool calls
- end-to-end task pass rate

## Layer 2: Tool Output Pruning

Tool-output pruning filters current observation before model sees it. RTK does this for CLI output. Squeez frames this as task-conditioned tool-output pruning: given task and raw output, keep smallest evidence span needed.

Benefits:

- fewer output tokens
- less noise from logs/progress/passing tests
- better salience for actionable failures

Risk:

- overcompression drops exact evidence
- summaries can introduce false facts
- truncated stack traces can hide root cause
- task-conditioned filter can be wrong when task changes

Metrics:

- output token reduction
- evidence recall/F1
- exact-span preservation
- downstream solve rate
- raw-output recovery usage

## Layer 3: Tool Transcript Pruning

Transcript pruning compacts older tool observations after they have served their purpose. Research around observation masking/context compaction suggests simple masking can reduce cost without hurting task success in coding-agent settings.

This aligns with our negative-knowledge compression idea:

```text
Read path @hash. Pruned because irrelevant to current task. Reopen if task expands to X.
```

Benefits:

- cached tokens still drop from future turns
- context window frees up
- irrelevant evidence stops competing for attention
- stale tool output can be marked with hash/provenance

Risk:

- prune regret: needed detail removed
- invalid tool-use/tool-result history for APIs that require pairing
- stale summaries after file changes
- agent loops by re-reading pruned content

Metrics:

- total/cached input tokens
- context occupancy
- pruned token count
- marker token count
- re-read rate
- prune regret rate
- solve rate

## Layer 4: Tool-Call Avoidance

Quiet Validators avoid tool calls entirely. This is different from pruning output after command runs.

Manual validation costs at least one full-context turn per command. Quiet validation runs outside conversation at turn end and only injects bundled failures.

Benefits:

- no agent turn for passing validation
- no raw passing output in context
- one bundled failure payload instead of many tool outputs
- global instructions shrink to one rule

Risk:

- harness becomes hidden magic
- scoped validation misses cross-package regressions
- false positives annoy agent/user
- benchmark may measure harness quality more than repo quality

Metrics:

- full-context turns avoided
- validation output tokens suppressed
- failures caught before final answer
- false positive/negative rate
- hidden-test pass rate

## Layer 5: Tool-Call Validation

Strict schemas are not pruning, but they reduce wasted repair turns from malformed tool calls. OpenAI Structured Outputs and Claude strict tool use represent this layer.

Benefit:

- valid tool names and schema-shaped inputs

Risk:

- schema-valid can still be semantically wrong
- strict schemas can force retries if schema does not match real task need

Metrics:

- schema-valid rate
- semantic-correct rate
- retry count
- failed tool calls

## Benchmark Implications

Tool pruning should become separate benchmark family under deterministic agent tooling / context economics.

Possible variants:

1. Full tool catalog, raw outputs, full transcript.
2. Tool catalog pruning/routing only.
3. Tool-output pruning only.
4. Tool-transcript pruning only.
5. Quiet Validators / tool-call avoidance only.
6. Combined agent-optimized harness.

Primary score must stay task correctness. Token savings without evidence recall is bad compression.

Good benchmark artifact set:

- available tools/schemas per turn
- selected tools
- raw tool outputs
- pruned outputs
- transcript markers/summaries
- replay handles
- prompt-token/cached-token logs
- final patch and test result

## Key Takeaways

- RTK is tool-output pruning, not full tool pruning.
- Quiet Validators are stronger than output pruning for validations because they avoid tool turns.
- Context GC is transcript pruning, not output filtering.
- Tool catalog pruning needs high recall more than high compression.
- Output/transcript pruning needs provenance and recovery handles.
- Compression must be honest about parser confidence.
