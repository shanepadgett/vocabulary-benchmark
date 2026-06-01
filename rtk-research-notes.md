# RTK Research Notes

RTK here appears to mean **Rust Token Killer**: a CLI proxy that filters and compresses command outputs before they enter an LLM agent context.

Sources:

- https://github.com/rtk-ai/rtk
- https://raw.githubusercontent.com/rtk-ai/rtk/master/README.md
- https://raw.githubusercontent.com/rtk-ai/rtk/master/docs/contributing/TECHNICAL.md
- https://raw.githubusercontent.com/rtk-ai/rtk/master/docs/contributing/ARCHITECTURE.md
- https://raw.githubusercontent.com/rtk-ai/rtk/master/src/core/README.md
- https://raw.githubusercontent.com/rtk-ai/rtk/master/src/discover/README.md
- https://raw.githubusercontent.com/rtk-ai/rtk/master/src/learn/README.md
- https://raw.githubusercontent.com/rtk-ai/rtk/master/src/parser/README.md

## What RTK Does

RTK sits between an AI coding agent and CLI tools. It rewrites commands like `git status` to `rtk git status`, runs underlying tool, filters output, preserves exit code, and tracks estimated token savings.

Claimed behavior from docs:

- 60-90% token reduction on common dev commands.
- <10ms typical overhead.
- command output filtering across git, JS/TS, Python, Go, Ruby, Rust, cloud/container/system tools.
- hook/plugin integrations for agents that support command interception.
- prompt-level fallback for agents without command rewrite hooks.

RTK strategies:

- smart filtering
- grouping
- truncation
- deduplication
- failures-only test output
- structure-only JSON summaries
- code filtering levels, including aggressive signature/body stripping
- state-machine parsing for test output
- NDJSON parsing for Go test output

## Important Insight For Our Work

RTK strongly supports the broader idea that **agent context should be engineered before it reaches the model**.

It validates several themes we are already circling:

- deterministic hooks beat prompt reminders
- raw terminal output is bad agent context
- passing test output is low-value context
- failure output should be concise and actionable
- full raw evidence can live outside model context behind a replay handle
- token savings need instrumentation, not vibes

Useful line:

> Human terminal UX is not agent context UX.

## Hook Beats Instruction

RTK docs distinguish full hook/plugin integrations from rules-file integrations.

Full hook/plugin integrations rewrite commands before execution. Rules-file integrations only ask agent to prefer RTK.

This maps directly to our deterministic tooling thesis:

- prompt rule: agent must remember
- hook/tooling: system guarantees behavior

RTK calls transparent rewrite “100% adoption” where supported. Prompt-level integrations are guidance only.

## Tee Recovery Matches Context GC

RTK saves raw unfiltered output to a tee file on failure and prints a compact hint like `[full output: path]`.

This is same shape as our context-pruning rule:

- keep compact signal in model context
- keep full evidence outside model context
- provide replay handle when details are needed

RTK also supports forced tee hints for truncated successful output, including direct tail offsets for omitted list sections.

This strengthens our principle:

> Pruning should reduce model context, not destroy evidence.

## Analytics Matter

RTK tracks commands in SQLite:

- original command
- rewritten command
- project path
- raw-output token estimate
- filtered-output token estimate
- saved tokens
- savings percent
- execution time

It also has `gain`, `discover`, and session analysis features.

Insight: our benchmark harness should treat instrumentation as first-class product, not afterthought.

## Learn/Discover Pattern

RTK `discover` scans prior agent sessions to find commands that could have been rewritten. RTK `learn` detects recurring fail-then-succeed command corrections and can generate CLI correction rules.

Useful idea for us:

- mine agent transcripts for repeated waste patterns
- convert repeated waste into deterministic rules
- validate whether new rules reduce future token spend

Potential extension:

- learn repeated wrong-domain edits
- learn repeated vocabulary drift
- learn repeated package-local rule misses
- learn repeated validation command mistakes

## Parser Tiering Is Important

RTK parser docs define graceful degradation:

1. Full structured parsing.
2. Degraded partial parsing with warning.
3. Passthrough/truncated raw output with error marker.

This is good pattern for our failure normalizer and quiet validators. It avoids false confidence when parser cannot understand output.

Rule:

> Compact output must be honest about parser confidence.

## Where RTK Stops

RTK is aligned, but it does not cover whole problem.

Limitations relative to our ideas:

- It filters command output; it does not improve repository vocabulary.
- It does not eliminate validation turns if agent still chooses to run validations manually.
- It does not automatically run validators at turn end like Quiet Validators.
- It mostly works through shell command interception; built-in Read/Grep/Glob tools can bypass it.
- It does not manage transcript lifecycle after context has already entered model window.
- It is generic tool-output compression, not product-domain-aware context routing.

So RTK is strong prior art for **tool-output compression** and **hook-based deterministic context shaping**, but not replacement for repository legibility, Quiet Validators, or context garbage collection.

## Benchmark Implications

Possible harness:

1. Raw command output.
2. Agent instructed to use compact commands.
3. RTK-style deterministic command rewrite/filtering.
4. Quiet Validators that eliminate manual validation turns.
5. Context GC that prunes prior tool outputs.

Measure:

- output tokens shown to agent
- full-context turns avoided
- failure payload usefulness
- raw-output recovery usage
- correctness impact from overcompression
- parser degradation rate
- latency and execution overhead

Important: do not let RTK-style output filtering blur vocabulary benchmark unless controlled across all variants. It can reduce noise equally and make repository architecture effects harder to see.

## Design Principles To Borrow

- fail-safe passthrough
- preserve exit codes
- keep full raw output recoverable
- prefer structured tool output when available
- group by product/actionable dimension, not raw log order
- measure token savings automatically
- make hook behavior transparent and auditable
- use project-local filters with trust gate
- surface degradation when parser confidence drops

## Research Caution

RTK token numbers are project documentation claims and often use char-count token estimates. Treat as useful prior art, not independent proof. Our benchmark should measure provider-reported input/output/cached tokens when available.
