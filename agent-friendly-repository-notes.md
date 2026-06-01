# Agent-Friendly Repository Notes

Idea pool for what makes a repository cheaper and safer for agents to understand and modify.

Core idea: agent effectiveness is shaped by repository legibility. The repository itself is part of context engineering.

## Repository as Retrieval System

Agents usually begin with language-driven search: list files, inspect names, grep task nouns, open likely files, then infer behavior.

This means source layout, names, symbols, schema, tests, and docs form the first retrieval system before any external RAG layer exists.

Useful phrases:

- Source tree is the first RAG index.
- Vocabulary is compression for humans and agents.
- Every dependency imports vocabulary.
- Agent cost grows with semantic hop count between user intent and edit location.

## Legibility Axes

### Vocabulary Alignment

User/product nouns match code, paths, database schema, tests, API routes, logs, and docs.

Anti-patterns:

- synonyms for same product concept
- same word meaning multiple concepts
- generic names: manager, processor, handler, service, data, item
- abbreviations that only current team knows
- database names that drift from implementation names

### Lexical Locality

Related product words cluster near related implementation.

Good lexical locality means searching task terms returns correct files high in results. Bad lexical locality means correct behavior hides behind unrelated technical names.

Potential static metric: for each benchmark task, search task nouns and measure whether correct files appear in top N results.

### Change Locality

Common product changes touch few coherent locations.

This is not “small files good, big files bad.” It is whether expected change scope maps to bounded code and tests instead of scattering across unrelated layers.

### Behavioral Explicitness

Important control flow, side effects, data transitions, error paths, and persistence behavior are visible in source.

Things that reduce explicitness:

- reflection
- decorators/annotations that trigger hidden behavior
- ORM lifecycle hooks
- framework conventions with hidden entry points
- event listeners with unclear subscribers
- dependency injection graphs that obscure concrete behavior
- inheritance-heavy template methods
- monkey patching or runtime method generation

Explicitness question: can agent see what happens next from call site and nearby code, or must it know framework magic?

### Boundary Clarity

Ownership of behavior is obvious.

Helpful traits:

- product-owned modules
- narrow public APIs
- directional imports
- no circular dependencies
- no shared/common dumping ground
- generated code isolated from editable code

### Data Legibility

Database schema speaks same product language as code.

Helpful traits:

- aligned table and column names
- explicit constraints for domain invariants
- enums/statuses named with product vocabulary
- migrations that state product intent
- seed data named around real scenarios
- clear distinction between persisted state and derived state

### Test Legibility

Tests teach behavior using product vocabulary.

Helpful traits:

- tests near owned behavior where style allows
- behavior names in test descriptions
- fixtures named by product scenarios
- fast deterministic test commands
- hidden tests matching public product spec
- failure messages that point to product expectation

### Runtime Reproducibility

Agents need cheap feedback loops.

Helpful traits:

- one-command setup
- one-command test
- deterministic clocks/randomness
- local fake external services
- stable seed data
- documented environment variables
- fast enough tests that agent will run them often

### Deterministic Agent Harness

Agents should not have to remember every validation and context-loading rule. The repository can provide deterministic rails that run at known moments and report only useful signal.

Quiet Validators pattern: when agent tries to end its turn, harness runs configured validators under the hood based on changed files and paths. Agent instruction can shrink to: never run validations yourself; trust the harness.

This saves full agent turns. Manual lint/typecheck/test commands resend the current context each time. Quiet validators run outside the conversation and only enter context when failures need repair.

Helpful traits:

- detect changed package/module and run scoped validation automatically
- run lint/typecheck/tests through quiet scripts
- suppress passing output
- show only failures and minimal debugging context
- map changed files to likely test targets
- inject package-local instructions when agent reads or edits files in that package
- keep all automatic behavior replayable and visible in logs

Important distinction: validation can be silent on success, but harness behavior should not be mysterious. Agent and human should be able to inspect what ran and why.

