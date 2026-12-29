# Session log — what has actually been done

Reverse-chronological record of completed learning sessions. Each entry lists the concrete outcome and its evidence (commits, test runs, files). **Read this before planning a new session** — it is the fastest way to know the project's true state. An entry appears here only after its evidence exists; intentions and plans live in [ROADMAP.md](ROADMAP.md), observed results in [EXPERIMENTS.md](EXPERIMENTS.md).

---

## Session of 29 December 2026 (part 3) — local-model evaluation: first real numbers

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | **Ollama discovered already installed** (v0.40.19, service running) with `nomic-embed-text` + `phi4-mini` present; `llama3.1` pull started | `ollama list` output |
| 2 | **Ollama profile wired in:** `spring-ai-starter-model-ollama` added to the pom; `application.yml` gained an `ollama` profile (chat `phi4-mini:latest`, embedding `nomic-embed-text:latest`). First boot failed — both Google and Ollama embedding beans matched (`required a single bean, but 2 were found`); fixed by excluding the Google GenAI autoconfigs in that profile | `springai/pom.xml`, `springai/src/main/resources/application.yml`; boot logs |
| 3 | **Local server verified:** `Started SpringaiApplication in 11.701s` on the `ollama` profile — no API key, no quota | `server-ollama.log` |
| 4 | **Partial extraction results (15 of 20 cases, first attempt interrupted by a machine disconnect; full rerun launched):** overall 45/75 cells = 60.0%. Headline findings: `leaveType` wording drift, named employees returned `unknown` (over-applied abstention), and **impossible month-13 dates silently normalized to December**. Full table in Experiment 2 | [EXPERIMENTS.md](EXPERIMENTS.md), Experiment 2 |
| 5 | Run A (Gemini) remains blocked by `429 RESOURCE_EXHAUSTED`; `/leave` raw-500-on-model-failure noted as a failure-milestone fix | server.log stack traces |
| 6 | Earlier in this session: CI verified green on both repos (`78ea9ff` red by design → `7c36643`, `3392405`, client `46f964d` green); badges live | GitHub Actions API checks; commits `2255317`, `b3121b3`, `34d8fd1` |

**Interview stories advanced:** #1 Correctness (red→green + CI history); #3 AI quality — the partial extraction table is the first measured AI-quality evidence (schema-valid output that is still wrong).

## Session of 28–29 December 2026 — Milestone 1 (reproducible baseline) completed

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | Ran both applications and exercised all endpoints | User-run; observed outputs |
| 2 | Offline unit-test suite for the working-day calculator — 6 plain-JUnit tests, no Spring context, no API key | `DateCalculationServiceTest.java`; commit `78ea9ff` |
| 3 | Holiday bug reproduced as a failing test (holiday counted; raw `DateTimeParseException`) | `Tests run: 6, Failures: 2`; Experiment 1 |
| 4 | Fixed minimally — constructor-injected holiday `Set`, narrow parse-error catch | Commit `7c36643`; `Tests run: 6, Failures: 0 — BUILD SUCCESS` |
| 5 | CI workflow (no `GEMINI_API_KEY` in environment) | `.github/workflows/ci.yml`; commit `78ea9ff` |
| 6 | Spring AI BOM 2.0.1 → 2.1.1 (both repos) | pom diffs; server boot verified on 2.1.1 |
| 7 | mcp-client release 17 → 21 via `java.version` | Commit `f09d5a3` |
| 8 | DI cleanup — `EmployeeService` a bean; controller injects all services | Commit `3392405`; tests still 6/6 |
| 9 | Experiment 1 recorded | [EXPERIMENTS.md](EXPERIMENTS.md) |
| 10 | Roadmap rewritten: effort-based durations, 10 milestones, identity & access control at Milestone 9 (owner decision) | [ROADMAP.md](ROADMAP.md) |
| 11 | `AGENTS.md` added — order of truth, done-vs-not-done checklist, hard rules, standing auto-update instruction | Workspace root |

## Session of 14 November 2026 — planning only

Created the 12-week dated schedule, migrated the 1 November review and handbook into `Handbook-ai/docs/`. No code changed. (Later retired for effort-based durations — see roadmap revision history.)

## Session of 1 November 2026 — initial review (historical)

Source-level review of both apps: five implemented patterns documented; holiday mismatch, disabled tests, duplicated balances, DI bypass, release-17 compile issue found. Both apps compiled; **0 tests executed**. Preserved in [reviews/INITIAL-PROJECT-REVIEW.md](reviews/INITIAL-PROJECT-REVIEW.md).

---

## Open items carried forward

- **Complete the extraction eval on the local profile** (rerun launched): when `eval-results.json` exists, replace the partial table in Experiment 2 with the full 20-case result — that closes Milestone 2.
- **Gemini comparison run** after the quota resets (https://aistudio.google.com/rate-limit) — the two-model comparison for the portfolio criterion.
- **mcp-client 2.1.1 startup check** (server first, then client `/mcp-chat`).
- Milestone 3 (typed tools and deterministic assessment) is next after Milestone 2 closes.

Standing instruction in force (29 Dec 2026): documentation and progress entries are updated automatically as work completes — see `AGENTS.md` at the workspace root.
