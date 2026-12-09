# Spike M2b — Targets Muse, Dots, Duet

**Kind:** INVESTIGATION
**Status:** OPEN
**Macro blocked:** M2b — Targets Muse (Meta), Dots (OpenAI), Duet (Anthropic)
**Created by:** /cdp:spec-to-code on 2026-12-09

---

## Open question

How do Muse (Meta), Dots (OpenAI) and Duet (Anthropic) accept custom instructions, knowledge or skills? Do any of them read SKILL.md natively? Are Windsurf and Cline native today? (spec §3 point 3, §10)

## Why it blocks M2b

The macro must add `targets/muse.json`, `targets/dots.json` (and `duet.json` only if not native) with format, limits, capabilities, pricing, install steps, plus their converters in `core/convert.js` and `cli/`. None of these can be written without the official docs.

## Hypotheses to verify

- Duet reads SKILL.md natively → goes in `targets/native.json`, no converter
- Muse and Dots accept a system-prompt-like instruction field with a character limit, and file/knowledge upload
- Muse/Dots have an API usable for automated tests (needed by M4/M8); if not, they get only static estimates and the gallery cannot list them
- Windsurf and Cline read SKILL.md natively today

## Expected output (fill in after investigation)

**Status:** OPEN → change to RESOLVED when complete

**Decision made:**
[TO BE FILLED BY INVESTIGATOR]

**Discarded alternative:**
[TO BE FILLED BY INVESTIGATOR]

**Technical constraints discovered:**
[TO BE FILLED BY INVESTIGATOR]

**Files and patterns found:**

| File / module | What it contains useful for M2b |
|---------------|----------------------------------|
| [TO BE FILLED] | |

**New acceptance criteria (if emerged):**
[TO BE FILLED BY INVESTIGATOR — or "none"]

**Impact on other macros:**
[TO BE FILLED BY INVESTIGATOR — or "none". Likely: M6 KeyProvider enum, M13 install steps]
