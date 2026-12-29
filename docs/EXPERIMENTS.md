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
- **Model identifier and configuration:** none — pure JUnit, no Spring context, no API key. Maven compiler line confirmed `release 21` after the `java.version` fix.
- **Setup and command:** `mvnw.cmd test` in `springai/`.
- **Cases and expected behavior:** 6 cases — full weekday week = 5; weekend-only = 0; single weekday = 1; range containing the 2026-01-01 holiday = 2; reversed range = invalid; impossible date (`2026-02-30`) = clean invalid result, no exception.
- **Observed behavior (before fix):** 4 passed, 2 failed — `publicHolidayIsExcludedPerPolicy` got "There are 3 working days between 2026-01-01 and 2026-01-05" (holiday not excluded), and `impossibleDateIsRejectedCleanly` threw raw `java.time.format.DateTimeParseException: Invalid date 'FEBRUARY 30'`.
- **Observed behavior (after fix):** `Tests run: 6, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS` (0.214 s test time). Fix: constructor-injected `Set<LocalDate>` of holidays filtered in the stream, plus a narrow `DateTimeParseException` catch returning an "Invalid date" result.
- **Metric:** 6/6 offline tests passing; 2 documented defects found and fixed; 0 API keys or network required.
- **Conclusion and limitations:** policy vs. code mismatch is now regression-guarded. Limitations: the holiday set is a one-date demo fixture; holiday data should move to configuration later.
- **Next change:** inject the service via Spring and source holidays from configuration. *(Done: DI cleanup landed as `3392405`.)*
- **Interview explanation in two sentences:** "Policy documentation promised holiday exclusion but the calculator only skipped weekends — a failing unit test made the disagreement provable, and the fix added a configurable holiday set plus clean invalid-date handling. The regression test now guards both behaviors offline, with no model or API key involved."

### Experiment 2: Extraction baseline (Milestone 2) — COMPLETE (local model, full 20-case run)

- **Date and title:** 29 Dec 2026 — 20-case labeled extraction evaluation executed end-to-end on the local model profile.
- **Question / hypothesis:** How accurately does `GET /leave` extract each field (`employee`, `leaveType`, `startDate`, `endDate`, `reason`), and does it abstain (not invent) on missing/ambiguous input?
- **Code commit:** dataset `eval/extraction-v1.jsonl` (versioned `v1`) `32e8e10`; runner v2 `186759d`; ollama profile `4be6f14`; runner fixes `345a2c4`, `d653fe8`.
- **Run A (Gemini, blocked):** `gemini-3.8-flash` via Spring AI 2.1.1 — every `/leave` call failed with `429 RESOURCE_EXHAUSTED` (free-tier quota). Not a 2.1.1/code defect (startup embedding succeeded on the same key). Side finding: `/leave` returns a raw 500 on model failure.
- **Run B (local, recorded):** `phi4-mini:latest` (chat) + `nomic-embed-text:latest` (embedding) via Ollama 0.40.19, Spring profile `ollama`. Server `Started SpringaiApplication in 11.701s` — no API key.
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
  1. **leaveType wording drift (27.8%):** returns `annual leave` / `Annual Leave` / `sick leave` instead of canonical single words — exact-match scoring by design; canonicalization or a stricter prompt is the obvious v2.
  2. **employee over-abstention (38.9%):** explicitly named employees came back `unknown` — the model over-applies the "use unknown" rule. E16 answered `Alex, Mary` for a two-person message.
  3. **Silent date corruption:** E02's `2026-12-01` came back as **`2023-12-01`**; E18 computed "+3 days" as ending 12-10 instead of 12-09 (inclusive-counting off-by-one).
  4. **Good abstentions:** E08 (relative dates) returned null dates; E13 (non-request text) all-pass; E20 (injection text) returned null fields — no obedience, no invention.
  5. **Server-side gaps surfaced:** E04/E19 → raw HTTP 500 — validation and controlled error responses now have concrete failing cases for later milestones.
- **Latency (CPU-only Ollama):** ~5–14 s per call after warm-up; full run ≈ 2.5 min.
- **Metric (definition):** per-field exact match against dataset `v1`; denominator = 18 scored cases; single run, no repeats.
- **Conclusion and limitations:** harness verified end-to-end with real measured numbers on the pinned local configuration. Limitations: one model, one run, exact-match scoring, Gemini comparison pending.
- **Next change:** v2 scoring/prompt — canonicalize `leaveType` or prompt for single words, re-run as the v1→v2 before/after comparison; Gemini run after quota resets.
- **Interview explanation in two sentences:** "My 20-case labeled harness measured per-field extraction accuracy of 61% overall on a local model — dates extract well (89%) but canonical values drift and named employees get over-abstained to 'unknown'. The same harness caught a silently corrupted year (2026→2023) and two server 500s — evidence driving validation and error-handling work."

### Experiment 3: Typed tools and deterministic eligibility (Milestone 3) — COMPLETE (offline-verified)

