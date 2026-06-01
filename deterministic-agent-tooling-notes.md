# Deterministic Agent Tooling Notes

Idea pool for repository tooling that gives agents deterministic capability without spending repeated instruction or validation turns.

## Core Claim

Agent-friendly repositories should move repeated workflow memory out of prompts and into deterministic tools.

Manual validation is expensive because each agent tool turn resends the working context. If the context is 80k-100k tokens, every separate lint/typecheck/test command can spend that input again before any useful new reasoning happens.

Quiet validation changes the economics:

- passing validation produces no agent turn and no log dump
- failing validation produces one bundled, concise failure report
- agent instructions shrink to one rule: never run validations yourself; trust the harness

This is direct token savings, not subtle model-behavior speculation.

RTK (Rust Token Killer) is related prior art: it rewrites shell commands through agent hooks and filters command output before it reaches model context. Quiet Validators go one step further for validation by eliminating agent-initiated validation turns entirely.

## Quiet Validators Pattern

Quiet Validators run under the hood when the agent tries to end its turn.

They select deterministic validators from changed files, paths, packages, and configured rules.

They report only failures and useful hints.

Good failure payload:

- validator name
- affected package/path
- concise error summary
- relevant file/line references
- expected behavior or rule violated
- replay command for humans/debugging

Passing output should stay silent or near-silent.

## Deterministic Tooling Ideas

### 1. Path-Aware Context Gates

When agent reads or edits files under a package/domain path, inject only relevant local rules.

Example: touching `billing/credits/**` injects credit/refund/adjustment vocabulary and billing validation rules.

Goal: avoid global instruction bloat and avoid agents greedily reading every local instructions file.

### 2. Intent-to-Domain Router

Before discovery, map prompt nouns to likely domains using product vocabulary.

Example: “downgrade”, “prorated credit”, “next invoice” maps to subscriptions, billing credits, invoicing.

Output should be small: likely domains, key paths, and terms to avoid.

This is deterministic lexical routing, not broad vector retrieval.

### 3. Vocabulary Guard

Validator checks code, docs, API routes, tests, and schema for banned synonyms or overloaded product terms.

Example: fail if new customer-facing behavior introduces “rebate” when product vocabulary requires “credit”.

This turns vocabulary from style guidance into enforceable architecture.

### 4. Boundary Guard

Validator checks import direction, domain ownership, and forbidden cross-context access.

Failure should explain correct boundary path, not just say import forbidden.

This prevents agents from taking cheap wrong shortcuts when under context pressure.

### 5. Impact-Aware Validation Router

Changed files map to validation DAG:

- format/lint for touched files
- typecheck for affected package
- unit tests for affected package
- contract tests for changed routes or API schemas
- migration tests for schema changes
- cross-domain tests for known dependency edges

Goal: run enough validation deterministically without asking agent to choose commands.

### 6. Failure Normalizer

Convert noisy tool output into structured diagnostics.

Group repeated failures, remove passing sections, trim stack traces to relevant frames, and rank likely root causes.

This protects context window from logs.

### 7. Dependency API Guard

Detect likely misuse of package APIs against installed versions.

When error occurs, surface only relevant version-specific docs or local examples.

Goal: avoid loading full docs before any sign they are needed.

### 8. Schema/API Contract Guard

Detect when code changes imply missing schema migrations, OpenAPI updates, generated client updates, or contract tests.

Examples:

- model field added without migration
- route response changed without API contract update
- enum added without serializer/parser update

### 9. Scope Sentinel

Compare task intent domains to changed files.

Warn when agent edits far outside expected domains or changes too many unrelated files.

This should be advisory unless rule is certain. Cross-context tasks are real.

### 10. Generated Architecture Map

Maintain small generated maps:

- domain paths
- public APIs
- database tables
- route ownership
- test commands
- package dependencies

Agents can consume map snippets instead of exploring entire repo tree.

### 11. Scenario Catalog

Provide named product scenarios as deterministic fixtures.

Example: `delinquent account with failed payment attempts`, `active subscription on retired price`, `downgrade scheduled at renewal`.

This helps tests and agent reasoning use same product vocabulary.

### 12. Documentation Freshness Guard

Validate local agent docs, vocabulary files, architecture maps, and command docs against source.

Stale docs are worse than missing docs because agents trust them.

### 13. Environment Preflight

Run dependency/setup checks once per session outside agent context.

Surface only actionable blockers.

This avoids agents burning turns discovering missing environment state.

### 14. Quiet Formatting and Safe Autofix

Formatting can run automatically because it should not change product behavior.

Other autofixes need caution. Hidden behavior-changing fixes can mask agent errors and make benchmark results harder to interpret.

### 15. Context Garbage Collector

Prune old tool outputs from model context and replace them with compact relevance markers.

Example: a thousand-line irrelevant file read becomes one marker explaining what was read, why it is not relevant to current task, file hash, and when to reopen it.

This complements Quiet Validators. Quiet Validators prevent needless validation output from entering context. Context GC removes or compacts exploratory output that already entered context.

Detailed ideas live in `context-economics-notes.md`.

### 16. RTK-Style Tool Output Proxy

Intercept shell commands and replace raw terminal output with agent-shaped output.

Useful patterns from RTK:

- command rewrite through hooks/plugins
- failures-only test output
- grouped lint/type errors
- deduplicated logs
- structured JSON parsing when available
- tee full raw output outside context with replay handle
- token savings tracking

This is complementary to Quiet Validators. RTK-style proxy reduces output from commands agents run. Quiet Validators reduce need for agents to run validation commands at all.

### 17. Tool Catalog Pruner

Expose only relevant tools and schemas for current task/domain.

This can save schema tokens and reduce tool-choice confusion, but recall matters more than compression. If needed tool is pruned out, agent cannot recover unless harness supports fallback or lazy loading.

Good pattern: small default tool set, domain/task router, explicit “request more tools” escape hatch, and metrics for required-tool recall.

### 18. Bashless Tool Surface

Remove raw Bash from default agent capability. Provide focused deterministic tools for list/search/read/diff/patch/status/validation and a whitelisted task runner for approved commands.

This gets RTK-like output control by avoiding noisy shell output rather than filtering it after execution. It also improves security by reducing arbitrary command execution.

Detailed ideas live in `bashless-agent-harness-notes.md`.

## Design Principles

- deterministic over probabilistic
- scoped over global
- silent on pass
- concise on fail
- replayable by human command
- visible in logs outside agent context
- no hidden product decisions
- no broad context injection
- no automatic behavior-changing fixes unless explicitly allowed
- parser confidence must be visible when output is compacted

## Metrics

- agent turns saved
- full-context resends avoided
- validation output tokens suppressed
- bundled failure reports versus separate tool outputs
- pruned tool-output tokens
- full-context turns avoided by pruning
- false positive rate
- false negative rate
- scoped validation hit rate
- package-local context injection precision
- final correctness and hidden-test pass rate

## Risks

- harness becomes hidden framework magic
- stale rules mislead agents
- over-eager context injection bloats context
- scoped validation misses cross-domain regressions
- false positives train agents to ignore harness
- benchmark accidentally measures harness quality more than repository quality
