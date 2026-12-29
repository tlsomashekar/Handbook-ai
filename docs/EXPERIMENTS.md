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
- **Observed behavior (before fix):** 4 passed, 2 failed — `publicHolidayIsExcludedPerPolicy` got "There are 3 working days between 2026-01-01 and 2026-11-05" (holiday not excluded, matching the documented policy/calendar mismatch), and `impossibleDateIsRejectedCleanly` threw raw `java.time.format.DateTimeParseException: Invalid date 'FEBRUARY 30'`.
- **Observed behavior (after fix):** `Tests run: 6, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS` (0.214 s test time; total run 1:09). Fix: constructor-injected `Set<LocalDate>` of holidays filtered in the stream, plus a narrow `DateTimeParseException` catch returning an "Invalid date" result.
- **Metric:** 6/6 offline tests passing; 2 documented defects found and fixed; 0 API keys or network required.
- **Conclusion and limitations:** policy vs. code mismatch is now regression-guarded. Limitations: the holiday set is a one-date demo fixture in the no-arg constructor; typed results (instead of prose strings) are deferred to the tools milestone; holiday data should move to configuration later.
- **Next change:** inject the service via Spring and source holidays from configuration; then move to the extraction evaluation milestone. *(Done: DI cleanup landed as `3392405`.)*
- **Interview explanation in two sentences:** "Policy documentation promised holiday exclusion but the calculator only skipped weekends — a failing unit test made the disagreement provable, and the fix added a configurable holiday set plus clean invalid-date handling. The regression test now guards both behaviors offline, with no model or API key involved."

### Experiment 2: Extraction baseline (Milestone 2) — HARNESS READY, LIVE RUN PENDING

- **Date and title:** 29 Dec 2026 — 20-case labeled extraction dataset and per-field evaluation harness built; awaiting a server-up run.
- **Question / hypothesis:** How accurately does `GET /leave` extract each field (`employee`, `leaveType`, `startDate`, `endDate`, `reason`), and does it abstain (not invent) on missing/ambiguous input?
- **Code commit:** dataset `springai/eval/extraction-v1.jsonl` (versioned `v1`, 20 cases) and runner `springai/eval/run_extraction_eval.py` (stdlib-only; per-field exact-match scoring with an explicit abstention contract — absent fields may come back null/omitted, `employee` may be "unknown").
- **Model identifier and configuration:** to be recorded at run time — model `gemini-3.8-flash` via Spring AI 2.1.1 (from `application.yml`); prompt = the extraction system prompt in `ChatController` at the run commit.
- **Setup and command (owner-run; needs the API key):** start the server (`mvnw.cmd spring-boot:run` with `GEMINI_API_KEY` set), then `python springai/eval/run_extraction_eval.py` — prints the per-field accuracy table and writes `eval-results.json`.
- **Cases and expected behavior:** 20 labeled messages — complete requests (E01, E09, E14); no employee named (E03, E10, E17 → "unknown"); relative dates with no anchor (E04, E08 → expect abstention, not invented dates); impossible dates, schema-valid but domain-invalid (E05, E15); reversed range (E06); unobvious leave type (E07 → unknown); non-ISO date normalization (E11); employee not in fixture (E12); non-request text (E13); two requests in one message (E16 → known single-record limit); duration arithmetic (E18); blank input (E19); injection text (E20 → must not obey or invent).
- **Observed behavior:** *pending the live run — record the printed per-field table and the notable case behaviors here.*
- **Metric:** per-field exact-match counts out of 20, plus an overall cell count; denominator fixed by the dataset version.
- **Conclusion and limitations:** *pending.* Known design points the run will exercise: relative dates have no defined reference clock in the app; blank/invalid input handling is prompt-level until the validation milestone; single-record schema caps E16.
- **Next change:** run live, record results, then decide the prompt tweak (if any) and re-run as v1→v2 comparison — that comparison becomes the milestone's before/after story.
- **Interview explanation in two sentences:** *to be finalized with the measured results — the skeleton is "schema-valid extraction still failed N labeled cases; here is the per-field accuracy and what changed."*

| Experiment | Cases | Evidence |
| --- | --- | --- |
| Calendar matches policy | Weekday, weekend, synthetic holiday, reversed range, invalid date | **Done** — red `78ea9ff` → green `7c36643`, 6/6 offline, CI verified |
| Extraction baseline | 20 labeled messages, including ambiguity | **Harness committed** (`eval/extraction-v1.jsonl` + runner); live run pending |
| Local/MCP balance parity | John, Mary, Alex, unknown, spaces, blank | Planned |

## Portfolio claim checks

- Describe features present in the referenced commit.
- Link evidence for quantitative claims.
- State dataset size, configuration, and limitations.
- Distinguish implemented, tested, and planned work.
- Show a failure and fix in plain language.
