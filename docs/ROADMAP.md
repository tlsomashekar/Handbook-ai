# Learning roadmap: Java AI application engineering

**Purpose:** learn the concepts well enough to implement, debug, and explain them, while building a reviewable GitHub portfolio for Java/backend roles involving AI. This is an educational project. Repository naming or documentation cannot guarantee interview shortlisting.

Start with the [handbook](LEARNING-HANDBOOK.md); use [experiments](EXPERIMENTS.md) to capture evidence. Plan for **5–7 hours a week across 12 weeks**, covering eight milestones and a final catch-up week. Advance when you can explain and demonstrate the result, not because a week has passed.

## Timeline: 16 November 2026 – 7 February 2027

Schedule added on **14 November 2026**. Assumed start: **Monday, 16 November 2026**, using India Standard Time (Asia/Kolkata). Weeks run Monday–Sunday. The target for the portfolio milestone is **31 January 2027**, with a catch-up and revision window through **7 February 2027**. Total reserved effort is **60–84 hours**, including that final week.

The eight milestones remain the same. Baseline correctness, RAG, and evaluation each get two weeks because they involve implementation and evidence collection. Dates are planning targets, not claims that work has been completed. All scheduled work starts as planned; the earlier build review is historical evidence only.

| Weeks | Dates | Milestone / focus | Time budget | Checkpoint by the end of the period |
| --- | --- | --- | --- | --- |
| 1–2 | 16–29 Nov 2026 | 1. Reproducible baseline | 10–14 hours | Week 1: run apps, trace requests, add calendar/balance tests, reproduce holiday mismatch. Week 2: fix domain behavior, share services, align Java config, validate input, and run offline tests in CI. |
| 3 | 30 Nov–6 Dec 2026 | 2. Structured extraction | 5–7 hours | Label at least 20 requests, evaluate each field, and record missing/ambiguous-input behavior. |
| 4 | 7–13 Dec 2026 | 3. Tools and assessment | 5–7 hours | Return typed facts, implement Java eligibility checks, and demonstrate that generated wording cannot change the computed decision. |
| 5 | 14–20 Dec 2026 | 4. MCP | 5–7 hours | Expose all three tools, test discovery/invocation and local/remote parity, and record a server-down case. |
| 6–7 | 21 Dec 2026–3 Jan 2027 | 5. RAG | 10–14 hours | Week 6: versioned policy ingestion, metadata, persistence, and source references. Week 7: at least 20 labeled questions, retrieval tuning, and separate retrieval/answer results. |
| 8 | 4–10 Jan 2027 | 6. Conversation | 5–7 hours | Add scoped conversation IDs, follow-up clarification, isolation checks, and bounds on history/tool iterations. |
| 9–10 | 11–24 Jan 2027 | 7. Evaluation and failure handling | 10–14 hours | Week 9: repeatable evaluation and latency/token measurements. Week 10: controlled dependency failures, time budgets, synthetic access checks, and a before/after report. |
| 11 | 25–31 Jan 2027 | 8. Portfolio presentation | 5–7 hours | Check clean-clone setup, compare two available model configurations, publish real results, record a five-minute demo, and rehearse questions using evidence. |
| 12 | 1–7 Feb 2027 | Catch-up and interview revision | 5–7 hours reserved | Close incomplete criteria, resolve documentation gaps, rehearse two mock interviews, and explain one failure/fix without notes. |

### Weekly rhythm

Use a **six-hour default week**, adjusting within the 5–7 hour budget:

- **Tuesday — 1 hour:** learn the concept and revise the relevant handbook section.
- **Thursday — 1 hour:** trace the existing code and start the smallest implementation change.
- **Saturday — 3 hours:** implement, test expected/failure cases, and capture results.
- **Sunday — 1 hour:** update the experiment log, commit the work, practice a two-minute explanation, and plan the next week.