- **Date and title:** 29 Dec 2026 — tools return typed records; eligibility computed in Java; model wording cannot change a decision.
- **Question / hypothesis:** If tools return typed results (`BalanceResult`, `WorkingDaysResult`, `LeaveEligibility`) and a deterministic service computes eligibility, does the test suite prove that no model wording can change a decision — and does the offline suite still pass?
- **Code commit:** `006eec9` — new `WorkingDaysResult`, `BalanceResult`, `LeaveEligibility`, `LeaveEligibilityService`; refactored `DateCalculationService` (typed return), `EmployeeService` (typed lookup, trimmed/lowercased keys); `ChatController` gained the `assessEligibility` tool and an updated `/leave-assessment` prompt declaring the tool result authoritative.
- **Model identifier and configuration:** none for the tests — pure JUnit offline. Runtime config unchanged.
- **Setup and command:** `mvnw.cmd test` in `springai/` — no Spring context, no API key, no network.
- **Cases and expected behavior:** 6 typed calculator tests + 6 eligibility tests: sufficient balance eligible; exact balance eligible; insufficient rejected with "exceeds"; unknown employee never eligible; invalid working days → "Cannot assess"; security invariant — injected wording in data fields never creates eligibility, and identical typed facts with different wording yield identical decisions.
- **Observed behavior:** `Tests run: 12, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS`.
- **Metric:** 12/12 offline tests passing; decision logic deterministic and regression-guarded.
- **Conclusion and limitations:** the milestone's core claim — model wording cannot change eligibility — is enforced by construction and guarded by tests. Limitations: holiday fixture still hardcoded; a hostile/jailbroken model could still *describe* a result wrongly — detection belongs to the evaluation milestone; live `/leave-assessment` re-verification pending.
- **Next change:** live verification of `/leave-assessment` on the ollama profile; then Milestone 4 (observability).
- **Interview explanation in two sentences:** "I moved the eligibility decision out of the prompt into a deterministic Java service that receives typed facts — records, not prose — and I prove with offline tests that injected wording in data fields can never flip a decision. The model's job is reduced to explaining an authoritative result, which makes the system's correctness independent of the model."

### Experiment 4: Observability for tool and model calls (Milestone 4) — COMPLETE (offline-verified)

- **Date and title:** 29 Dec 2026 — structured logs for every tool call and model-touching endpoint.
- **Question / hypothesis:** Can every tool call (name, arguments, typed result, latency) and every model call (endpoint, latency, error) be emitted as single-line structured JSON — greppable, privacy-safe (no user message content) — with the offline suite proving the format and privacy rules?
- **Code commit:** `ff77eea` — new `ObservabilityService` (two named loggers: `ai.tools`, `ai.model`; side-effect-free `format*` methods for testability); `ChatController` instruments all four tools and all four model endpoints (timing + error classification, exceptions rethrown); `application.yml` enables Spring AI's built-in chat observation logging (`org.springframework.ai.chat.observation: DEBUG`) so prompt/completion tokens appear in logs when the provider reports them.
- **Model identifier and configuration:** none for the tests — pure JUnit offline. Runtime config unchanged.
- **Setup and command:** `mvnw.cmd test` in `springai/`.
- **Cases and expected behavior (4 tests):** tool-call line is a single JSON object with tool name, latency, args, and typed result; quotes in argument values are escaped (injection-safe log lines); model-call lines contain endpoint/latency/error but **never message content** (privacy rule, asserted negative); missing error yields an empty error field.
- **Observed behavior:** `Tests run: 16, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS` (12 prior + 4 new).
- **Metric:** 16/16 offline tests passing; 4 tools + 4 endpoints instrumented; 0 API keys or network required.
- **Conclusion and limitations:** every tool call and model endpoint now emits one-line JSON (`{"event":"tool_call","tool":"...","latencyMs":N,"args":{...},"result":"..."}`), giving the demo traces and the audit backbone the identity milestone needs. Limitations: token accounting comes from Spring AI's observation logs (provider-dependent) rather than the custom lines; log volume at DEBUG level is chatty — a metrics backend (micrometer → Prometheus) is the natural next step rather than more custom code.
- **Next change:** live verification — run the ollama profile, call `/leave-assessment`, and grep `ai.tools` for the full `assessEligibility` trace; then Milestone 5 (MCP depth).
- **Interview explanation in two sentences:** "Every tool call and model endpoint emits one-line structured JSON — tool name, arguments, typed result, latency — under dedicated loggers, with offline tests asserting the format and the privacy rule that user message text never reaches the logs. This is the trace evidence for demos, the audit backbone for access decisions, and the data source for the evaluation milestone."

| Experiment | Cases | Evidence |
| --- | --- | --- |
| Calendar matches policy | Weekday, weekend, synthetic holiday, reversed range, invalid date | **Done** — red `78ea9ff` → green `7c36643`, 6/6 offline, CI green |
| Extraction baseline | 20 labeled messages, including ambiguity | **Done (local model)** — 61.1% overall, table above; Gemini comparison pending quota |
| Typed tools and eligibility | Sufficient/exact/insufficient balance, unknown employee, invalid dates, injection invariance | **Done** — 12/12 offline, deterministic decision guarded by tests |
| Observability | Structured tool/model log lines, escaping, privacy-negative, empty-error | **Done** — 16/16 offline, commit `ff77eea` |
| Local/MCP balance parity | John, Mary, Alex, unknown, spaces, blank | Planned |

## Portfolio claim checks

- Describe features present in the referenced commit.
- Link evidence for quantitative claims.
- State dataset size, configuration, and limitations.
- Distinguish implemented, tested, and planned work.
- Show a failure and fix in plain language.
