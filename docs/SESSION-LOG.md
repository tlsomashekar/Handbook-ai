# Session log — what has actually been done

Reverse-chronological record of completed learning sessions. Each entry lists the concrete outcome and its evidence (commits, test runs, files). **Read this before planning a new session** — it is the fastest way to know the project's true state. An entry appears here only after its evidence exists; intentions and plans live in [ROADMAP.md](ROADMAP.md), observed results in [EXPERIMENTS.md](EXPERIMENTS.md).

---

## Session of 28–29 December 2026 — Milestone 1 (reproducible baseline) completed

**Goal:** turn the plan's first milestone into verified evidence. All items below were executed and verified in this session.

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | Ran both applications successfully and exercised the endpoints (chat, extraction, balance, assessment, RAG, MCP chat) | User-run; observed outputs |
| 2 | Created the offline unit-test suite for the working-day calculator — 6 plain-JUnit tests, no Spring context, no API key | `springai/src/test/java/com/java/example/springai/service/DateCalculationServiceTest.java`; commit `78ea9ff` |
| 3 | **Reproduced the holiday bug as a failing test** — policy promises holiday exclusion, calculator counted a holiday weekday (3 instead of 2 working days), and impossible dates threw a raw `DateTimeParseException` | Failing run: `Tests run: 6, Failures: 2` (4 passed); captured in Experiment 1 of [EXPERIMENTS.md](EXPERIMENTS.md) |
| 4 | **Fixed it minimally** — constructor-injected `Set<LocalDate>` of public holidays filtered in the stream; narrow `DateTimeParseException` catch returning a clean invalid-date result | Commit `7c36643`; then `Tests run: 6, Failures: 0 — BUILD SUCCESS` at `release 21` |
| 5 | Added CI workflow running offline tests with **no** `GEMINI_API_KEY` in the environment | `springai/.github/workflows/ci.yml`; commit `78ea9ff`; pushed to GitHub |
| 6 | Bumped Spring AI BOM **2.0.1 → 2.1.1** in `springai/pom.xml` (current stable line; CVE fixes + MCP 2026-07-28 protocol support) | pom diff; startup re-verification still pending (see open items) |
| 7 | Fixed the mcp-client Java release mismatch — replaced `maven.compiler.source/target` with `java.version=21`, bumping its effective compile release from 17 to 21; bumped its BOM to 2.1.1 | Commit `f09d5a3` |
| 8 | **DI cleanup** — `EmployeeService` registered as a `@Service` bean; `ChatController` injects all three services via constructor instead of `new` | Commit `3392405`; post-refactor run `Tests run: 6, Failures: 0 — BUILD SUCCESS` |
| 9 | Recorded **Experiment 1 (Calendar matches policy)** with the red→green evidence and commit hashes | [EXPERIMENTS.md](EXPERIMENTS.md), first experiment row |
| 10 | Plan review and revisions: retired the dated schedule, rewrote the roadmap as effort-based durations (10 milestones), added observability / evaluation-harness / RAG-corpus / identity milestones, moved identity & access control to Milestone 9 by owner decision | [ROADMAP.md](ROADMAP.md) revision history note |
| 11 | Added `AGENTS.md` at the workspace root — order of truth, done-vs-not-done checklist with exact commands, hard rules for evidence, tests, versions, and security | `AGENTS.md` (workspace root, not a repo file) |

**Interview stories advanced:** #1 Correctness (holiday mismatch) — problem, failing test, fix, and regression test all captured; #2 Architecture (duplicated services / DI) — refactor committed, explanation pending rehearsal.

## Session of 14 November 2026 — planning only

Created the 12-week dated schedule, migrated the 1 November review and handbook into `Handbook-ai/docs/`. No code changed. (This schedule was later retired in favor of effort-based durations — see the roadmap's revision history.)

## Session of 1 November 2026 — initial review (historical)

Source-level review of both apps: documented the five implemented patterns (model call, extraction, local tools, basic RAG, MCP), found the holiday mismatch, disabled tests, duplicated balances, DI bypass, and the release-17 compile issue. Both apps compiled; **0 tests executed**. Preserved in [reviews/INITIAL-PROJECT-REVIEW.md](reviews/INITIAL-PROJECT-REVIEW.md).

---

## Open items carried forward

- Confirm GitHub Actions runs are green for `78ea9ff` → `3392405`; add the CI badge to both READMEs.
- 2.1.1 startup verification of both apps (server boots, client discovers tools, `/mcp-chat` answers) — record as its own experiment.
- Milestone 2: 20 labeled extraction messages, per-field results (Experiment 2).
