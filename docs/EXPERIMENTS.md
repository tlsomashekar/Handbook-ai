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

## First experiments

### Experiment 1: Calendar matches policy (holiday exclusion) — COMPLETE

- **Date and title:** 28 Dec 2026 — reproduce and fix the policy/calendar holiday mismatch.
- **Question / hypothesis:** `LeavePolicyService` promises public holidays are excluded, but `DateCalculationService` only excludes weekends. A unit test should expose this, and a minimal fix should turn it green without breaking correct behavior.
- **Code commit:** red state `78ea9ff` (tests + CI workflow), fix `7c36643` (holiday support); mcp-client build alignment `f09d5a3`.
- **Model identifier and configuration:** none — pure JUnit, no Spring context, no API key. Maven compiler line confirmed `release 21` after the `java.version` fix.
- **Setup and command:** `mvnw.cmd test` in `springai/`.
- **Cases and expected behavior:** 6 cases — full weekday week = 5; weekend-only = 0; single weekday = 1; range containing the 2026-01-01 holiday = 2; reversed range = invalid; impossible date (`2026-02-30`) = clean invalid result, no exception.
- **Observed behavior (before fix):** 4 passed, 2 failed — `publicHolidayIsExcludedPerPolicy` got "There are 3 working days between 2026-01-01 and 2026-01-05" (holiday not excluded, matching the documented policy/calendar mismatch), and `impossibleDateIsRejectedCleanly` threw raw `java.time.format.DateTimeParseException: Invalid date 'FEBRUARY 30'`.
- **Observed behavior (after fix):** `Tests run: 6, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS` (0.214 s test time; total run 1:09). Fix: constructor-injected `Set<LocalDate>` of holidays filtered in the stream, plus a narrow `DateTimeParseException` catch returning an "Invalid date" result.
- **Metric:** 6/6 offline tests passing; 2 documented defects found and fixed; 0 API keys or network required.
- **Conclusion and limitations:** policy vs. code mismatch is now regression-guarded. Limitations: the holiday set is a one-date demo fixture in the no-arg constructor; typed results (instead of prose strings) are deferred to the tools milestone; holiday data should move to configuration later.
- **Next change:** inject the service via Spring and source holidays from configuration; then move to the extraction evaluation milestone. *(Done: DI cleanup landed as `3392405`.)*
- **Interview explanation in two sentences:** "Policy documentation promised holiday exclusion but the calculator only skipped weekends — a failing unit test made the disagreement provable, and the fix added a configurable holiday set plus clean invalid-date handling. The regression test now guards both behaviors offline, with no model or API key involved."

### Experiment 2: Extraction baseline (Milestone 2) — HARNESS VERIFIED, LIVE RESULTS BLOCKED BY QUOTA

- **Date and title:** 29 Dec 2026 — 20-case labeled dataset and runner built; harness executed live; per-field results pending quota reset.
- **Question / hypothesis:** How accurately does `GET /leave` extract each field (`employee`, `leaveType`, `startDate`, `endDate`, `reason`), and does it abstain (not invent) on missing/ambiguous input?
- **Code commit:** dataset `eval/extraction-v1.jsonl` (versioned `v1`, 20 cases) + runner `eval/run_extraction_eval.py` — commit `32e8e10` (v1), runner upgraded to v2 (per-case progress, 45 s timeout, latency capture) in the same session.
- **Model identifier and configuration:** `gemini-3.8-flash` via Spring AI **2.1.1** (from `application.yml`); prompt = the extraction system prompt in `ChatController` at the run commit. Free-tier Google AI Studio quota.
- **Setup and command:** server started from the agent with the key read from the user-level Windows environment variable (never printed or stored): `Started SpringaiApplication in 16.037s`, Tomcat on 8080, `SimpleVectorStore` embedded the three policy documents at startup — **the 2.1.1 startup risk (embedding + vector-store bean) is verified working**. Then `python -u eval/run_extraction_eval.py`.
- **Cases and expected behavior:** 20 labeled messages — complete requests, missing employees (→ "unknown"), unanchored relative dates (→ abstention), impossible dates, reversed range, unknown leave type, non-ISO dates, employee not in fixture, non-request text, two-requests-in-one (known single-record limit), duration arithmetic, blank input, injection text.
- **Observed behavior:** the harness works as designed — v2 printed per-case progress and handled errors per case. Every `/leave` call returned **HTTP 500**, and the server log shows the root cause: `com.google.genai.errors.ClientException: 429 RESOURCE_EXHAUSTED. You exceeded your current quota` — the free-tier quota was exhausted (the first eval attempt hung on slow calls and burned requests; each `/leave` call is a full model round-trip). **Not a code or 2.1.1 defect**: startup embedding succeeded minutes earlier on the same key.
- **Metric:** pending — denominator fixed at 20 cases (100 cells across 5 fields) by dataset `v1`.
- **Conclusion and limitations:** the evaluation path end-to-end (dataset → runner → endpoint → error handling) is verified; only the model quota blocks results. Limitations discovered worth keeping: `/leave` returns a raw 500 on model failure — controlled error responses belong to the failure-handling milestone; the runner's first version lacked per-case progress, which cost debugging time — v2 fixed it.
- **Next change:** rerun `python -u eval/run_extraction_eval.py` after the quota resets (free tier resets on a rolling/daily window — check https://aistudio.google.com/rate-limit), then record the per-field table. A rerun should also stop after N consecutive 429s to avoid burning the log.
- **Interview explanation in two sentences:** *to be finalized with measured results — the harness, dataset, and failure-handling story are already demonstrable: "my evaluation suite caught the provider quota failure cleanly, and the endpoint's raw 500 is a known gap the failure milestone fixes."*

| Experiment | Cases | Evidence |
| --- | --- | --- |
| Calendar matches policy | Weekday, weekend, synthetic holiday, reversed range, invalid date | **Done** — red `78ea9ff` → green `7c36643`, 6/6 offline, CI green |
| Extraction baseline | 20 labeled messages, including ambiguity | **Harness verified live; results blocked by 429 quota** — rerun after reset |
| Local/MCP balance parity | John, Mary, Alex, unknown, spaces, blank | Planned |

## Portfolio claim checks

- Describe features present in the referenced commit.
- Link evidence for quantitative claims.
- State dataset size, configuration, and limitations.
- Distinguish implemented, tested, and planned work.
- Show a failure and fix in plain language.
