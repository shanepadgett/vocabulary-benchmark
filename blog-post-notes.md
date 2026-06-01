# Blog Post Notes

Vocabulary may be one of few architecture qualities that directly affects LLM token spend, because agents search by language before they understand behavior.

Agent effectiveness is shaped by repository legibility. Vocabulary is one legibility axis. Language explicitness is another. Architecture locality is another.

AI-native repos benefit from lexical locality: user intent terms should resolve predictably to code locations, tests, data models, and runtime concepts.

Context engineering should not end at prompts and retrieval. Repository design is context engineering.

Source tree is the first RAG index.

Vocabulary is compression for humans and agents.

Every dependency imports vocabulary.

Agent cost grows with semantic hop count between user intent and edit location.

Agent instructions are not the only place to encode workflow. Deterministic repository harnesses can enforce validation and context-loading rules without spending prompt tokens every turn.

Passing validation is usually not useful context. Failing validation is useful context. Agent harnesses should be silent on pass and concise on fail.

Agent-friendly repositories should move repeated workflow memory out of prompts and into deterministic tools.

Every manual validation command is not just a command. It is another full-context model turn. Quiet validators save money by moving validation outside the conversation and surfacing only bundled failures.

Vocabulary can be enforced, not just documented. A vocabulary guard can fail banned synonyms and overloaded terms before they become architectural drift.

Cached tokens are cheaper, not free. They still occupy context window and model attention.

Negative knowledge is compressible: “I read this file and it is irrelevant because X” can replace hundreds or thousands of stale code tokens.

Do not only ask what context to retrieve. Ask what context to retire.

Prompt caching is a price optimization. Context pruning is a price, memory, latency, and salience optimization.

Human terminal UX is not agent context UX.

Hook beats instruction: if system can deterministically rewrite or validate, do not spend prompt space asking model to remember.

Compact output must stay honest. If parser confidence drops, agent should know output is degraded rather than treating compression as truth.

Tool pruning is not one thing. Tool catalog pruning removes choices, tool-output pruning compresses observations, transcript pruning retires old evidence, and Quiet Validators avoid tool turns entirely.

Token savings without evidence recall is bad compression.

Bash is an escape hatch. Agent tools should be contracts.

RTK filters shell output after command execution. Bashless deterministic tools avoid producing noisy shell output in the first place.

Context compaction should be cache-aware. Constant transcript rewriting may save tokens while creating cache misses; checkpoint compaction can amortize that cost.

The benchmark should not ask “is DDD better?” It should ask whether language alignment creates measurable economic advantage for agentic software work.

Strong comparison needs separate variants for naming quality and architecture locality. Otherwise result only proves “cleaner app wins.”

Language choice is probably real, but language is tangled with framework magic, ecosystem variance, idiom, and training data distribution. Treat explicitness as the thing to measure, not language identity alone.
