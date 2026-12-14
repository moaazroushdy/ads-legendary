# Experiment Log — سجل التجارب

> One row per PDCA cycle (`../PDCA.md`). Fill the Plan columns **before**
> spend, the Result columns at Check (PIPELINE Stage 10 Measure), and the
> Decision columns at Act (Stage 11 Iterate). A test without a written
> learning did not happen.
>
> Rules:
> - Never edit a closed row. Corrections are new rows referencing the old ID.
> - Label every number **measured / assumption / target** until measured.
> - Thresholds are derived from margin + local baseline — no imported
>   "benchmarks" without the (c) test-locally label. See `../PDCA.md`.
> - Exactly one variable per experiment, exactly one next hypothesis queued.

**Account / brand:** [___] · **Owner:** [name] · **Approver:** [name] ·
**Currency:** [EGP] · **Attribution window (default):** [e.g. 7-day click] ·
**Control creative (current):** [cell ID / link] ·
**Target CPA (derived, date):** [___ — from margin ___%, see PDCA formula] ·
**Break-even ROAS:** [price ÷ margin per order = ___]

---

## Log

| ID | Dates (start → decision) | PIPELINE stage focus | Hypothesis (one variable + mechanism) | Control | Primary metric + pre-registered threshold | Guardrails | Sample / spend cap | Result (measured, window stated) | Cash check | Verdict | Decision | Next test |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-001 | [___ → ___] | [e.g. 4 Angle & hook] | For [audience], [change] moves [metric] because [mechanism from research] | [cell/creative] | [metric] ≥/≤ [threshold; derived from margin/baseline how] | CPA ≤ [target]; frequency < [local fatigue point or "unmeasured"] | [impressions/conversions] / [cap] | [hook __% · hold __% · CTR __% · CPC __ · CVR __% · CPA __ · ROAS __] | [orders __ · revenue collected __ · refunds __] | confirmed / refuted / inconclusive | scale / kill / hold / re-test | EXP-002: [one hypothesis] |
| EXP-002 | | | | | | | | | | | | |
| EXP-003 | | | | | | | | | | | | |

---

## Per-experiment detail (copy per ID)

### EXP-[___] — [short name]

**Plan (before spend — PDCA Plan, Stages 0–4)**
- Hypothesis: For [audience], [one change] will move [primary metric]
  from [control baseline, measured/assumption] to [target] because
  [mechanism — research quote/teardown gap/objection].
- Variable changed: [angle / hook / audience / landing / offer tier / ___]
  · Everything else held constant: [list]
- Cells: [cell IDs, creative links, formats 9:16/4:5/1:1, audiences]
- Thresholds pre-registered: primary [metric + value + derivation] ·
  kill [rule, e.g. spend ≥ __× target CPA, 0 conversions (c)] ·
  scale [CPA ≤ target on cash-verified conversions → +20–30% steps (c)] ·
  guardrails [CPA / frequency / refund rate limits]
- Minimum sample: [impressions/conversions per cell] · Spend cap: [___]
  · Decision date: [___] · Owner: [name] · Approver sign-off: [date]
- QC 7/7 passed per creative: [count __/__] · Tracking test event seen:
  [event, time, where] · UTM campaign = [EXP ID/cell]

**Do (Stages 5–9)**
- Launch date/time: [___] · Live cells = planned cells: [__/__ verified]
- Hard stops / mid-flight changes: [none / time + reason + action]

**Check (Stage 10 Measure)**
- Funnel per cell (window: [___], source per metric per
  `../skills/quality-monitoring`):

  | Cell | Spend | Impr. | Hook % | Hold % | CTR (link) % | CPC | Landing CVR % | CPA (platform) | CPA (cash) | ROAS (cash) | Freq. |
  |---|---|---|---|---|---|---|---|---|---|---|---|
  | Control | | | | | | | | | | | |
  | [cell] | | | | | | | | | | | |

- First broken funnel step (losers): [creative/landing/offer/audience + proof]
- Platform vs cash discrepancy: [none / explained / flagged — window, dedup, COD lag]
- Sample met: [yes/no per cell] · Classification: [scale/hold/kill per cell]

**Act (Stage 11 Iterate)**
- Verdict: [confirmed / refuted / inconclusive — why]
- Decision + budget change: [scale +__% / kill / hold / re-test with change]
- Learning (one sentence a stranger could reuse): [___]
- Standard updated: [skill/template/threshold — cite this EXP ID / none]
- Salvaged assets: [hook → FAQ/objection ad, proof → landing, prompt archived ✓]
- Next hypothesis (exactly one): EXP-[___] — [statement] · Owner: [name]
  · Decision date: [___]

---

## Baseline tracker (update at each Act — replaces imported benchmarks)

| Metric | Cycle 1 (provisional) | Current control (measured, date) | Source / window | Notes |
|---|---|---|---|---|
| Hook rate | | | | |
| Hold rate | | | | |
| CTR (link) | | | | |
| CPC (link) | | | | |
| Landing CVR | | | | |
| CPA (cash) vs target | | | | |
| ROAS (cash) vs break-even | | | | |
| Frequency fatigue point | unmeasured | | | frequency where CTR decays / CPA rises |

## Monthly review notes

- [YYYY-MM] Baselines refreshed: [___] · Thresholds re-derived from actual
  margin/refunds: [___] · Alerts tuned/retired: [___] · Heuristics (c)
  replaced by measured values: [___]
