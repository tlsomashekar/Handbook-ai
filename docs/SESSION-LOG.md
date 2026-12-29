# Session log — what has actually been done

Reverse-chronological record of completed learning sessions. Each entry lists the concrete outcome and its evidence (commits, test runs, files). **Read this before planning a new session** — it is the fastest way to know the project's true state. An entry appears here only after its evidence exists; intentions and plans live in [ROADMAP.md](ROADMAP.md), observed results in [EXPERIMENTS.md](EXPERIMENTS.md).

---

## Session of 29 December 2026 (part 3) — Milestone 2 executed end-to-end on the local model

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | **Ollama discovered already installed** (v0.40.19, service running) with `nomic-embed-text` + `phi4-mini` present | `ollama list` |
| 2 | **Ollama profile wired in:** `spring-ai-starter-model-ollama` in the pom; `application.yml` gained an `ollama` profile (chat `phi4-mini:latest`, embedding `nomic-embed-text:latest`). First boot failed — both Google and Ollama embedding beans matched (`required a single bean, but 2 were found`); fixed by excluding the Google GenAI autoconfigs in that profile; clean boot `Started SpringaiApplication in 11.701s`, no API key | Commits `4be6f14`; boot logs |
| 3 | **Gemini run blocked:** every `/leave` call returned `429 RESOURCE_EXHAUSTED` (free-tier quota). Not a 2.1.1/code defect — startup embedding succeeded on the same key. Side finding: `/leave` returns a raw 500 on model failure | `server.log` stack traces |
| 4 | **Full 20-case extraction evaluation executed on phi4-mini:** overall **55/90 cells = 61.1%** — employee 38.9%, leaveType 27.8%, startDate 88.9%, endDate 77.8%, reason 72.2% (18 scored; 2 server 500s). Headline findings: canonical-value drift (`annual leave` vs `annual`), over-abstention on named employees, a **silently corrupted year (2026→2023)**, correct abstention on relative dates and injection text | Complete table in Experiment 2 of [EXPERIMENTS.md](EXPERIMENTS.md) |
| 5 | **Two runner bugs found by the run itself and fixed:** summary-print variable shadowing (`345a2c4`), then a wrong dict reference in the overall computation (`d653fe8`) — per-case data survived in the log both times | Commits; `eval-run.log` |
| 6 | Earlier in this session: CI verified green on both repos (`78ea9ff` red by design → `7c36643`, `3392405`, client `46f964d` green); badges live | GitHub Actions API checks; commit `2255317` |

**Interview stories advanced:** #1 Correctness (red→green + CI history); #3 AI quality — measured per-field extraction accuracy with named failure patterns and a before/after plan; #5 Distributed systems — the 429/500 failure behavior is now documented with failing cases.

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

- **Milestone 2 is functionally complete** (full local-model evaluation recorded). Remaining polish: the v1→v2 before/after (canonicalize `leaveType` or prompt tweak, re-run), and the Gemini comparison run after the quota resets (https://aistudio.google.com/rate-limit).
- **mcp-client 2.1.1 startup check** (server first, then client `/mcp-chat`).
- Milestone 3 (typed tools and deterministic assessment) is next.

Standing instruction in force (29 Dec 2026): documentation and progress entries are updated automatically as work completes — see `AGENTS.md` at the workspace root.
