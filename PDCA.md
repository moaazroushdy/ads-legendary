# PDCA — دورة التحسين المستمر للإعلانات (Plan-Do-Check-Act)

> The operating loop that wraps `PIPELINE.md`. The pipeline builds one
> campaign end-to-end (Stages 0–11); PDCA is how each cycle makes the next
> one cheaper, faster, and more certain. One PDCA cycle = one testable
> hypothesis carried from a written prediction to a written decision.
>
> **Golden rule (inherited from PIPELINE):** no creative before offer +
> positioning; no spend before QC 7/7 + pre-written kill/scale thresholds;
> no claim without proof on file. PDCA adds: **no decision without a
> pre-registered threshold, and no cycle without a logged learning.**

## How PDCA maps to PIPELINE stages

| PDCA phase | PIPELINE stages | Question it answers |
|---|---|---|
| **Plan** | 0 Brief → 1 Research → 2 Competitor analysis → 3 Psychology & offer → 4 Angle & hook (+ thresholds drafted) | What do we believe, what will we test, and what result would prove us wrong? |
| **Do** | 5 Prompt → 6 Production → 7 QC → 8 SEO & landing → 9 Publish | Can we ship the test exactly as planned, with tracking verified? |
| **Check** | 10 Measure | What actually happened vs the prediction — and where in the funnel did it break? |
| **Act** | 11 Iterate (+ feed back into Stage 0/2/4 of the next cycle) | Scale, kill, or re-test — and what becomes the new standard? |

```
        ┌────────────────────────────────────────────────────────┐
        ▼                                                        │
   PLAN (0–4) ──► DO (5–9) ──► CHECK (10) ──► ACT (11) ──► learning log
   hypothesis     ship test     funnel read    scale/kill/      │
   + thresholds   QC 7/7        vs prediction  standardise ─────┘
```

- A cycle is **not** a calendar week by definition; it is one hypothesis
  reaching its pre-set sample. The weekly cadence below is the review
  rhythm that keeps cycles moving — see "Review cadence".
- Small cycles beat big cycles: one variable per cycle, so the Check phase
  can attribute the result. A cycle that changes angle + audience + landing
  at once produces a number, not a learning.

---

## Phase 1 — PLAN (Stages 0–4)

**Purpose:** turn a business goal into one falsifiable hypothesis with
thresholds written *before* any creative or spend exists.

### Inputs
- Stage 0 brief: one commercial goal as a number with a date, budget
  ceiling, margin/AOV if known, capacity, compliance constraints, approver.
- Stage 1 research: phrase bank (verbatim, dialect preserved), trigger
  moments, ICP card.
- Stage 2 competitor teardown: saturated angles to avoid, gap angles.
- Stage 3 offer: positioning sentence, tiered offer, objection map,
  guarantee we can honour.
- Previous cycles: experiment log (`templates/experiment-log.md`),
  prompt + result archive, current control creative and its measured funnel.
- Unit economics: price, gross margin, refund/return rate, fulfilment
  capacity — the numbers thresholds are derived from (see "Thresholds").

### Work
1. Name the **one variable** this cycle tests (angle, hook, audience,
   landing, offer tier…) and the control it runs against.
2. Write the hypothesis in falsifiable form:
   *"For [audience], [change] will move [primary metric] from [control
   baseline, measured] to [target] because [mechanism from research]."*
3. Pre-register: primary metric, guardrail metrics, minimum sample,
   spend cap per cell, kill threshold, scale threshold, decision date.
4. Derive money thresholds from margin (below), not from platform
   benchmarks. Label every number **measured / assumption / target**.
5. Shortlist angles/hooks (Stage 4 output: 6 angles × 3 hooks = 18 hooks)
   and pick the cells that enter production.

### Outputs
- One-page cycle plan: hypothesis, variable, control, cells, budget split
  (test vs scale, ring-fenced), thresholds table, decision date, owner.
- Updated brief/offer artifacts if the cycle changes them (versioned, not
  overwritten silently).

### Exit gate (all must pass)
- [ ] Hypothesis names one variable, one primary metric, one mechanism.
- [ ] Kill/scale thresholds and minimum sample written before production.
- [ ] Target CPA / break-even ROAS derived from stated margin assumptions
      (labelled assumption until margin is measured).
