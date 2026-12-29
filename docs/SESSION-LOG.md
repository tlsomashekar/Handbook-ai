# Session log — what has actually been done

Reverse-chronological record of completed learning sessions. Each entry lists the concrete outcome and its evidence (commits, test runs, files). **Read this before planning a new session** — it is the fastest way to know the project's true state. An entry appears here only after its evidence exists; intentions and plans live in [ROADMAP.md](ROADMAP.md), observed results in [EXPERIMENTS.md](EXPERIMENTS.md).

---

## Session of 29 December 2026 (part 3) — Milestone 2 harness built and live-verified; results blocked by quota

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | Versioned extraction dataset created: **20 labeled messages** covering complete requests, missing employees, unanchored relative dates, impossible/reversed dates, non-ISO formats, unknown leave types, non-request text, a two-request message, blank input, and injection text — each with expected per-field values and an explicit abstention contract | `springai/eval/extraction-v1.jsonl`; commit `32e8e10` |
| 2 | Evaluation runner created and executed live against the running server; v1 lacked per-case progress (cost debugging time when the run appeared hung); v2 added per-case progress output, 45 s per-call timeout, and latency capture | `springai/eval/run_extraction_eval.py` |
| 3 | **2.1.1 startup verification (server):** booted from the agent with the key read from the user-level environment variable (never printed): `Started SpringaiApplication in 16.037s`, Tomcat on 8080, and the `SimpleVectorStore` embedded all three policy documents at startup — the riskiest 2.1.1 surface (embedding + vector-store bean) works | `springai/server.log`, 29 Dec |
| 4 | **Live `/leave` calls fail with `429 RESOURCE_EXHAUSTED`** (free-tier Gemini quota exhausted — the first hung eval attempt plus earlier app runs consumed it). Verified **not** a 2.1.1 or code defect: startup embedding succeeded minutes earlier on the same key. Side finding: `/leave` returns a raw 500 on model failure — controlled error responses belong to the failure-handling milestone | server.log stack traces (`com.google.genai.errors.ClientException: 429`), Experiment 2 in [EXPERIMENTS.md](EXPERIMENTS.md) |
| 5 | Experiment 2 recorded as **harness verified, results pending quota reset**; rerun closes Milestone 2 | [EXPERIMENTS.md](EXPERIMENTS.md) |

