# Session log — what has actually been done

Reverse-chronological record of completed learning sessions. Each entry lists the concrete outcome and its evidence (commits, test runs, files). **Read this before planning a new session** — it is the fastest way to know the project's true state. An entry appears here only after its evidence exists; intentions and plans live in [ROADMAP.md](ROADMAP.md), observed results in [EXPERIMENTS.md](EXPERIMENTS.md).

---

## Session of 29 December 2026 (part 6) — Milestone 5 complete: MCP parity + the server-down discovery

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | **Duplicated MCP balance logic deleted:** `LeaveMcpTools` now injects the shared `EmployeeService`/`LeavePolicyService`/`DateCalculationService` — interview story #2 (two adapters, drifting data) is structurally closed | Commit `feat: expose all three tools over MCP via shared services` |
| 2 | **All three capabilities exposed over MCP:** `get_leave_balance` (typed `BalanceResult`), `get_leave_policy`, `count_working_days` (typed `WorkingDaysResult`) | `LeaveMcpTools.java` |
| 3 | **Parity pinned by tests:** 4 new offline tests assert MCP results are identical to the shared-service results across known names, whitespace-padded names, unknown/blank/null, and five date ranges (valid, holiday, weekend-only, reversed, impossible) — `Tests run: 20, Failures: 0 — BUILD SUCCESS` | `LeaveMcpToolsParityTest.java` |
| 4 | **Server-down behavior recorded — and it falsified the plan's assumption:** the first test version expected fail-fast startup and FAILED (`Expected RuntimeException to be thrown, but nothing was thrown`); the corrected test proves the Spring AI 2.1.1 sync MCP client connects **lazily** — with the server unreachable, the client starts healthy and the failure would surface only at the first tool call. Ops implication tracked: startup health reporting for the MCP connection | `McpServerDownTest.java`; mcp-client `Tests run: 1, Failures: 0 — BUILD SUCCESS`; roadmap corrected (commit `75f4cc4`) |
| 5 | Repo hygiene: `*.log` ignored in springai; both repos pushed; CI verifying | Commits `ef6bf72` (springai), client push, `02537c9`/`75f4cc4` (handbook) |

**Interview stories advanced:** #2 Architecture — closed with structural fix + parity tests; #5 Distributed systems — the lazy-connection finding is a stronger story than the planned fail-fast demo: "my test falsified my assumption."

## Session of 29 December 2026 (part 5) — Milestone 4 complete: structured observability

| # | Outcome | Evidence |
| --- | --- | --- |
| 1 | `ObservabilityService` — `ai.tools` logger: one JSON line per tool call (name, args, typed result, latency); testable formatters | Commit `ff77eea` |
| 2 | All four model endpoints wrapped with timing + error classification under `ai.model`; exceptions rethrown | `ChatController.java` |
| 3 | Token accounting via Spring AI observation logs (DEBUG) | `application.yml` |
| 4 | Privacy rule tested (no user message content); escaping tested (injection-safe log lines) | `ObservabilityServiceTest.java` (4 tests) |
| 5 | Suite green: `Tests run: 16, Failures: 0 — BUILD SUCCESS`; pushed | Commit `ff77eea` |

## Session of 29 December 2026 (part 4) — Milestone 3 complete: typed tools, Java-owned eligibility

Typed records (`WorkingDaysResult`, `BalanceResult`, `LeaveEligibility`), deterministic `LeaveEligibilityService`, `assessEligibility` tool, security-invariant test (injected wording cannot flip a decision) — `Tests run: 12, Failures: 0 — BUILD SUCCESS`. Commit `006eec9`.

## Session of 29 December 2026 (part 3) — Milestone 2 executed end-to-end on the local model

Ollama profile wired (Google autoconfig conflict found and excluded); Gemini run blocked by `429 RESOURCE_EXHAUSTED`; **full 20-case extraction evaluation on phi4-mini: 61.1% overall** (employee 38.9%, leaveType 27.8%, startDate 88.9%, endDate 77.8%, reason 72.2%) with headline findings: canonical-value drift, over-abstention, silently corrupted year (2026→2023), correct abstentions on relative dates and injection text; two runner bugs found by the run and fixed (`345a2c4`, `d653fe8`).

## Session of 28–29 December 2026 — Milestone 1 (reproducible baseline) completed

Offline test suite (6 plain-JUnit tests), holiday bug reproduced as failing test then fixed (`78ea9ff` → `7c36643`), CI workflow, Spring AI BOM 2.0.1 → 2.1.1 both repos, mcp-client release 17 → 21 (`f09d5a3`), DI cleanup (`3392405`), Experiment 1 recorded, roadmap rewritten (10 milestones, identity at M9 by owner decision), `AGENTS.md` added.

## Session of 14 November 2026 — planning only

12-week dated schedule created; 1 November review migrated. No code. (Later retired for effort-based durations.)

## Session of 1 November 2026 — initial review (historical)

Five patterns documented; holiday mismatch, disabled tests, duplicated balances, DI bypass, release-17 issue found; 0 tests executed. Preserved in [reviews/INITIAL-PROJECT-REVIEW.md](reviews/INITIAL-PROJECT-REVIEW.md).

---

## Open items carried forward

- **Live verification bundle (one server-up session, ollama profile, no quota needed):** boot server → `POST /leave-assessment` → grep `ai.tools` for the `assessEligibility` trace (closes M3+M4 live evidence); start client → `/mcp-chat` end-to-end answer + over-the-wire MCP discovery/invocation trace (closes M5 live evidence).
- **Extraction v1→v2 before/after** — canonicalize `leaveType` or prompt tweak, re-run `python -u eval/run_extraction_eval.py`.
- **Gemini comparison run** after the quota resets (https://aistudio.google.com/rate-limit) — two-model portfolio criterion.
- **MCP startup health indicator** (actuator health or custom check) so the lazy-connection degraded state becomes visible — ops improvement from the M5 finding.
- Next milestone per roadmap: **6 — Conversation and orchestration**.

Standing instruction in force (29 Dec 2026): documentation and progress entries are updated automatically as work completes — see `AGENTS.md` at the workspace root.
