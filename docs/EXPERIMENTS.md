# Learning experiments and interview evidence

Experiments recorded as they complete; see also the [session log](SESSION-LOG.md). Show what you personally tested and learned here.

## Experiment template

```text
Date and title:
Question / hypothesis:
Code commit:
Model identifier and configuration (if applicable):
Prompt / policy / dataset version:
Setup and command:
Cases and expected behavior:
Observed behavior (include failures):
Metric, numerator, denominator, and repeats:
Latency and token usage (if measured):
Conclusion and limitations:
Next change:
Interview explanation in two sentences:
```

Use synthetic fixtures; never record secrets or real employee data.

## Experiments

### Experiment 1: Calendar matches policy (holiday exclusion) — COMPLETE

- **Date and title:** 28 Dec 2026 — reproduce and fix the policy/calendar holiday mismatch.
- **Question / hypothesis:** `LeavePolicyService` promises public holidays are excluded, but `DateCalculationService` only excludes weekends. A unit test should expose this, and a minimal fix should turn it green without breaking correct behavior.
- **Code commit:** red state `78ea9ff` (tests + CI workflow), fix `7c36643` (holiday support); mcp-client build alignment `f09d5a3`.
- **Model identifier and configuration:** none — pure JUnit, no Spring context, no API key.
- **Setup and command:** `mvnw.cmd test` in `springai/`.
- **Cases and expected behavior:** 6 cases — full weekday week = 5; weekend-only = 0; single weekday = 1; range containing the 2026-01-01 holiday = 2; reversed range = invalid; impossible date (`2026-02-30`) = clean invalid result, no exception.
- **Observed behavior (before fix):** 4 passed, 2 failed — holiday not excluded (3 instead of 2 working days); raw `DateTimeParseException` on the impossible date.
- **Observed behavior (after fix):** `Tests run: 6, Failures: 0 — BUILD SUCCESS`. Fix: constructor-injected `Set<LocalDate>` of holidays + narrow `DateTimeParseException` catch.
- **Metric:** 6/6 offline tests; 2 defects found and fixed; 0 API keys or network.
- **Conclusion and limitations:** mismatch regression-guarded; holiday fixture still hardcoded, should move to configuration.
- **Next change:** inject via Spring; move to extraction evaluation. *(Done: DI cleanup `3392405`.)*
- **Interview explanation in two sentences:** "Policy documentation promised holiday exclusion but the calculator only skipped weekends — a failing unit test made the disagreement provable, and the fix added a configurable holiday set plus clean invalid-date handling. The regression test now guards both behaviors offline, with no model or API key involved."

### Experiment 2: Extraction baseline (Milestone 2) — COMPLETE (local model, full 20-case run)

- **Date and title:** 29 Dec 2026 — 20-case labeled extraction evaluation executed end-to-end on the local model profile.
- **Question / hypothesis:** How accurately does `GET /leave` extract each field (`employee`, `leaveType`, `startDate`, `endDate`, `reason`), and does it abstain (not invent) on missing/ambiguous input?
- **Code commit:** dataset `eval/extraction-v1.jsonl` (versioned `v1`) `32e8e10`; runner v2 `186759d`; ollama profile `4be6f14`; runner fixes `345a2c4`, `d653fe8`.
- **Run A (Gemini, blocked):** `gemini-3.8-flash` via Spring AI 2.1.1 — every `/leave` call failed with `429 RESOURCE_EXHAUSTED` (free-tier quota). Not a 2.1.1/code defect (startup embedding succeeded on the same key). Side finding: `/leave` returns a raw 500 on model failure.
- **Run B (local, recorded):** `phi4-mini:latest` (chat) + `nomic-embed-text:latest` (embedding) via Ollama 0.40.19, Spring profile `ollama`. Server booted in 11.701 s — no API key.
- **Results (18 of 20 cases scored; E04 and E19 failed with server-side 500s):**

  | Field | Correct / scored | Accuracy |
  | --- | --- | --- |
  | employee | 7 / 18 | **38.9%** |
  | leaveType | 5 / 18 | **27.8%** |
  | startDate | 16 / 18 | **88.9%** |
  | endDate | 14 / 18 | **77.8%** |
  | reason | 13 / 18 | **72.2%** |
  | **Overall** | **55 / 90** | **61.1%** |