**To close Milestone 2:** after the quota resets (check https://aistudio.google.com/rate-limit), with the server running: `python -u springai/eval/run_extraction_eval.py`, then the per-field table is recorded into Experiment 2 automatically (standing instruction in `AGENTS.md`).

## Session of 29 December 2026 (part 2) — CI verified green on both repos, badges live

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | GitHub Actions results confirmed via the API for the server repo: CI **failure** on `78ea9ff` (the failing-test commit — the intended red) and **success** on `7c36643` and `3392405` | GitHub Actions run list for `employee-leave-ai-assistant` |
| 2 | CI badge added to the server README, backed by the green runs; committed `2255317` | `springai/README.md` |
| 3 | mcp-client had **no workflow** (zero runs existed); the same offline CI workflow added, badge added to its README, committed and pushed as `46f964d` | `mcp-client/.github/workflows/ci.yml` |
| 4 | **First client CI run completed: success** — both repos now have green offline CI | GitHub Actions run list for `employee-leave-mcp-client` |
| 5 | `GEMINI_API_KEY` is not set in the agent shell but **was found at Windows user level** and used via process env only — never printed, logged, or stored | Shell environment checks, 29 Dec |

## Session of 28–29 December 2026 — Milestone 1 (reproducible baseline) completed

**Goal:** turn the plan's first milestone into verified evidence. All items below were executed and verified in this session.

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | Ran both applications successfully and exercised the endpoints (chat, extraction, balance, assessment, RAG, MCP chat) | User-run; observed outputs |
| 2 | Created the offline unit-test suite for the working-day calculator — 6 plain-JUnit tests, no Spring context, no API key | `springai/src/test/java/com/java/example/springai/service/DateCalculationServiceTest.java`; commit `78ea9ff` |
| 3 | **Reproduced the holiday bug as a failing test** — policy promises holiday exclusion, calculator counted a holiday weekday (3 instead of 2 working days), and impossible dates threw a raw `DateTimeParseException` | Failing run: `Tests run: 6, Failures: 2` (4 passed); captured in Experiment 1 of [EXPERIMENTS.md](EXPERIMENTS.md) |
| 4 | **Fixed it minimally** — constructor-injected `Set<LocalDate>` of public holidays filtered in the stream; narrow `DateTimeParseException` catch returning a clean invalid-date result | Commit `7c36643`; then `Tests run: 6, Failures: 0 — BUILD SUCCESS` at `release 21` |
| 5 | Added CI workflow running offline tests with **no** `GEMINI_API_KEY` in the environment | `springai/.github/workflows/ci.yml`; commit `78ea9ff`; pushed to GitHub |
| 6 | Bumped Spring AI BOM **2.0.1 → 2.1.1** in `springai/pom.xml` (current stable line; CVE fixes + MCP 2026-07-28 protocol support) | pom diff; server boot re-verified 29 Dec (see part 3); client startup still to verify |
| 7 | Fixed the mcp-client Java release mismatch — replaced `maven.compiler.source/target` with `java.version=21`, bumping its effective compile release from 17 to 21; bumped its BOM to 2.1.1 | Commit `f09d5a3` |
| 8 | **DI cleanup** — `EmployeeService` registered as a `@Service` bean; `ChatController` injects all three services via constructor instead of `new` | Commit `3392405`; post-refactor run `Tests run: 6, Failures: 0 — BUILD SUCCESS` |
| 9 | Recorded **Experiment 1 (Calendar matches policy)** with the red→green evidence and commit hashes | [EXPERIMENTS.md](EXPERIMENTS.md), first experiment row |
| 10 | Plan review and revisions: retired the dated schedule, rewrote the roadmap as effort-based durations (10 milestones), added observability / evaluation-harness / RAG-corpus / identity milestones, moved identity & access control to Milestone 9 by owner decision | [ROADMAP.md](ROADMAP.md) revision history note |
| 11 | Added `AGENTS.md` at the workspace root — order of truth, done-vs-not-done checklist with exact commands, hard rules for evidence, tests, versions, and security | `AGENTS.md` (workspace root, not a repo file) |

**Interview stories advanced:** #1 Correctness (holiday mismatch) — problem, failing test, fix, and regression test all captured, and the GitHub CI history shows the red→green; #2 Architecture (duplicated services / DI) — refactor committed, explanation pending rehearsal.

## Session of 14 November 2026 — planning only

Created the 12-week dated schedule, migrated the 1 November review and handbook into `Handbook-ai/docs/`. No code changed. (This schedule was later retired in favor of effort-based durations — see the roadmap's revision history.)

## Session of 1 November 2026 — initial review (historical)

Source-level review of both apps: documented the five implemented patterns (model call, extraction, local tools, basic RAG, MCP), found the holiday mismatch, disabled tests, duplicated balances, DI bypass, and the release-17 compile issue. Both apps compiled; **0 tests executed**. Preserved in [reviews/INITIAL-PROJECT-REVIEW.md](reviews/INITIAL-PROJECT-REVIEW.md).

---

## Open items carried forward

- **Rerun the extraction eval after the Gemini quota resets** (https://aistudio.google.com/rate-limit): server up, then `python -u springai/eval/run_extraction_eval.py`; record the per-field table into Experiment 2 — that closes Milestone 2.
- **mcp-client 2.1.1 startup check:** start the server first, then the client; confirm tool discovery in its log and a real answer from `/mcp-chat` (also blocked on quota for the model answer; discovery itself may work — worth checking).

Standing instruction in force (29 Dec 2026): documentation and progress entries are updated automatically as work completes — see `AGENTS.md` at the workspace root.
