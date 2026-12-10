---
description: "Close the GEO loop: judge whether each published gap fix actually changed citations after 7 and 14 days, with a rule fixed in advance, and turn only proven patterns into rules. At most three proposals per run; a human approves before anything is changed."
---

# /geo-optimize — did the fix work?

`/ai-visibility` measures citations, `/geo` and `/longtail` write the page that closes a gap.
This skill answers the question that is usually skipped: **did that page change anything?**
Without it, every published page counts as a success and the loop learns nothing.

`$ARGUMENTS`: `measure` (re-measure what is due, change nothing), `judge` (verdicts and
proposals, change nothing), empty = both.

## What you need

- The citation runs from `/ai-visibility` (`geo/runs/<timestamp>/summary.json`), repeated on a
  schedule so there are observations before and after every change.
- An **intervention log** you keep yourself, one line per change, append-only, for example
  `geo/interventions.jsonl`:

```json
{"date": "2026-01-15", "prompt": "<the buyer question>", "page": "/<section>/<slug>", "kind": "new page | rewrite | schema | internal links", "ref": "<PR or commit>"}
```

A change that did not alter the page (a PR that only touched metadata elsewhere, or a page
reported as unchanged) is **not an experiment** and is left out.

## The rule — write it down before the first verdict

Fix these values in your config before you judge anything, and do not move them afterwards:

- `MIN_OBS` — observations per prompt before **and** after the change. Below it: **unclear**.
- `EFFECT_PP` — the citation-rate change in percentage points that counts as an effect.
  `+EFFECT_PP` or more = **works**, `-EFFECT_PP` or worse = **does not work**, in between =
  **no effect**.
- The 14-day measurement overrides the 7-day one. Engines re-crawl and re-rank slowly; a
  7-day result is a first read, not a verdict.
- A prompt or page that was changed less than 14 days ago gets **no new change**. Two changes
  inside one window cannot be told apart.
- `MIN_EXPERIMENTS` — judged experiments that must point the same way before a pattern (a gap
  type, a page type, a kind of change) becomes a **rule**.

Choose the values from your own volume: with few engines and prompts, a small threshold
measures noise.

## 1. Measure

For every logged change that is 7 or 14 days old and not yet measured: re-run `/ai-visibility`
on exactly that prompt (or read the latest scheduled run that covers it), and record the
citation rate before and after with the number of observations on each side. A lane that
returned nothing is **not measured** — never a 0.

## 2. Judge

One verdict per change: `works` · `does not work` · `no effect` · `unclear`, with before, after,
observations and the window. Never report "works" on fewer than `MIN_OBS` observations.

## 3. Propose — at most three

Most important first, each with its evidence and the exact action on yes:

- a follow-up change on a prompt that showed **no effect** after 14 days
- a rewrite or rollback on a change that **did not work**
- a new rule, once a pattern has `MIN_EXPERIMENTS` judged experiments behind it

Each proposal is short: the statement with its number, approve / reject, a link to the full
report. Details belong in the report file, not in the message.

## 4. Act only on approval

On approve: run exactly the proposed action (a gap run on one prompt, a rewrite, a rule PR) and
log it as a new intervention. On reject: store the reason next to the proposal — a rejected
proposal still tells you which assumption was wrong. With no answer, nothing happens.

## Output

`geo/optimize/<date>.md`: the table of changes with verdicts, the proposals, and the rules
currently in force with the experiments behind each one.
