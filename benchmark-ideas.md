# Benchmark Ideas

These are test harness concepts. Each harness asks what part of repository legibility changes agent effectiveness.

## Harness 1: Vocabulary and Lexical Locality

Question: holding language, framework, dependencies, and product behavior constant, does vocabulary alignment reduce agent cost?

Variants:

1. Layered implementation with realistic vocabulary drift.
2. Layered implementation with strong product vocabulary alignment.
3. Vertical-slice implementation with strong product vocabulary alignment.

What this isolates:

- vocabulary alignment
- lexical locality
- architecture locality

Primary measures:

- tokens before first edit
- files read before first edit
- searches/tool calls before first edit
- wrong-context edits
- correctness against same behavior tests

Why this matters: this is cleanest first proof. It avoids language/ecosystem noise and makes result harder to dismiss.

## Harness 2: Explicitness and Ecosystem Choices

Question: holding product behavior constant, do explicit language/framework choices reduce agent discovery and repair cost?

Possible variants:

1. Go service with explicit workflows and standard-library-heavy implementation.
2. TypeScript service with explicit workflows and minimal framework magic.
3. TypeScript service using more ecosystem-heavy framework conventions.
4. Java/Spring-style layered implementation with DI, annotations, and indirection.
5. Rails-style convention-heavy implementation.

What this isolates imperfectly:

- language explicitness
- framework magic
- dependency/ecosystem variance
- hidden lifecycle behavior
- abstraction density

This harness is harder to interpret than vocabulary harness. Language, framework, idiom, and training distribution are tangled. It still matters because enterprise teams choose stacks, not abstract variables.

## Harness 3: Agent-Optimized Reference Architecture

Question: what happens when multiple legibility axes are optimized together?

Candidate optimized implementation:

- strong product vocabulary
- vertical slices around product nouns
- aligned database schema
- explicit workflows
- local tests near behavior
- low framework magic
- stable scripts and reproducible setup

This harness should not be first proof. It is endgame comparison after individual axes are better understood.

## Harness 4: Dependency Surface Tax

Question: holding product behavior constant, how much do package choices and external API surfaces increase agent context cost?

Possible variants:

1. Minimal standard-library-heavy implementation.
2. Stable mature dependency implementation.
3. Framework/package-heavy implementation using current-version APIs.

Primary measures:

- external docs tokens loaded
- package docs consulted
- wrong API usage
- setup/build failures
- total repair attempts

This harness tests whether limiting package surface improves agent effectiveness because agents do not reliably learn new APIs dynamically without spending context.

## Harness 5: Instruction Surface

Question: which repo-provided context artifacts help agents without bloating context?

Possible variants against same codebase:

1. No special agent docs.
2. Commands and setup only.
3. Product vocabulary only.
4. Vocabulary plus architecture map.
5. Vocabulary plus architecture map plus package-version docs.

Primary measures:

- discovery tokens
- files read before edit
- wrong-context edits
- docs tokens consumed
- correctness

This harness treats docs, AGENTS files, vocabulary files, and package docs as repository legibility tools rather than prompt tricks.

## Harness 6: Deterministic Agent Harness / Quiet Validators

Question: can deterministic repository tooling replace instruction bloat and reduce validation tokens?

Possible variants against same codebase:

1. Agent is told to run validation manually.
2. Agent has one validation command but must choose when to run it.
3. Quiet Validators run under the hood when the agent tries to end its turn, selecting scoped validation from changed files/paths.
4. Harness also injects package-local instructions when agent reads or edits files under matching paths.

Primary measures:

- validation tokens shown to agent
- full-context validation turns avoided
- unnecessary validation runs
- missed validation failures
- time to first useful failure signal
- hidden-test pass rate
- final correctness

Design rule: passing validation should be silent or near-silent. Failing validation should report one bundled, actionable failure payload. Harness behavior should be replayable so it does not become hidden magic.

## Harness 7: Context Pruning and Transcript Economics

Question: are cached input discounts enough, or should agent systems prune irrelevant tool context from future turns?

Possible variants against same codebase:

1. Full tool transcript retained.
2. Agent manually summarizes old context.
3. Deterministic context garbage collector replaces irrelevant reads with relevance markers.
4. Context garbage collector plus Quiet Validators.

Primary measures:

- total input tokens
- cached versus uncached input tokens where provider exposes them
- context window occupancy
- pruned token count
- marker token count
- re-read rate
- prune regret rate
- latency
- correctness

Design rule: full raw outputs should remain available outside model context by replay handle or log. Pruning should reduce model context, not destroy evidence.

## Harness 8: RTK-Style Tool Output Filtering

Question: how much does deterministic command-output filtering save compared with raw terminal output or prompt-level guidance?

Possible variants against same codebase:

1. Raw shell command output.
2. Agent instructed to prefer compact commands/scripts.
3. Hook/plugin rewrites commands to RTK-style filtered equivalents.
4. Project-local filters tuned to repository tooling.

Primary measures:

- output tokens shown to agent
- raw-output recovery usage
- parser degradation rate
- wrong fixes caused by overcompression
- validation/test repair tokens
- final correctness

Design rule: compact output must preserve exit codes and provide raw-output recovery handles. Filter failures should degrade honestly, not hide uncertainty.

## Harness 9: Tool Pruning Lifecycle

Question: which kind of tool pruning helps agents without removing needed capability or evidence?

Variants:

1. Full tool catalog, raw outputs, full transcript.
2. Tool catalog pruning/routing only.
3. Tool-output pruning only.
4. Tool-transcript pruning only.
5. Quiet Validators / tool-call avoidance only.
6. Combined optimized harness.

Primary measures:

- task correctness
- required-tool recall@k
- schema tokens
- output tokens
- cached and uncached input tokens
- evidence recall from pruned outputs
- re-read/prune-regret rate
- failed or hallucinated tool calls
- full-context turns avoided

Design rule: optimize for correct task completion first. Token savings that removes required tool access or evidence should count as failure, not success.

## Harness 10: Bashless Agent Harness

Question: can focused deterministic tools replace raw Bash while improving token control and security?

Variants:

1. Raw Bash available.
2. Bash with RTK-style output filtering.
3. No Bash; focused deterministic tools only.
4. No Bash plus Quiet Validators and checkpoint context compaction.
5. Focused tools plus permissioned Bash escape hatch.

Primary measures:

- task correctness
- total/cached input tokens
- output tokens
- tool-call count
- cache hit/miss rate
- failed command rate
- blocked-task rate
- user approvals required
- security/risk events
- hidden-test pass rate

Design rule: focused tools must stay capable enough for realistic coding tasks. A secure harness that blocks normal work is not agent-friendly.

## Paper/Blog Shape

This can be one paper if framed as repository legibility, with vocabulary/locality as first measured axis and explicitness as follow-on or secondary harness.

Risk: one paper with too many variables becomes easy to dismiss.

Safer structure:

1. Present repository legibility as big thesis.
2. Run rigorous vocabulary/locality benchmark as core evidence.
3. Include explicitness/ecosystem benchmark as exploratory or follow-up section if time permits.
4. Avoid declaring universal “best architecture” from one combined comparison.
