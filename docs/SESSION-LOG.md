# Session log — what has actually been done

Reverse-chronological record of completed learning sessions. Each entry lists the concrete outcome and its evidence (commits, test runs, files). **Read this before planning a new session** — it is the fastest way to know the project's true state. An entry appears here only after its evidence exists; intentions and plans live in [ROADMAP.md](ROADMAP.md), observed results in [EXPERIMENTS.md](EXPERIMENTS.md).

---

## Session of 29 December 2026 (part 5) — Milestone 4 complete: structured observability

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | **Structured tool-call logging:** new `ObservabilityService` with dedicated `ai.tools` logger — one JSON line per tool call (name, arguments, typed result, latency); side-effect-free formatters kept testable | `ObservabilityService.java`; commit `ff77eea` |
| 2 | **Model-call logging:** all four model endpoints (`/ai`, `/leave`, `/leave-balance`, `/leave-assessment`) wrapped with timing and error classification under the `ai.model` logger; exceptions rethrown after logging | `ChatController.java` |
| 3 | **Token accounting via Spring AI observations:** `org.springframework.ai.chat.observation` set to DEBUG so prompt/completion tokens appear in logs when the provider reports them (avoids fragile manual usage-metadata extraction) | `application.yml` |
| 4 | **Privacy rule tested:** model-call lines never carry user message content (asserted negative); tool-call lines escape quotes so injected wording cannot break the JSON structure | `ObservabilityServiceTest.java` (4 tests) |
| 5 | **Suite green:** `Tests run: 16, Failures: 0, Errors: 0 — BUILD SUCCESS` (12 prior + 4 new); committed and pushed | Commit `ff77eea`; CI verifying on GitHub |

**Interview stories advanced:** #3/#6 — the trace and audit backbone now exists: any `/leave-assessment` call produces a greppable chain of tool calls (`assessEligibility` with args, typed result, latency) plus model-call latencies.

## Session of 29 December 2026 (part 4) — Milestone 3 complete: typed tools, Java-owned eligibility

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | **Typed results replace prose:** new records `WorkingDaysResult`, `BalanceResult`, `LeaveEligibility`; services refactored to return them (keys trimmed/lowercased; failures become typed `invalid` results) | Commit `006eec9` |
| 2 | **Deterministic eligibility:** new `LeaveEligibilityService`; `ChatController` gained the `assessEligibility` tool; `/leave-assessment` prompt declares the tool result authoritative | `LeaveEligibilityService.java` |
| 3 | **Security-invariant test:** injected wording in data fields cannot create eligibility; identical facts with different wording yield identical decisions | `LeaveEligibilityServiceTest.java` |
| 4 | **Suite doubled and green:** `Tests run: 12, Failures: 0 — BUILD SUCCESS`; pushed | Commit `006eec9` |

## Session of 29 December 2026 (part 3) — Milestone 2 executed end-to-end on the local model

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | **Ollama discovered already installed** (v0.40.19) with `nomic-embed-text` + `phi4-mini` present | `ollama list` |
| 2 | **Ollama profile wired in:** first boot failed (`required a single bean, but 2 were found` — Google + Ollama embeddings); fixed by excluding Google GenAI autoconfigs in that profile; clean boot in 11.701 s, no API key | Commit `4be6f14` |
| 3 | **Gemini run blocked:** `/leave` calls returned `429 RESOURCE_EXHAUSTED` (free-tier quota); raw-500 side finding noted | `server.log` |
| 4 | **Full 20-case extraction evaluation on phi4-mini:** overall **55/90 cells = 61.1%** — employee 38.9%, leaveType 27.8%, startDate 88.9%, endDate 77.8%, reason 72.2% (18 scored; 2 server 500s). Findings: canonical-value drift, over-abstention, **silently corrupted year (2026→2023)**, correct abstentions on relative dates and injection text | Experiment 2 in [EXPERIMENTS.md](EXPERIMENTS.md) |
| 5 | **Two runner bugs found by the run and fixed:** variable shadowing (`345a2c4`), wrong dict reference (`d653fe8`) | Commits |
| 6 | CI verified green on both repos (`78ea9ff` red by design → `7c36643`, `3392405`, client `46f964d`); badges live | GitHub Actions API checks |

## Session of 28–29 December 2026 — Milestone 1 (reproducible baseline) completed

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | Ran both applications and exercised all endpoints | User-run |
| 2 | Offline unit-test suite for the calculator — 6 plain-JUnit tests | `DateCalculationServiceTest.java`; `78ea9ff` |
| 3 | Holiday bug reproduced as failing test | `Tests run: 6, Failures: 2`; Experiment 1 |
| 4 | Fixed minimally — injected holiday `Set`, narrow parse catch | `7c36643`; 6/6 green |
| 5 | CI workflow (no `GEMINI_API_KEY` in environment) | `78ea9ff` |
| 6 | Spring AI BOM 2.0.1 → 2.1.1 (both repos) | pom diffs |
| 7 | mcp-client release 17 → 21 via `java.version` | `f09d5a3` |
| 8 | DI cleanup — `EmployeeService` a bean; constructor injection | `3392405` |
| 9–11 | Experiment 1 recorded; roadmap rewritten (10 milestones, identity at M9 by owner decision); `AGENTS.md` added | Handbook docs; workspace root |

## Session of 14 November 2026 — planning only

Created the 12-week dated schedule; migrated the 1 November review into `Handbook-ai/docs/`. No code changed. (Later retired for effort-based durations.)

## Session of 1 November 2026 — initial review (historical)

Five implemented patterns documented; holiday mismatch, disabled tests, duplicated balances, DI bypass, release-17 compile issue found. Both apps compiled; **0 tests executed**. Preserved in [reviews/INITIAL-PROJECT-REVIEW.md](reviews/INITIAL-PROJECT-REVIEW.md).

---

## Open items carried forward

- **Live verification with the new layers (ollama profile, no quota needed):** boot server, `POST /leave-assessment`, then grep `ai.tools`/`ai.model` in the log for the full `assessEligibility` trace — closes the loop on Milestones 3+4 evidence.
- **Extraction v1→v2 before/after** — canonicalize `leaveType` or prompt tweak, re-run `python -u eval/run_extraction_eval.py`.
- **Gemini comparison run** after the quota resets (https://aistudio.google.com/rate-limit).
- **mcp-client 2.1.1 startup check** (server first, then client `/mcp-chat`).
- Next milestone per roadmap: **5 — MCP depth** (all three tools over MCP, parity tests, server-down case).

Standing instruction in force (29 Dec 2026): documentation and progress entries are updated automatically as work completes — see `AGENTS.md` at the workspace root.
