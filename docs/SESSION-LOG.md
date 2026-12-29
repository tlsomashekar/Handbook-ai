# Session log — what has actually been done

Reverse-chronological record of completed learning sessions. Each entry lists the concrete outcome and its evidence (commits, test runs, files). **Read this before planning a new session** — it is the fastest way to know the project's true state. An entry appears here only after its evidence exists; intentions and plans live in [ROADMAP.md](ROADMAP.md), observed results in [EXPERIMENTS.md](EXPERIMENTS.md).

---

## Session of 29 December 2026 (part 2) — CI verified green on both repos, badges live

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | GitHub Actions results confirmed via the API for the server repo: CI **failure** on `78ea9ff` (the failing-test commit — the intended red) and **success** on `7c36643` and `3392405` | GitHub Actions run list for `employee-leave-ai-assistant` |
| 2 | CI badge added to the server README, backed by the green runs; committed `2255317` | `springai/README.md` |
| 3 | mcp-client had **no workflow** (zero runs existed); the same offline CI workflow added, badge added to its README, committed and pushed as `46f964d` | `mcp-client/.github/workflows/ci.yml` |
| 4 | **First client CI run completed: success** — both repos now have green offline CI | GitHub Actions run list for `employee-leave-mcp-client` |
| 5 | `GEMINI_API_KEY` is not set in the agent shell, so the 2.1.1 startup check remains owner-run (steps under open items) | Shell environment check, 29 Dec |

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

**Interview stories advanced:** #1 Correctness (holiday mismatch) — problem, failing test, fix, and regression test all captured, and the GitHub CI history shows the red→green; #2 Architecture (duplicated services / DI) — refactor committed, explanation pending rehearsal.

## Session of 14 November 2026 — planning only

Created the 12-week dated schedule, migrated the 1 November review and handbook into `Handbook-ai/docs/`. No code changed. (This schedule was later retired in favor of effort-based durations — see the roadmap's revision history.)

## Session of 1 November 2026 — initial review (historical)

Source-level review of both apps: documented the five implemented patterns (model call, extraction, local tools, basic RAG, MCP), found the holiday mismatch, disabled tests, duplicated balances, DI bypass, and the release-17 compile issue. Both apps compiled; **0 tests executed**. Preserved in [reviews/INITIAL-PROJECT-REVIEW.md](reviews/INITIAL-PROJECT-REVIEW.md).

---

## Open items carried forward

Only one remains:

- **2.1.1 startup verification (owner-run — the API key lives only in the owner's shell):** start the server (`springai/`, port 8080), confirm the context boots and the MCP server registers, then exercise `/ai`, `/leave-balance`, and `/knowledge/ask`; then start the client (`mcp-client/`, port 8081), confirm tool discovery in its log and a real answer from `/mcp-chat`. Record the results as an experiment row in [EXPERIMENTS.md](EXPERIMENTS.md) — including anything that needed adjusting for 2.1.1.

Standing instruction in force (29 Dec 2026): documentation and progress entries are updated automatically as work completes — see `AGENTS.md` at the workspace root.