- [ ] Control identified (current winner, or "no control yet — this cycle
      establishes the baseline" stated explicitly).
- [ ] Approver signed the spend cap. If any item fails, the cycle does not
      enter Do — fix the plan, don't "test and see".

---

## Phase 2 — DO (Stages 5–9)

**Purpose:** ship the test exactly as planned — nothing extra, nothing
missing — with measurement verified before the first pound is spent.

### Inputs
- Signed cycle plan (hypothesis, cells, thresholds, budget).
- Stage 4 shortlisted angle/hook pairs; brand + proof assets (real,
  consented); landing destination.

### Work
1. Stage 5 Prompt: production-ready prompts, negatives, caption safe
   space, verbatim on-screen text.
2. Stage 6 Production: creative set per cell (9:16 / 4:5 / 1:1 as
   planned), captioned, muted-first, frame 0 = hook moment.
3. Stage 7 QC: `ad-qc-gates` 7/7 per creative; compliance/claims check.
4. Stage 8 SEO & landing: message match ad → landing → offer; tracking
   (pixel/events/UTM) verified with a real test conversion, seen end-to-end.
5. Stage 9 Publish: launch the test matrix as planned — one variable
   differs per cell, naming convention applied, daily budget per cell,
   thresholds attached to the campaign record.

### Outputs
- Live test cells + launch checklist signed.
- Creative archive: every prompt filed with its cell ID (result column
  filled in Check).
- Tracking verification record (test event ID/time, where it was seen).

### Exit gate (all must pass)
- [ ] Every live creative passed QC 7/7; failures went back to Stage 5/6,
      never launched "to see".
- [ ] Tracking test conversion recorded on the live ads, not just preview.
- [ ] Live cells match the plan cell-for-cell (count verified — see
      `skills/quality-monitoring` audit checklist).
- [ ] No mid-flight edits to variable, audience, or landing once running,
      except hard stops (compliance, broken link, wrong price) — and any
      hard stop is logged with time + reason.
- [ ] Test runs to its pre-set sample. No peeking-and-killing before the
      minimum sample unless a hard stop fires.

---

## Phase 3 — CHECK (Stage 10)

**Purpose:** compare reality to the prediction, locate the first broken
funnel step, and classify every cell — with cash, not platform screenshots,
as the judge.

### Inputs
- Live platform data per cell (Meta / Google / TikTok — definitions in
  `skills/quality-monitoring`).
- Cash truth: orders, revenue collected, refunds, WhatsApp/CRM outcomes,
  spend ledger.
- The pre-registered thresholds and minimum sample from Plan.

### Work
1. Read the funnel **in order** per cell: hook rate → hold rate → CTR →
   CPC → landing CVR → CPA → ROAS/payback. Fix only the first broken step;
   downstream numbers are uninterpretable until upstream is fixed.
2. Triangulate: platform-reported conversions vs GA4/CRM/cash collected.
   Explain or flag discrepancies — never average them away. State the
   attribution window in every read.
3. Classify each cell **scale / hold / kill** against the pre-written
   thresholds (rules below), only after the minimum sample is met.
4. Write the verdict on the hypothesis: confirmed / refuted / inconclusive
   (sample or tracking insufficient) — "inconclusive" is a valid result;
   inventing a conclusion is not.

### Outputs
- Daily funnel read during the test (30 min, Stage 10 time box); one
  deeper read at test end.
- Cell classification table with the numbers that decided each cell.
- Experiment log row completed up to "result" (decision lands in Act).

### Exit gate (per review)
- [ ] Every cell classified scale / hold / kill, or explicitly "sample not
      yet met — no decision".
- [ ] Bottleneck named per losing cell (creative? landing? offer?
      audience?) with the funnel step that proves it.
- [ ] Platform vs cash discrepancy explained or flagged, window stated.
- [ ] No threshold was moved after seeing results. (Moving a threshold is
      allowed only as a *new* Plan decision for the next cycle, logged as such.)

---

## Phase 4 — ACT (Stage 11)

**Purpose:** convert the Check verdict into a standard, a scaled winner, a
killed loser, and exactly one next hypothesis. This is where compounding
happens — protect the slot.

### Inputs
- Check outputs: classifications, bottleneck diagnosis, hypothesis verdict.
- Objection log from real replies/calls during the test.
- Capacity check: can fulfilment absorb scaled volume at current quality?

### Work
1. **Scale** winners in controlled steps (rule below); winner becomes the
   new control for the next cycle.
2. **Kill** losers at threshold; salvage what is reusable (hook line →
   FAQ/objection ad, proof asset → landing).
3. **Standardise** what was learned: update the prompt archive, hook bank,
   objection map, and — if the learning is structural — the relevant
   `skills/*/SKILL.md` or this file, with the experiment ID as evidence.
4. Queue **exactly one** next hypothesis (the highest-leverage bottleneck
   from Check), and refresh creative before fatigue: new hooks/angles in
   production while winners still work.
5. Close the experiment log row: decision, date, next test link.

### Outputs
- Scaled/killed/held cells with budget changes recorded.
- Learning log entry: hypothesis, result, decision, next test.
- Updated control + baseline numbers for the next Plan phase.

### Exit gate
- [ ] Learning written in the experiment log (a test without a written
      learning did not happen — PIPELINE learning gate).
- [ ] Exactly one next hypothesis queued with an owner and decision date.
- [ ] Scaled budget still inside payback limits measured in Check, and
      fulfilment capacity confirmed.
- [ ] Any standard changed (skill, template, threshold method) cites the
      experiment ID that justified it.

---

## Measurable thresholds — derived locally, never imported

> **Benchmark honesty rule:** there are no universal "good" numbers for
> hook rate, CTR, CPC, or ROAS — they vary by market, placement, price,
> and awareness level. Every benchmark below is a **test-locally heuristic
> (evidence label c)**: a starting rule for *your* account, to be replaced
> by your own measured baseline within the first cycles. Anyone quoting a
> universal threshold without your margin and your control is guessing.
> Labels: (a) measured/platform · (b) practitioner consensus ·
> (c) heuristic — test it locally.

### Metric definitions (formulas in `skills/quality-monitoring`)

| Metric | Formula | What it diagnoses |
|---|---|---|
| Hook rate (thumbstop) | 3-second views ÷ impressions (video) | Frame 0 / first line stops the scroll? |
| Hold rate | viewers reaching 50% (or ThruPlay) ÷ 3-second viewers | Story/mechanism keeps them after the hook? |
| CTR (link) | link clicks ÷ impressions | Promise is clickable, not just watchable? |
| CPC (link) | spend ÷ link clicks | Cost of one interested visit |
| Landing CVR | conversions ÷ landing sessions (or link clicks, stated) | Message match + offer + friction |
| CPA / CAC | spend ÷ conversions (cash-verified where possible) | Cost of one customer vs margin |
| ROAS | attributed revenue ÷ spend (window stated) | Revenue efficiency — not profit |
| Frequency | impressions ÷ reach, per period | Fatigue exposure per person |

### Deriving money thresholds from unit economics (do this in Plan)

```
Gross margin per order   = price − COGS − fulfilment − payment fees
                           − expected refund/return cost
Break-even CPA           = gross margin per order
                           (spend more than this per order = losing money)
Target CPA               = break-even CPA × (1 − required profit share)
                           e.g. keeping 30% of margin as profit → × 0.70
Break-even ROAS          = price ÷ gross margin per order
                           (= 1 ÷ gross-margin %)
Target ROAS              = price ÷ target CPA
Max CPC (sanity ceiling) = target CPA × landing CVR (measured or assumed)
```

- These are arithmetic, not benchmarks: if margin is an assumption, every
  threshold derived from it is labelled assumption until margin is measured.
- Egypt/EGP reality: judge CPA against cash actually collected (COD
  refusal/return rates belong in the margin line), not platform ROAS.

### Setting funnel thresholds from your own baseline

1. **Cycle 1 (no baseline):** thresholds are *relative within the test* —
   the best cell becomes the provisional control; kill only on money rules
   (below) and hard stops. Record every metric: this cycle's job is to
   manufacture the baseline.
2. **From cycle 2:** threshold = control's measured value. A challenger
   must beat the control on the primary metric without breaking guardrails
   (CPA ≤ target CPA, frequency below your fatigue point) to earn scale.
3. **Fatigue point (frequency):** find it empirically — the frequency at
   which your CTR decays / CPA rises across consecutive days on the same
   creative. Until measured, treat rising frequency + falling CTR + rising
   CPM together as the refresh signal (b), not any single magic number.

### Kill / scale / hold rules (pre-register per cycle; defaults are (c))

| Rule | Default heuristic — test locally | Notes |
|---|---|---|
| **Hard stop** | Immediate pause: compliance breach, broken link/tracking, wrong price/claim, spend pacing error | Overrides minimum sample; log time + reason |
| **Kill — no signal** | Spend ≥ 2–3× target CPA with zero conversions → pause + diagnose first broken funnel step | (c) from `paid-media-ops`; tighten/loosen as your baseline firms up |
| **Kill — funnel break** | Minimum sample met AND primary metric clearly below control (gap larger than your pre-set margin) with no guardrail saving it | "Clearly" must be defined in Plan, before results |
| **Hold** | Sample not met, or result inside the pre-set margin vs control, or tracking discrepancy unresolved | Hold = keep collecting, change nothing |
| **Scale** | CPA ≤ target CPA on cash-verified conversions over the full sample, guardrails intact, capacity confirmed → raise budget in +20–30% steps (or duplicate), re-check CPA after each step | (c) step size; never 5× overnight and blame the algorithm |
| **Refresh** | Frequency climbing + CTR decaying + CPM rising on a winner → queue new hooks/angles; do not just raise budget | Fatigue is a creative problem first (b) |

- Minimum sample: set it in Plan from budget reality — enough spend per
  cell to plausibly reach the kill rule (e.g. cell budget ≥ kill-rule spend)
  and enough impressions for hook/hold/CTR to stabilise beyond noise.
  State the number; "we'll know it when we see it" is not a sample plan.
- One decision per cell per review. Reversing a kill/scale within the same
  cycle requires new evidence, logged — not a better mood.

---

## Review cadence

| Rhythm | When | Duration | Agenda (fixed) | Output |
|---|---|---|---|---|
| **Daily check** (test live) | Every day a test is spending | ≤30 min (Stage 10 box) | Spend pacing vs cap · hard stops · tracking alive · funnel read in order · cells at/near kill threshold · frequency/fatigue signals | Scale/hold/kill per cell, or "sample not met" |
| **Weekly PDCA review** | Same day/time weekly while campaigns live | 0.5 d max (Stage 11 box) | Cycle verdicts due · experiment log audit · winner→control promotion · objection log → next angles · one next hypothesis · creative refresh queue · deliverable-count audit (`quality-monitoring`) | Decisions logged, next cycle Plan started |
| **Cycle-end review** | When a test hits its sample/decision date | 1–2 h | Hypothesis confirmed/refuted/inconclusive · bottleneck proof · cash triangulation · standardise what | Closed log row + Act actions |
| **Monthly standardisation** | Monthly | 1–2 h | Baselines refreshed from measured data · thresholds re-derived from actual margin · skill/template updates from log evidence · archive hygiene | Updated baselines; stale heuristics retired |

Rules of cadence:
- Daily checks **observe and guard**; they do not redesign. Redesign is
  Plan work, done weekly with the log open.
- No review without the experiment log and the cash numbers on screen.
- If a review is skipped, the next review starts by recording that fact and
  any decisions taken without it — silent gaps corrupt the baseline.

---

## Experiment log (template table)

Full fill-in version: `templates/experiment-log.md`. One row per cycle;
never edit a closed row — corrections are new rows referencing the old ID.

| ID | Dates | Stage focus | Hypothesis (one variable) | Control | Primary metric + threshold | Sample / spend cap | Result (measured) | Verdict | Decision | Next test |
|---|---|---|---|---|---|---|---|---|---|---|
| EXP-001 | [start–decision] | [e.g. 4 Angle & hook] | For [audience], [change] moves [metric] because [mechanism] | [control cell/creative] | [metric] ≥/≤ [threshold, derived how] | [impressions/conversions] / [EGP cap] | [numbers + window + cash check] | confirmed / refuted / inconclusive | scale / kill / hold / re-test | EXP-002: [one hypothesis] |

---

## Non-negotiables (PDCA layer)

1. **Pre-registration:** thresholds, sample, and decision date exist before
   spend. A threshold invented after results is a rationalisation.
2. **One variable per cycle** — otherwise Check cannot attribute, and Act
   cannot standardise.
3. **Cash decides:** platform metrics guide, cash-collected CPA/payback
   decides scale. Attribution window stated every time.
4. **Local baselines only:** imported benchmarks are labelled (c) heuristics
   until replaced by measured control values.
5. **Written learning or it didn't happen:** every cycle closes in
   `templates/experiment-log.md`, including inconclusive ones.
6. **Standards change by evidence:** skills/templates/threshold methods are
   updated citing experiment IDs — not opinions, not one lucky day.

## Related files

- `PIPELINE.md` — Stages 0–11 this loop wraps.
- `skills/quality-monitoring/SKILL.md` — dashboard spec, metric formulas,
  alert rules, deliverable-count audit, review meeting agenda.
- `templates/experiment-log.md` — fill-in experiment log.
- `skills/paid-media-ops`, `skills/campaign-analysis`,
  `skills/cro-ab-testing`, `skills/ad-qc-gates` — stage skills PDCA routes to.