Risks:

- hidden harness behavior can become another form of magic
- over-eager context injection can bloat context
- scoped validation can miss cross-package failures
- automatic fixes can mask agent mistakes and weaken benchmark signal

Good default: deterministic read-only validation, silent pass, concise bundled fail, explicit replay command.

Detailed ideas live in `deterministic-agent-tooling-notes.md`.

### Dependency Legibility

Packages impose context tax. New, large, magical, or version-fragmented dependencies require docs before agent can safely edit.

Helpful traits:

- small direct dependency surface
- mature stable APIs
- pinned versions
- lockfile committed
- package usage concentrated behind clear product-owned seams only when seam has real purpose
- version-specific docs available locally or through configured docs tooling

Risk: wrappers can help isolate churn, but pointless wrappers add semantic hops and make repo less legible.

### Instruction Legibility

Agent-facing instructions should be short, current, and close to source of truth.

Helpful artifacts:

- root agent instructions with commands and repo rules
- product vocabulary file
- architecture map showing where product capabilities live
- package-version docs for APIs the model may not know
- local examples for common change patterns

Docs should not become second implementation. Prefer generated or source-adjacent docs where possible.

Deterministic context injection can reduce global instruction bloat. Instead of telling every agent “if you enter package X, read Y,” the harness can detect package access and provide package-local rules only when relevant.

## Possible Metrics

- discovery tokens before first edit
- files read before first edit
- searches/tool calls before first edit
- search precision for task nouns
- semantic hop count from task prompt to edit location
- files touched per task
- wrong-context edits
- test attempts before pass
- external documentation tokens loaded
- dependency/package docs consulted
- validation output tokens
- unnecessary validation commands avoided
- automatic scoped validation hit rate
- package-local context injection precision
- hidden-test pass rate
- elapsed time

## Benchmark Harness Ideas

### Magic vs Explicit Workflow

Same language and product behavior. One variant uses explicit application workflows. Another uses hidden framework/ORM hooks, listeners, and convention-heavy dispatch.

Question: does visible control flow reduce discovery cost and wrong edits?

### Dependency Surface Tax

Same product behavior. One variant uses minimal standard-library or stable dependencies. Another uses broad package ecosystem with current-version APIs.

Question: how much context tax comes from learning package surfaces before editing product code?

### Agent Instruction Surface

Same repository. Run tasks with and without concise agent-facing artifacts: vocabulary file, architecture map, commands, package docs.

Question: which docs reduce discovery cost without bloating context?

### Deterministic Validation Harness

Same repository and tasks. One variant relies on agent instructions to run lint/typecheck/tests manually. Another automatically runs scoped validation when changed files match package/module rules, suppresses passing output, and reports concise failures.

Question: does deterministic validation reduce tokens and improve correctness versus asking agents to remember validation workflow?

### Deterministic Context Injection

Same repository and tasks. One variant relies on global instructions telling agents to find package-local docs. Another injects package-local context when agent reads or edits files under matching paths.

Question: does path-aware context injection reduce missed rules without dumping all package instructions into every task?

### Test Feedback Quality

Same product behavior. Compare fast deterministic tests with slow/flaky/opaque tests.

Question: do better feedback loops improve correctness and reduce repair tokens?

### Search Discriminability

Create controlled vocabulary variants where task nouns are unique, overloaded, or absent from paths/symbols/schema.

Question: how much does lexical search quality predict agent cost?

## Open Questions

- Can static lexical metrics predict agent token usage before running agents?
- Is dependency count less important than dependency churn and magic?
- Does local package documentation outperform MCP retrieval for repeat benchmark tasks?
- What is right abstraction budget before indirection costs more than duplication?
- How much agent instruction is enough before docs become context bloat?
- How much validation should run automatically before harness cost exceeds token savings?
- Can path-aware instruction injection stay precise enough to help without becoming hidden magic?