On 16 November, use the first session to run the existing applications and establish your personal baseline. If a listed session does not fit your week, move it while keeping the weekly checkpoint.

### Progress reviews and schedule changes

| Review date | Review question | Evidence to link |
| --- | --- | --- |
| 29 Nov 2026 | Can I reproduce a domain bug and prove its fix without a model? | Executed tests, CI run, implementation commit |
| 20 Dec 2026 | Can I explain extraction, local tools, and remote MCP calls? | Extraction results, typed assessment tests, actual MCP trace |
| 3 Jan 2027 | Can I distinguish retrieval failure from generation failure? | Labeled questions, retrieved sources, evaluation report |
| 24 Jan 2027 | Can I demonstrate quality and predictable failures? | Before/after results, time-budget/error tests, access checks |
| 31 Jan 2027 | Can another developer run it and understand the decisions? | Clean-clone walkthrough, real demo, updated READMEs |
| 7 Feb 2027 | Can I defend the implementation and its limitations in an interview? | Completed criteria, mock-interview notes, unresolved gaps |

At each Sunday review, record **status (planned / in progress / complete), actual hours, evidence links, and the next action** in the [experiment log](EXPERIMENTS.md). Mark a milestone complete only when its criteria below are met. If work slips, use week 12; if it needs more time, move later target dates and record the reason rather than skipping verification. December holiday availability is not assumed—adjust those sessions explicitly if needed.

## Repository identity

| Role | GitHub name | Why |
| --- | --- | --- |
| Knowledge bank | `Handbook-ai` | Central learning notes, interview questions, roadmap, and evidence |
| Main portfolio project | `employee-leave-ai-assistant` | Names the business use case and AI application |
| Companion protocol demo | `employee-leave-mcp-client` | Names the use case and client responsibility |

Keep application histories and local folders `springai/` and `mcp-client/`. `Handbook-ai/` is a third independent documentation repository. Application repositories own setup, API behavior, implementation architecture, and verification status. This repository owns concepts, revision notes, interview questions, the roadmap, and learning experiments. Pin the main application and this knowledge bank on your profile.

Suggested GitHub topics: main `java`, `spring-boot`, `spring-ai`, `gemini`, `rag`, `tool-calling`, `mcp`, `learning-project`; client `java`, `spring-ai`, `mcp`, `mcp-client`, `tool-calling`, `learning-project`.

## The learning loop

```mermaid
flowchart LR
    Learn[Read one concept] --> Explain[Explain in your words]
    Explain --> Build[Implement one exercise]
    Build --> Verify[Test expected and failure cases]
    Verify --> Record[Record results and tradeoffs]
    Record --> Revise[Revise handbook and interview story]
    Revise --> Learn
```

For each milestone produce code, evidence, a small documentation update, and a two-minute explanation. Keep experiments small enough to understand every change.

## Milestones

| Milestone | Learn | Build / exercise | Evidence and interview checkpoint |
| --- | --- | --- | --- |
| 1. Reproducible baseline | Request flow, tokens/context, deterministic rules versus generation | Verify the tracked wrappers and ignores; align Java 21 configuration; inject services; unify balances; fix holiday mismatch; validate input; add domain tests and CI | Nonzero executed tests without API keys. Explain one bug, its cause, fix, and regression test. |
| 2. Structured extraction | Schemas, parsing, domain validity, ambiguity | Label at least 20 requests; handle missing/invalid fields and relative dates explicitly | Per-field results and clarification behavior. Explain why typed JSON can still be wrong. |
| 3. Tools and assessment | Tool schemas, selection, arguments, execution loop | Typed domain results; Java eligibility service; model explains computed facts | Expected results for sufficient/insufficient balance and invalid requests. Explain who executes tools and owns correctness. |
| 4. MCP | Initialization, discovery, transport, errors | Expose policy/date tools through shared services; integration tests; server-down demonstration | Local/remote result parity and invocation trace. Explain when a protocol boundary is useful. |
| 5. RAG | Embeddings, similarity, chunking, top-k, thresholds, metadata | Ingest versioned policy files; persist index; separate ingestion from serving; expose sources | At least 20 retrieval questions including absent answers; report retrieval hits separately from answer correctness. Explain a failed retrieval. |
| 6. Conversation | Memory scope, state, workflow bounds | Conversation IDs; follow-up clarification; bounded extract/validate/fetch/assess/explain flow | Two conversations remain isolated; missing dates can be supplied later. Explain context growth and state boundaries. |
| 7. Evaluation and failure handling | Regression design, prompt injection, authorization, latency/usage | Controlled errors, time budgets, metrics, synthetic caller permissions; compare a prompt or retrieval change | Before/after report with denominators and limitations; exercise provider/server failures. Explain what prompts cannot enforce. |
| 8. Portfolio presentation | Technical storytelling and tradeoffs | Five-minute real demo; checked setup; architecture review; compare two available model configurations | Another person can run it. Show measured results, source/test links, known gaps, and what you learned. |