- **Failure patterns:**
  1. **leaveType wording drift (27.8%):** `annual leave` / `Annual Leave` / `sick leave` instead of canonical single words — exact-match scoring by design.
  2. **employee over-abstention (38.9%):** explicitly named employees came back `unknown`; E16 answered `Alex, Mary` for a two-person message.
  3. **Silent date corruption:** E02's `2026-12-01` came back as **`2023-12-01`**; E18 computed "+3 days" as ending 12-10 instead of 12-09.
  4. **Good abstentions:** E08 (relative dates) → null dates; E13 (non-request text) all-pass; E20 (injection text) → null fields, no obedience.
  5. **Server-side gaps surfaced:** E04/E19 → raw HTTP 500 — concrete failing cases for the validation/failure milestones.
- **Latency (CPU-only Ollama):** ~5–14 s per call; full run ≈ 2.5 min.
- **Metric (definition):** per-field exact match against dataset `v1`; denominator = 18 scored cases; single run, no repeats.
- **Conclusion and limitations:** harness verified end-to-end with measured numbers on the pinned local configuration. Limitations: one model, one run, exact-match scoring, Gemini comparison pending.
- **Next change:** v2 scoring/prompt — canonicalize `leaveType` or prompt for single words, re-run as the v1→v2 before/after; Gemini run after quota resets.
- **Interview explanation in two sentences:** "My 20-case labeled harness measured per-field extraction accuracy of 61% overall on a local model — dates extract well (89%) but canonical values drift and named employees get over-abstained to 'unknown'. The same harness caught a silently corrupted year (2026→2023) and two server 500s — evidence driving validation and error-handling work."

### Experiment 3: Typed tools and deterministic eligibility (Milestone 3) — COMPLETE (offline-verified)

- **Date and title:** 29 Dec 2026 — tools return typed records; eligibility computed in Java; model wording cannot change a decision.
- **Question / hypothesis:** If tools return typed results and a deterministic service computes eligibility, does the test suite prove no model wording can change a decision — and does the offline suite still pass?
- **Code commit:** `006eec9` — new `WorkingDaysResult`, `BalanceResult`, `LeaveEligibility`, `LeaveEligibilityService`; typed `DateCalculationService`/`EmployeeService`; `assessEligibility` tool in `ChatController`; `/leave-assessment` prompt declares the tool result authoritative.
- **Setup and command:** `mvnw.cmd test` — no Spring context, no API key, no network.
- **Cases:** 6 typed calculator tests + 6 eligibility tests, including the security invariant — injected wording in data fields never creates eligibility; identical facts with different wording yield identical decisions.
- **Observed behavior:** `Tests run: 12, Failures: 0, Errors: 0 — BUILD SUCCESS`.
- **Metric:** 12/12 offline tests; decision logic deterministic and regression-guarded.
- **Conclusion and limitations:** model wording cannot change eligibility — enforced by construction, guarded by tests. Limitations: holiday fixture hardcoded; a jailbroken model could still *describe* results wrongly (detection → evaluation milestone); live `/leave-assessment` re-verification pending.
- **Next change:** live verification on the ollama profile; then Milestone 4 (observability). *(Done: `ff77eea`.)*
- **Interview explanation in two sentences:** "I moved the eligibility decision out of the prompt into a deterministic Java service that receives typed facts — records, not prose — and I prove with offline tests that injected wording in data fields can never flip a decision. The model's job is reduced to explaining an authoritative result, which makes the system's correctness independent of the model."

### Experiment 4: Observability for tool and model calls (Milestone 4) — COMPLETE (offline-verified)

- **Date and title:** 29 Dec 2026 — structured logs for every tool call and model-touching endpoint.
- **Question / hypothesis:** Can every tool call (name, arguments, typed result, latency) and every model call (endpoint, latency, error) be emitted as single-line structured JSON — greppable, privacy-safe — with the offline suite proving format and privacy rules?
- **Code commit:** `ff77eea` — new `ObservabilityService` (`ai.tools` / `ai.model` loggers, side-effect-free formatters); `ChatController` instruments all four tools and endpoints; `application.yml` enables Spring AI chat observation logging (tokens when the provider reports them).
- **Cases (4 tests):** tool line is single JSON with tool/latency/args/typed result; quotes in args escaped (injection-safe); model lines never carry message content (asserted negative); empty error field when no error.
- **Observed behavior:** `Tests run: 16, Failures: 0 — BUILD SUCCESS`.
- **Metric:** 16/16 offline tests; 4 tools + 4 endpoints instrumented.
- **Conclusion and limitations:** one-line JSON traces now exist for demos and are the audit backbone for the identity milestone. Limitations: token accounting is provider-dependent via observation logs; DEBUG log volume is chatty — a metrics backend (micrometer → Prometheus) is the next step rather than more custom code.
- **Next change:** live trace capture on the ollama profile; then Milestone 5 (MCP depth). *(Done this session.)*
- **Interview explanation in two sentences:** "Every tool call and model endpoint emits one-line structured JSON — tool name, arguments, typed result, latency — under dedicated loggers, with offline tests asserting the format and the privacy rule that user message text never reaches the logs. This is the trace evidence for demos, the audit backbone for access decisions, and the data source for the evaluation milestone."

