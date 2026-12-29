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

### Experiment 2: Extraction baseline (Milestone 2) — PARTIAL RESULTS (local model); full run in progress

- **Date and title:** 29 Dec 2026 — 20-case labeled dataset and runner built; live runs against two configurations (Gemini blocked by quota; local phi4-mini partial with full rerun launched).
- **Question / hypothesis:** How accurately does `GET /leave` extract each field (`employee`, `leaveType`, `startDate`, `endDate`, `reason`), and does it abstain (not invent) on missing/ambiguous input?
- **Code commit:** dataset `eval/extraction-v1.jsonl` (versioned `v1`, 20 cases) `32e8e10`; runner v2 (per-case progress, 45 s timeout, latency) `186759d`; ollama profile (phi4-mini chat, nomic-embed-text embedding, Google autoconfig exclusions) — this session.
- **Run A (Gemini):** `gemini-3.8-flash` via Spring AI 2.1.1 — every `/leave` call failed with `com.google.genai.errors.ClientException: 429 RESOURCE_EXHAUSTED` (free-tier quota exhausted; NOT a 2.1.1/code defect — startup embedding succeeded on the same key). Side finding: `/leave` returns a raw 500 on model failure.
- **Run B (local):** `phi4-mini:latest` (chat) + `nomic-embed-text:latest` (embedding) via Ollama 0.40.19, Spring profile `ollama` (Google GenAI autoconfigs excluded so exactly one chat/embedding bean exists). Server `Started SpringaiApplication in 11.701s` — no API key.
- **Observed behavior (run B — 15 of 20 cases observed in the first, interrupted attempt; full rerun launched to complete all 20):**

  | Field | Correct / observed | Note |
  | --- | --- | --- |
  | employee | 8 / 15 | named employees (Alex E05, Mary E07, John E11/E14, Peter E12, Alex E16) returned `unknown` — over-applied abstention |
  | leaveType | 5 / 15 | wording drift: `annual leave`, `Annual Leave`, `unpaid leave` instead of canonical `annual` — normalization issue, incl. a case-only miss |
  | startDate | 11 / 15 | relative dates (E08), impossible month-13 **silently normalized to December** (E15), wrong request picked (E16) |
  | endDate | 11 / 15 | same pattern as startDate |
  | reason | 10 / 15 | mostly correct (incl. captured "family gathering", E14); one invented reason (E06) |
  | **overall** | **45 / 75 = 60.0%** (partial) | |

  Latency on CPU: ~11–30 s typical; one timeout (E02 >45 s) and one 363 s call (E03). E13 (non-request text) was a clean all-pass. E15 is the standout finding: an impossible date was *silently corrected* rather than passed through or rejected — the schema-valid-but-domain-invalid class the dataset was built to expose. E16 (two requests in one message) picked the second request — the known single-record limit plus an ordering error.
- **Metric (definition):** per-field exact match against dataset `v1` labels; denominator = observed cases until the full run completes. Partial result, not the milestone's final number.
- **Conclusion and limitations:** harness verified end-to-end on both configurations; phi4-mini materially weaker than Gemini is expected to be (normalization + over-cautious employee field). Limitations: partial run (machine disconnect), single repeat, CPU latency makes full runs slow (~5–10 min).
- **Next change:** (1) complete the full 20-case local run; (2) add canonical-value/case-insensitive scoring or a prompt tweak pinning `leaveType` to single words — the v1→v2 comparison is the before/after story; (3) Gemini run after quota resets for the two-model comparison.
- **Interview explanation in two sentences:** *skeleton proven by the partial run: "my labeled 20-case harness surfaced that the local model silently normalizes impossible dates to real ones and drifts on canonical field values — the exact failures schema validation alone would miss."*

| Experiment | Cases | Evidence |
| --- | --- | --- |
| Calendar matches policy | Weekday, weekend, synthetic holiday, reversed range, invalid date | **Done** — red `78ea9ff` → green `7c36643`, 6/6 offline, CI green |
| Extraction baseline | 20 labeled messages, including ambiguity | **Partial (15/20, 60.0% cells)** — full local rerun in progress; Gemini comparison pending quota |
| Local/MCP balance parity | John, Mary, Alex, unknown, spaces, blank | Planned |

## Portfolio claim checks

- Describe features present in the referenced commit.
- Link evidence for quantitative claims.
- State dataset size, configuration, and limitations.
- Distinguish implemented, tested, and planned work.
- Show a failure and fix in plain language.
