# AI application engineering: interview question bank

Migrated from the employee-leave project on 14 November 2026. Project status and examples refer to the 1 November 2026 review; no new behavior was verified during this documentation move.

1. **Why tools instead of just prompting?** Balances are external facts. A tool fetches application data instead of asking the model to guess.
2. **RAG versus fine-tuning?** RAG retrieves context at request time. Fine-tuning changes model parameters through training. This project has no fine-tuning.
3. **RAG versus tools?** RAG selects document context; tools invoke application capabilities. They can work together.
4. **What does MCP add?** A standard discovery/invocation interface across a client/server boundary. It does not decide permissions.
5. **Is this an autonomous agent?** It demonstrates model-directed tool calls, without a separately designed planner or durable autonomous workflow.
6. **Does structured output prevent hallucination?** No. Well-shaped output can still contain invented facts or invalid values.
7. **How do you test it?** Unit-test Java rules, integration-test MCP/retrieval, and evaluate model output against labeled cases. Avoid exact prose assertions.
8. **What if the provider is unavailable?** Controlled errors and time budgets are needed. Embedding at startup currently affects server availability too.
9. **How do you improve RAG?** Inspect retrieval failures, tune against labeled questions, track policy versions, then evaluate grounded answers.
10. **How do you measure quality?** Extraction accuracy, tool selection/arguments, retrieval hit rate, factual correctness, abstention, latency, and tokens. Scores are not yet measured.
11. **How do you protect balances?** Authenticate callers and authorize access in server-side services before returning data.
12. **What would you change first?** Active domain tests, holiday behavior, shared balance logic, then a baseline evaluation set.

For each answer, open the source or experiment result. Say clearly when a capability is planned.

[Concepts and diagrams](../docs/LEARNING-HANDBOOK.md) · [Learning roadmap](../docs/ROADMAP.md) · [Experiment log](../docs/EXPERIMENTS.md)