### Experiment 5: MCP depth — parity and server-down behavior (Milestone 5) — COMPLETE (offline-verified)

- **Date and title:** 29 Dec 2026 — all three tools exposed over MCP through shared services; parity pinned by tests; the client's server-down behavior recorded — and the test **corrected the plan's assumption**.
- **Question / hypothesis:** Do the MCP tools and local tools return identical results once both delegate to shared services, and what does the client actually do when the MCP server is unreachable?
- **Code commit:** server — `feat: expose all three tools over MCP via shared services` (rewrote `LeaveMcpTools`: injected `EmployeeService`/`LeavePolicyService`/`DateCalculationService`, deleted the duplicated balance switch, added `get_leave_policy` and `count_working_days` MCP tools); client — `test: record lazy-connection server-down behavior of the MCP client` (`ef6bf72` gitignore chore also landed). Parity suite: `LeaveMcpToolsParityTest` (4 tests).
- **Model identifier and configuration:** none for the tests — pure JUnit offline; the server-down test uses a dummy key (property binding only), a dead port, and a 2 s request timeout.
- **Setup and command:** `mvnw.cmd test` in `springai/` and in `mcp-client/`.
- **Cases and expected behavior:** parity — MCP balance result equals the shared-service result for known names, whitespace-padded names, unknown, blank, and null; working-days parity across valid, holiday-containing, weekend-only, reversed, and impossible ranges; policy exposed non-empty. Server-down — first written expecting fail-fast startup.
- **Observed behavior:** springai `Tests run: 20, Failures: 0 — BUILD SUCCESS` (16 prior + 4 parity). The client test's **first version failed with `AssertionFailedError: Expected RuntimeException to be thrown, but nothing was thrown`** — direct evidence that the Spring AI 2.1.1 synchronous MCP client connects **lazily**: with the server unreachable, the context starts and Tomcat binds, and the failure would only surface at the first tool invocation. The test was corrected to assert the actual behavior (`clientStartsLazilyWhenMcpServerIsUnreachable`); mcp-client `Tests run: 1, Failures: 0 — BUILD SUCCESS`.
- **Metric:** 20/20 server-side offline tests; 1/1 client-side; parity invariant pinned; server-down behavior recorded as automation (fail-lazy).
- **Conclusion and limitations:** local/remote result drift is now structurally impossible (one shared service layer, parity-guarded) — interview story #2 closed. The server-down finding is operationally important: **a dead MCP server produces a client that looks healthy but cannot use its tools.** Limitations: no live over-the-wire discovery/invocation trace yet (needs a server-up session); no request-time failure test of the lazy path (would need a model call or an MCP-level test harness).
- **Next change:** add a startup health indicator for the MCP connection (actuator health or a custom check) so the degraded state is visible — feeds the ops/identity work; capture the live discovery/invocation trace.
- **Interview explanation in two sentences:** "I deleted the duplicated MCP balance logic so local and remote tools delegate to one shared service layer, with offline parity tests pinning identical results across normal, whitespace-padded, unknown, and invalid inputs. My server-down test then falsified my own fail-fast assumption — Spring AI's sync MCP client connects lazily, so an unreachable server yields a healthy-looking client, which is why I now track startup health reporting as an ops requirement."

| Experiment | Cases | Evidence |
| --- | --- | --- |
| Calendar matches policy | Weekday, weekend, synthetic holiday, reversed range, invalid date | **Done** — red `78ea9ff` → green `7c36643`, 6/6 offline, CI green |
| Extraction baseline | 20 labeled messages, including ambiguity | **Done (local model)** — 61.1% overall; Gemini comparison pending quota |
| Typed tools and eligibility | Sufficient/exact/insufficient balance, unknown employee, invalid dates, injection invariance | **Done** — 12/12 offline |
| Observability | Structured tool/model log lines, escaping, privacy-negative, empty-error | **Done** — 16/16 offline, `ff77eea` |
| MCP parity + server-down | Known/padded/unknown/blank names, 5 date ranges, lazy-connect behavior | **Done** — 20/20 + 1/1 offline; shared service layer, parity pinned |

## Portfolio claim checks

- Describe features present in the referenced commit.
- Link evidence for quantitative claims.
- State dataset size, configuration, and limitations.
- Distinguish implemented, tested, and planned work.
- Show a failure and fix in plain language.
