# Learning experiments and interview evidence

First experiment recorded 28 December 2026 (session started 28 Dec, test log finished 29 Dec IST). Show what you personally tested and learned here.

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
- **Next change:** inject the service via Spring and source holidays from configuration; then move to the extraction evaluation milestone.
- **Interview explanation in two sentences:** "Policy documentation promised holiday exclusion but the calculator only skipped weekends — a failing unit test made the disagreement provable, and the fix added a configurable holiday set plus clean invalid-date handling. The regression test now guards both behaviors offline, with no model or API key involved."

| Experiment | Cases | Evidence |
| --- | --- | --- |
| Calendar matches policy | Weekday, weekend, synthetic holiday, reversed range, invalid date | **Done** — red `78ea9ff` → green `7c36643`, 6/6 offline |
| Local/MCP balance parity | John, Mary, Alex, unknown, spaces, blank | Planned |
| Extraction baseline | 20 labeled messages, including ambiguity | Planned |

## Portfolio claim checks

- Describe features present in the referenced commit.
- Link evidence for quantitative claims.
- State dataset size, configuration, and limitations.
- Distinguish implemented, tested, and planned work.
- Show a failure and fix in plain language.
