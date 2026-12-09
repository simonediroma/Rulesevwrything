# Spike M4 — Automatic test method

**Kind:** INVESTIGATION
**Status:** OPEN
**Macro blocked:** M4 — Test method: prompts, judge, measured score, real cost (+ CLI `test` subcommand)
**Created by:** /cdp:spec-to-code on 2026-12-09

---

## Open question

How do we measure, automatically and cheaply, how well a punch card makes a non-native LLM "able to do" what the Claude skill does? Which test prompts, which judge, which criteria map to a 0-100 score, and what does it really cost per component × target? (spec §3 point 4, §10 "Strato di test automatico" — principal risk in `risk-register.md`)

## Why it blocks M4

`runTest` cannot be specified: inputs, evaluation and cost model are unknown. M8 (execution) and M10 (gallery) consume it.

## Fixed contract (from the spec — the investigation must respect it)

```js
// core/testing/run-test.js
runTest({ component, target, punchCard, apiKey, fetch }) → Promise<{
  score: number,              // 0..100 measured
  confidence: 'high'|'medium'|'low', // ≥85 / 60-84 / <60
  fidelityClass: 'a'|'b'|'c',
  costUsd: number,
  model: string,
  report: object              // stored as-is in R2 by M8
}>
```
Plugin score stays `pluginScore` from M2 (70% mean + 30% weakest).

## Hypotheses to verify

- Generate 3 test tasks per component from the SKILL.md description (one cheap model call), run them on the target with the punch card loaded, and on Claude with the original skill as reference
- An LLM judge scores target output vs reference on a rubric (follows the procedure, respects constraints, output format) → 0-100
- Cost per component × target stays under 0.05 USD with small models; the judge is the dominant cost
- Repeating a test gives scores within ±5 points (stability) — measure on 3-5 known skills (e.g. repo cdp)

## Expected output (fill in after investigation)

**Status:** OPEN → change to RESOLVED when complete

**Decision made:**
[TO BE FILLED BY INVESTIGATOR]

**Discarded alternative:**
[TO BE FILLED BY INVESTIGATOR]

**Technical constraints discovered:**
[TO BE FILLED BY INVESTIGATOR]

**Files and patterns found:**

| File / module | What it contains useful for M4 |
|---------------|----------------------------------|
| [TO BE FILLED] | |

**New acceptance criteria (if emerged):**
[TO BE FILLED BY INVESTIGATOR — or "none"]

**Impact on other macros:**
[TO BE FILLED — likely: M2 `estimateCost` constants, M8 job granularity, M3 CLI `test` subcommand]