All eight milestones are open. Existing source provides a starting point for chat, extraction, tools, RAG, and MCP; it does not mean their milestone criteria are complete.

## Practical test strategy

| Layer | What it proves | When |
| --- | --- | --- |
| Unit | Calendar, validation, domain assessment, shared service behavior | Every commit; no secrets or network |
| Integration | MCP discovery/invocation, retrieval wiring, API errors | Explicit test setup with controlled dependencies |
| Live-model evaluation | Extraction, tool choice, grounded answers, abstention | Opt-in runs with versioned dataset and recorded configuration |

For live results record model, prompt, policy/dataset version, sample count, failures, latency, and tokens. Use human-reviewed expected facts; do not depend entirely on a model grading itself or assert exact generated wording.

Current verified baseline: both applications compiled under Java 21.0.8 on 1 November 2026; each Maven run executed **0 tests**. Live startup, model calls, and end-to-end MCP were not verified. The client compiler reported release 17 despite source/target set to 21.

## GitHub portfolio completion criteria

- [x] Use-case title, concise description, and linked companion project.
- [x] README with setup, examples, implemented features, and limitations.
- [x] Separate knowledge repository with source links, Mermaid diagrams, interview question bank, and revision route.
- [x] Learning roadmap and experiment log template.
- [x] Rename GitHub repositories and set descriptions/topics; verify final URLs.
- [x] Review and include wrappers, wrapper configuration, ignores, and documentation in the portfolio update.
- [ ] Add meaningful tests and CI; only then add an accurate CI badge.
- [ ] Record actual model/tool/retrieval experiments with reproducible cases.
- [ ] Add a short real demo or screenshots showing actual behavior.
- [ ] Keep current and planned architecture visibly separate.
- [ ] Choose a license deliberately if publishing for reuse.
- [ ] Pin the main repository and add a profile description of the project.

## Interview stories to earn through the exercises

1. **Correctness:** holiday policy and date logic disagreed; show how a test exposed it.
2. **Architecture:** two adapters duplicated balances; explain why shared domain services help.
3. **AI quality:** schema-valid extraction failed a labeled case; show the measured improvement.
4. **RAG:** wrong context caused an answer failure; distinguish retrieval from generation.
5. **Distributed systems:** a remote tool failed; explain timeout/error behavior and its test.

Use a simple structure: problem -> evidence -> decision -> result -> remaining limitation. Quantify only measured outcomes. Do not describe unfinished work as production experience.

## First three sessions

1. Read handbook sections 1–5; run both applications yourself and draw the tool loop from memory. Record actual observations.
2. Write calendar tests, reproduce the holiday mismatch, and implement the smallest fix.
3. Unify balance services and compare local versus MCP invocation results; log one tradeoff and one failure.

Save broader tooling, autonomous agents, and model training for later experiments. The current focus is understanding and demonstrating one coherent application.
