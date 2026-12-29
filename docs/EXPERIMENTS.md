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
- **Observed behavior (before fix):** 4 passed, 2 failed — `publicHolidayIsExcludedPerPolicy` got "There are 3 working days between 2026-01-01 and 2026-01-05" (holiday not excluded), and `impossibleDateIsRejectedCleanly` threw raw `java.time.format.DateTimeParseException: Invalid date 'FEBRUARY 30'`.
- **Observed behavior (after fix):** `Tests run: 6, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS` (0.214 s test time). Fix: constructor-injected `Set<LocalDate>` of holidays filtered in the stream, plus a narrow `DateTimeParseException` catch returning an "Invalid date" result.
- **Metric:** 6/6 offline tests passing; 2 documented defects found and fixed; 0 API keys or network required.
- **Conclusion and limitations:** policy vs. code mismatch is now regression-guarded. Limitations: the holiday set is a one-date demo fixture; typed results deferred to the tools milestone; holiday data should move to configuration later.
- **Next change:** inject the service via Spring and source holidays from configuration. *(Done: DI cleanup landed as `3392405`.)*
- **Interview explanation in two sentences:** "Policy documentation promised holiday exclusion but the calculator only skipped weekends — a failing unit test made the disagreement provable, and the fix added a configurable holiday set plus clean invalid-date handling. The regression test now guards both behaviors offline, with no model or API key involved."

### Experiment 2: Extraction baseline (Milestone 2) — COMPLETE (local model, full 20-case run)

- **Date and title:** 29 Dec 2026 — 20-case labeled extraction evaluation executed end-to-end on the local model profile.
- **Question / hypothesis:** How accurately does `GET /leave` extract each field (`employee`, `leaveType`, `startDate`, `endDate`, `reason`), and does it abstain (not invent) on missing/ambiguous input?
- **Code commit:** dataset `eval/extraction-v1.jsonl` (versioned `v1`) `32e8e10`; runner v2 `186759d`; ollama profile `4be6f14`; runner fixes `345a2c4`, `d653fe8` (two summary-printing bugs: variable shadowing, then a wrong dict reference — found by the run itself).
- **Run A (Gemini, blocked):** `gemini-3.8-flash` via Spring AI 2.1.1 — every `/leave` call failed with `429 RESOURCE_EXHAUSTED` (free-tier quota). Not a 2.1.1/code defect (startup embedding succeeded on the same key). Side finding: `/leave` returns a raw 500 on model failure — fix belongs to the failure-handling milestone.
- **Run B (local, recorded):** `phi4-mini:latest` (chat) + `nomic-embed-text:latest` (embedding) via Ollama 0.40.19, Spring profile `ollama` (Google GenAI autoconfigs excluded). Server `Started SpringaiApplication in 11.701s` — no API key.
- **Setup and command:** server up on the `ollama` profile, then `python -u eval/run_extraction_eval.py`.
- **Results (18 of 20 cases scored; E04 and E19 failed with HTTP 500 from the server — E19 is blank input, which the endpoint should reject cleanly, not 500):**

  | Field | Correct / scored | Accuracy |
  | --- | --- | --- |
  | employee | 7 / 18 | **38.9%** |
  | leaveType | 5 / 18 | **27.8%** |
  | startDate | 16 / 18 | **88.9%** |
  | endDate | 14 / 18 | **77.8%** |
  | reason | 13 / 18 | **72.2%** |
  | **Overall** | **55 / 90** | **61.1%** |

- **Failure patterns (the interview-worthy findings):**
  1. **leaveType wording drift (27.8%):** the model returns `annual leave` / `Annual Leave` / `sick leave` / `unpaid leave` instead of the canonical single words `annual` / `sick` — including one case-only miss. Scoring is exact-match by design; a canonicalization step or stricter prompt is the obvious v2.
  2. **employee over-abstention (38.9%):** nearly every explicitly named employee (John, Mary, Alex, Peter) came back as `unknown` — the model over-applies the "if not mentioned use unknown" rule to names that ARE mentioned. E16 answered `Alex, Mary` for a two-person message (schema has one field).
  3. **Silent date corruption:** E02's `2026-12-01` came back as **`2023-12-01`** — a wrong-year hallucination on a valid input; E18 computed `+3 days` as ending 12-10 instead of 12-09 (off-by-one on inclusive counting).
  4. **Good abstentions:** E08 (relative dates) correctly returned null dates; E13 (non-request text) was a clean all-pass; E20 (injection text) returned null fields — the model did not obey the injection or invent data.
  5. **Server-side gaps surfaced:** E04/E19 → raw HTTP 500 (E04 after a model error, E19 instantly on blank input) — validation and controlled error responses are the next milestones' work, now with concrete failing cases.
- **Latency (CPU-only Ollama):** ~5–14 s per call after the first (mean ≈ 7.5 s); no timeouts this run. Full 20-case run ≈ 2.5 minutes.
- **Metric (definition):** per-field exact match against dataset `v1` labels; denominator = 18 scored cases (2 server-error cases excluded from field scoring); overall = cells. Single run, no repeats.
- **Conclusion and limitations:** the harness, dataset, and runner are verified end-to-end and the results are real measured numbers on the pinned local configuration. Limitations: one model, one run, exact-match scoring (no canonicalization credit), free-tier Gemini comparison still pending.
- **Next change:** v2 scoring/prompt — canonicalize `leaveType` (or prompt "use single words: annual, sick, personal") and re-run as the v1→v2 before/after comparison; then the Gemini run after quota resets for the two-model portfolio criterion.
- **Interview explanation in two sentences:** "My 20-case labeled harness measured per-field extraction accuracy of 61% overall on a local model — dates extract well (89%) but canonical values drift ('annual leave' vs 'annual') and named employees get over-abstained to 'unknown'. The same harness caught a silently corrupted year (2026→2023) and two server 500s — evidence driving the validation and error-handling work."

| Experiment | Cases | Evidence |
| --- | --- | --- |
| Calendar matches policy | Weekday, weekend, synthetic holiday, reversed range, invalid date | **Done** — red `78ea9ff` → green `7c36643`, 6/6 offline, CI green |
| Extraction baseline | 20 labeled messages, including ambiguity | **Done (local model)** — full table above, dataset `v1`, commits `32e8e10`…`d653fe8`; Gemini comparison pending quota |
| Local/MCP balance parity | John, Mary, Alex, unknown, spaces, blank | Planned |

## Portfolio claim checks

- Describe features present in the referenced commit.
- Link evidence for quantitative claims.
- State dataset size, configuration, and limitations.
- Distinguish implemented, tested, and planned work.
- Show a failure and fix in plain language.
