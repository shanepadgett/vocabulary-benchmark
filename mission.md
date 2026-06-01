# Mission

We are testing whether agent effectiveness is shaped by repository legibility.

Repository legibility means an agent can cheaply map a requested change to correct code, data, tests, and behavior. Vocabulary is one legibility axis. Language explicitness is another. Architecture locality is another.

Initial thesis: AI-native development gets cheaper and more reliable when user intent terms map directly to repository structure, code symbols, tests, database schema, and runtime concepts.

We want to prove or falsify this with repeatable benchmark runs across multiple implementations of the same product specification.

## What We Are Trying To Learn

- Which repository qualities reduce agent discovery and repair cost?
- Does vocabulary alignment reduce agent discovery cost?
- Does it reduce wrong-context edits?
- Does it improve task correctness under same product requirements?
- How much benefit comes from naming alone versus vertical domain locality?
- How much benefit comes from explicit language and ecosystem choices?
- Can vocabulary discipline outperform heavier context-retrieval approaches for common software maintenance work?

## Benchmark Principle

Each repository variant must deliver same product behavior. Difference should be isolated legibility axes, not feature scope.

Initial comparison set:

1. Layered implementation with realistic vocabulary drift.
2. Layered implementation with strong product vocabulary alignment.
3. Vertical-slice implementation with strong product vocabulary alignment.

This lets us separate vocabulary benefit from architecture-locality benefit.

Later comparison sets can evaluate explicitness and ecosystem effects across languages/frameworks using same product contract.

## Success Shape

Strong result would show aligned vocabulary reduces:

- tokens spent before first edit
- files read before first edit
- total tool calls
- wrong files touched
- failed test attempts
- implementation time

while maintaining or improving correctness against same visible and hidden tests.

## Guardrails

- Do not make weak variant cartoonishly bad.
- Do not make optimized variant smaller in product behavior.
- Do not benchmark only happy-path tasks.
- Do not claim DDD won if result only proves cleaner naming helped.
- Do not claim language won if result only proves one framework style was less magical.
- Keep task prompts, model versions, run count, and scoring reproducible.
