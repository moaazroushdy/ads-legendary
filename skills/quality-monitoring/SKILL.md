# Quality Monitoring — مراقبة الجودة والقياس

> The measurement layer for `../../PIPELINE.md` (mainly Stage 10 Measure,
> feeding Stage 11 Iterate) and the Check/Act phases of `../../PDCA.md`.
> Dashboard spec, metric definitions, alert rules, deliverable-count audit,
> and the review meeting agenda — so "how is it doing?" always has one
> answer, from one screen, with cash as the judge.

## When to use

- Setting up or auditing the ads dashboard before a test launches
  (PIPELINE Stage 9 exit gate: tracking verified on live ads).
- Daily check / weekly PDCA review: reading the funnel, classifying cells
  scale / hold / kill against pre-registered thresholds.
- Verifying that a cycle actually produced every artifact the pipeline
  requires (deliverable-count audit below).
- NOT a substitute for `paid-media-ops` (budget/structure decisions) or
  `campaign-analysis` (teardowns) — this skill owns *measurement integrity*:
  definitions, sources, alerts, and audit.

## Principles

1. **One definition per metric, written down.** If Meta, Google, and TikTok
   each define a "view" or "conversion" differently, the dashboard shows
   the definition next to the number — never blends them silently.
2. **Cash decides.** Platform metrics guide optimisation; orders, revenue
   collected, and refunds decide scale/kill. Every dashboard has a cash row.
3. **Thresholds are local.** Alerts fire against the cycle's pre-registered
   thresholds and the account's measured baseline (see `../../PDCA.md`),
   not imported "benchmarks". Heuristics are labelled (c) test-locally.
   Evidence labels: (a) measured/platform · (b) practitioner consensus ·
   (c) heuristic — test it.
4. **No silent gaps.** Missing data, broken tracking, or a skipped review
   is displayed as a gap, not interpolated over.

---

## Dashboard spec

### Layout (one screen, top = money, bottom = diagnosis)

| Row | Panel | Contents |
|---|---|---|
| 1 | **Money truth** | Spend (ledger) · orders · revenue collected · refunds/returns · cash CPA · cash ROAS · payback vs target |
| 2 | **Funnel per cell** | Impressions → hook rate → hold rate → CTR → CPC → landing CVR → CPA → ROAS, one row per test cell + control |
| 3 | **Health** | Frequency + CTR trend (fatigue) · CPM trend · tracking status (last test event) · budget pacing vs cap |
| 4 | **Decisions** | Each cell: scale / hold / kill / sample-not-met, threshold it was judged against, decision date |
| 5 | **Log** | Open experiments (ID, hypothesis, sample progress), last closed verdict, next hypothesis queued |

### Filters / dimensions (every panel)

Date range (with comparison to previous period and to control) · platform ·
campaign / ad set / ad (cell ID from the experiment log) · placement ·
audience · landing page · attribution window (stated, switchable, never
hidden).

### Refresh & ownership

- Platform data: daily minimum during a live test (intraday only for hard
  stops — pacing errors, broken links). Cash data: reconciled at every
  daily check, final at cycle end.
- One named owner for dashboard correctness; a wrong number found in review
  is a defect logged like any other, with the fix recorded.

---

## Metrics — definitions and formulas

State numerator, denominator, and window wherever a metric appears.
"CTR" without *link vs all* and "CPA" without *platform vs cash* are
defects, not shorthand.

| Metric | Formula | Definition notes |
|---|---|---|
| Impressions | count of ad renders | Platform-defined; not people |
| Reach | unique accounts reached | Per platform; cross-platform reach double-counts |
| Frequency | impressions ÷ reach (same period) | Fatigue exposure; always with its period |
| Hook rate (thumbstop) | 3-second video views ÷ impressions | Video only; state if platform counts 2s/3s |
| Hold rate | viewers at 50% (or ThruPlay/completed, stated) ÷ 3-second viewers | Pick one depth per account and keep it |
| CTR (link) | link clicks ÷ impressions | Use link CTR for funnel math; "all CTR" inflates |
| CPC (link) | spend ÷ link clicks | Cost per interested visit |
| CPM | spend ÷ impressions × 1,000 | Auction/creative pressure signal |
| Landing CVR | conversions ÷ landing sessions | State sessions vs link clicks; keep consistent |
| CPA (platform) | spend ÷ platform-attributed conversions | Window + event stated; optimisation signal |
| CPA / CAC (cash) | spend ÷ cash-verified new orders/customers | The scale/kill judge; includes COD refusals as non-orders |
| ROAS (platform) | platform-attributed revenue ÷ spend | Window stated; revenue ≠ profit |
| ROAS (cash) | revenue collected ÷ spend | Compare vs break-even ROAS from margin (`../../PDCA.md`) |
| Break-even ROAS | price ÷ gross margin per order | Derived from unit economics, not a benchmark |
| Payback | days until cumulative gross margin ≥ spend | For scale decisions beyond first order |
| Refund/return rate | refunds + refused COD ÷ orders shipped | Belongs in margin; watch after scale steps |

Derived sanity checks (arithmetic, catches tracking breaks):
`CPC ≈ CPM ÷ (1,000 × CTR)` · `CPA ≈ CPC ÷ landing CVR` ·
`max CPC = target CPA × landing CVR`. If the dashboard violates these
beyond rounding, a definition or tracking break exists — find it before
deciding anything.

---

## Data sources

| Source | Provides | Watch-outs |
|---|---|---|
| **Meta Ads Manager** (+ pixel / Conversions API) | Impressions, reach, frequency, video views (3s/ThruPlay), link clicks, spend, attributed conversions/revenue | Attribution window defaults differ from other platforms; modelled conversions are estimates — label them; deduplicate pixel vs CAPI events |
| **Google Ads** (+ GA4) | Impressions, clicks, CTR, CPC (search/display/YouTube), conversions, view-through where enabled | Search CTR/CPC are intent-driven — never compare raw to social CTR; GA4 session CVR ≠ Google Ads click CVR; state which is on the dashboard |
| **TikTok Ads Manager** (+ pixel / Events API) | Impressions, video views, watch depth, clicks, spend, attributed conversions | View definitions and watch-depth buckets differ from Meta; native/UGC creative skews hook/hold — compare within platform, against own control |
| **GA4 / site analytics** | Sessions, landing CVR, funnel steps, UTM breakdown | Ad-blockers/consent gaps undercount; use for relative funnel diagnosis, cash for absolutes |
| **CRM / orders / WhatsApp log** | Real orders, revenue collected, refunds, COD refusals, objection log | The cash truth row; manual logs need a named owner and same-day entry or they silently rot |
| **Spend ledger** | Actual charged spend per platform/day | Platform "spend" vs card/bank charges can differ (taxes, FX, thresholds) — reconcile monthly |

Source rules:
- Every dashboard number carries its source + window + definition on hover/
  footnote. A number without provenance does not enter a decision.
- Cross-platform totals: spend and cash may be summed; reach, frequency,
  hook/hold, and attributed conversions may **not** (overlapping people,
  overlapping attribution). Show per-platform, decide on cash.
- UTM convention on every ad (source/medium/campaign = experiment/cell ID)
  so GA4/CRM rows join back to the experiment log without guesswork.

---

## Alert rules

Alerts fire against **pre-registered cycle thresholds and measured local
baselines** (`../../PDCA.md`). Defaults below are (c) heuristics — tune
them per account and record the tuned value in the experiment log.

| Severity | Alert | Default trigger (c) — test locally | Action |
|---|---|---|---|
| 🔴 Hard stop | Tracking break | Test conversion not seen, or conversions = 0 while clicks/sessions normal | Pause decisions (not necessarily spend); fix + re-verify end-to-end before judging cells |
| 🔴 Hard stop | Broken destination | Landing/WhatsApp link errors, wrong price/claim live | Pause affected cells immediately; log time + reason |
| 🔴 Hard stop | Pacing error | Spend rate implies > daily cap before day end, or budget changed without log entry | Pause, correct, log |
| 🟠 Kill candidate | No-signal spend | Cell spend ≥ 2–3× target CPA, zero cash-verified conversions | Classify kill at daily check; diagnose first broken funnel step |
| 🟠 Fatigue | Creative decay | Frequency rising + CTR falling + CPM rising vs own 3-day baseline | Queue refresh hooks/angles; don't just raise budget |
| 🟠 Money drift | CPA above target | Cash CPA > target CPA over the pre-set sample (not one noisy day) | Hold scale; Act phase decides kill/re-test |
| 🟡 Watch | Funnel step drop | Any funnel step (hook/hold/CTR/CVR) drops materially vs control/baseline for 2 consecutive checks | Name the step in the daily read; fix only the first broken step |
| 🟡 Watch | Platform vs cash gap | Platform conversions diverge from cash orders beyond the account's normal gap | Flag in review; never average away; check window/dedup/COD lag |
| 🟡 Watch | Sample stall | Cell will not reach minimum sample by decision date at current pacing | Decide explicitly: extend, consolidate, or close as inconclusive |

Alert hygiene:
- An alert with no owner and no action is noise — every alert maps to the
  Action column or gets deleted.
- Tune or retire alerts monthly (PDCA monthly standardisation): an alert
  that fires daily and changes nothing is training the team to ignore 🔴.
- Hard stops override minimum-sample rules; everything else waits for the
  sample. Peeking-and-killing on a 🟡 is how baselines get corrupted.

---

## Audit checklist — deliverable counts

Run at Stage 9 (pre-launch), at cycle end, and in the weekly review.
Count **actual vs required**; "exists somewhere" is not a count.
Required counts come from `../../PIPELINE.md` stage outputs and the cycle
plan — adjust the "required" column per cycle, never silently.

### Per-cycle artifacts

| # | Deliverable (PIPELINE stage) | Required | Actual | ✓/✗ |
|---|---|---|---|---|
| 1 | One-page brief, approver named (0 Brief) | 1 | | |
| 2 | Phrase bank + ICP card, sources linked (1 Research) | 1 + 1 | | |
| 3 | Competitor teardown rows with link + longevity (2) | per plan | | |
| 4 | Positioning sentence + tiered offer + objection map (3) | 1 + 1 + 1 | | |
| 5 | Angles × hooks (4 Angle & hook) | 6 × 3 = 18 | | |
| 6 | Production prompts with negatives + safe space (5 Prompt) | = shortlisted cells | | |
| 7 | Creatives per cell × formats planned (6 Production) | cells × formats | | |
| 8 | QC sheets scored 8/8 (8 QC) | = live creatives | | |
| 9 | Landing pages with message match + tracking test record (8) | per destination | | |
| 10 | Live test cells = planned cells, naming convention on (9 Publish) | = plan | | |
| 11 | Pre-registered thresholds + sample + decision date (9/PDCA Plan) | 1 set per cycle | | |
| 12 | Daily funnel reads during test (10 Measure) | = test days | | |
| 13 | Cell classifications scale/hold/kill (10) | = live cells | | |
| 14 | Experiment log row closed: verdict + decision + next test (11 Iterate) | 1 per cycle | | |
| 15 | Prompt + result pairs archived (11) | = tested creatives | | |

### Measurement integrity

- [ ] Tracking test conversion seen end-to-end on live ads (event + time recorded)
- [ ] Pixel/CAPI (or Events API) deduplication checked; no double-counted conversions
- [ ] UTMs present on every live ad, campaign = experiment/cell ID
- [ ] Attribution window stated on every report/dashboard view
- [ ] Cash row reconciled: orders, revenue collected, refunds, COD refusals vs spend ledger
- [ ] Sanity arithmetic holds (CPC/CPA relations above) or break explained
- [ ] No cross-platform summing of reach/frequency/attributed conversions
- [ ] Thresholds unchanged since Plan, or change logged as new Plan decision
- [ ] Every number labelled measured / assumption / target until measured

**Audit verdict:** counts complete + integrity clean = cycle may close.
Any ✗ = named owner + fix date in the review notes; a cycle with missing
QC sheets, thresholds, or log row is **not closed**, whatever it earned.

---

## Review meeting agenda

### Daily check (≤30 min, test live — Stage 10)

1. Hard stops / alerts 🔴🟠 — owner + action (5 min)
2. Spend pacing vs cap; tracking alive (5 min)
3. Funnel read in order per cell vs control + thresholds (10 min)
4. Classify: scale / hold / kill / sample-not-met (5 min)
5. Log decisions + any threshold/sample issues (5 min)

Output: updated Decisions panel + log entries. No redesign in this meeting.

### Weekly PDCA review (0.5 d max — Stage 11 + Act)

1. **Verdicts due:** cycles at sample/decision date — confirmed / refuted /
   inconclusive, cash triangulation shown (30 min)
2. **Decisions:** scale steps, kills, winner → new control, capacity check (20 min)
3. **Audit:** deliverable-count checklist + measurement integrity (15 min)
4. **Objections & angles:** real replies/calls → objection ads, FAQ, next
   gap angles from teardown refresh (20 min)
5. **Next cycle Plan:** exactly one hypothesis, variable, thresholds derived
   from margin/baseline, sample, decision date, owner (30 min)
6. **Refresh queue:** fatigue signals → hooks/angles entering production
   while winners still work (15 min)
7. **Standards:** skill/template/threshold updates citing experiment IDs (10 min)

Output: closed log rows, one queued hypothesis, refresh queue, audit
verdict — all written before the meeting ends, not "to be sent later".

### Monthly standardisation (1–2 h)

Baselines refreshed from measured data · thresholds re-derived from actual
margin/refund rates · alert tuning (fire-rate vs actions taken) · archive
hygiene (prompt + result pairs complete) · stale (c) heuristics replaced by
measured values or retired.

---

## QC checklist (this skill)

- [ ] Dashboard shows money-truth row + funnel per cell + decisions + log
- [ ] Every metric defined (formula, source, window) where it appears
- [ ] Alerts bound to pre-registered local thresholds, each with an action
- [ ] Deliverable-count audit run; gaps have owner + fix date
- [ ] Review outputs written in-meeting; experiment log current

## Ethics / guardrails

- No fake proof, invented numbers, or modelled conversions presented as
  measured. Platform estimates are labelled estimates.
- Health/supplement and other regulated claims follow platform policy and
  category rules (see `ad-qc-gates`); monitoring never launders a claim
  QC rejected.
- Customer data (WhatsApp/CRM) used with consent, minimised, and never
  pasted into shared dashboards beyond aggregate counts.

## Related

- `../../PDCA.md` — Plan-Do-Check-Act loop, threshold derivation, cadence.
- `../../templates/experiment-log.md` — the log this skill audits against.
- `../paid-media-ops`, `../campaign-analysis`, `../cro-ab-testing`,
  `../ad-qc-gates` — decisions, teardowns, test design, pre-spend gates.

## Source-bank additions (2026-12-14, see ../../SOURCE-BANK.md)
- Deming preferred PDSA over PDCA: STUDY (compare actual vs PREDICTED,
  revise the theory), not just Check. Write the prediction BEFORE the test.
  https://deming.org/explore/pdsa/ · https://asq.org/quality-resources/pdca-cycle

## Source-bank additions (2026-12-14, see ../../SOURCE-BANK.md)

PDCA hour, from 14 new grade-a sources (Kohavi, CUPED, always-valid
inference, Booking/Netflix/Airbnb, Google/TikTok/Meta official,
Meridian/Robyn/GeoLift, OSF preregistration) + 20-ad measurement
(`research/hourly-2026-12-14-2111-20-ads.md`):

1. **OEC + guardrails, pre-registered.** One Overall Evaluation
   Criterion and its guardrails are written before launch (Kohavi);
   timestamp the hypothesis/design/stopping rule (OSF) so the winning
   metric cannot be chosen after results. Trigger case: John Lewis
   2026 — 1.3M views (low) vs System1 5.6★ (best since 2019); without a
   pre-registered OEC both sides can claim victory.
2. **Twyman check before celebrating.** A surprisingly large lift is an
   instrumentation/SRM/tracking error until audited (Kohavi). First
   response to a miracle cell = audit assignment + tracking, then scale.
3. **CUPED with a ρ-check.** Pre-period adjustment cut variance ~50% on
   clicks but <5% on revenue/user at Bing. Before promising a shorter
   test, measure pre/post correlation for THAT metric; revenue tests
   gain far less than engagement tests. Covariate = pre-assignment only.
4. **Peeking rule.** Daily checks observe and guard; they do not declare
   winners on standard p-values (invalid under optional stopping).
   Either fixed-horizon readout on the pre-registered date, or
   always-valid (mSPRT) inference if early stopping is truly needed.
5. **Randomization-unit audit.** Cookie/device-level assignment
   attenuates true ad lift ~3x (Meta Research). Before killing a
   creative on a null lift test, audit identity overlap/unit; prefer
   person-level (Conversion Lift) or geo designs.
6. **Portfolio threshold, not p=0.05 worship.** For many cheap creative
   tests, profit-maximizing programs test more ideas, smaller, with
   relaxed thresholds (Netflix 2024) — calibrated by guardrails and
   kill cost, pre-registered per cycle. One perfect test is the enemy
   of a learning rate.
7. **Failure repository.** Log failures with the same care as wins
   (Booking.com); before briefing a "new" angle, search the log —
   re-testing a dead idea under a new name is a defect.
8. **Fatigue trigger = platform status + trend, not calendar.**
   Meta Ads Manager `Creative limited` (cost/result above past ads,
   <2x) / `Creative fatigue` (≥2x) plus frequency↑ CTR↓ CPM↑ together
   = refresh with materially different creative (TikTok official:
   refresh on signal, 3–5 creatives × 3–5 diversified ad groups).
9. **Egypt OOH no-metric rule.** December 2026 Egypt OOH census: 10/10
   campaigns with no published per-campaign metric (INSITE/AdMazad).
   A board without a pre-agreed readout (geo holdout, QR/short-code,
   branded-search lift, store-visit proxy) is logged as spend, never
   as evidence. Next cycle's Plan must name the readout before Do.
10. **MMM is calibrated, never standalone.** Robyn/Meridian/PyMC-Marketing
    allocate budget only after lift/geo ground-truth calibration;
    uncalibrated MMM output is a hypothesis, labelled as such.

## Source-bank additions (2026-12-15 08:11, see ../../SOURCE-BANK.md)
11. **Anti-tampering gate (Deming funnel, a).** Plot CPA/CTR/hook-rate on a
    run/control chart; forbid budget/creative changes responding to
    common-cause noise. Act only on special-cause signals or a
    pre-registered PDSA with written prediction.
12. **Poka-yoke + cost-of-quality (ASQ, a).** Blocking source checks
    (real product reference, price, claim, safe-zone, captions, audio)
    replace final inspection; justify by external-failure cost. Tally
    escapes on a check sheet, Pareto the vital few monthly.
13. **Measurement-system GR&R (ASQ, a).** Two reviewers scoring the same
    ad differently = broken rubric, not a creative verdict. Calibrate
    reviewers before trusting scores.
14. **SRM + power before verdicts (Kohavi, a).** 44:56 on designed 50:50
    invalidates the test; precompute MDE. Incrementality needs no-ad
    holdout (Google Conversion Lift, a) — attribution/A/B alone never prove it.
15. **Metric-integrity readout (20-ad measure 2026-12-15).** Every reported
    figure carries platform + paid/organic + brand-vs-independent +
    sentiment. Cross-platform sums and brand-reported totals are labelled,
    never ranked raw (Nike 3B brand-reported; Walmart 13M views/22.4%
    negative). Utility fit (Maggi Egypt) and 24–48h backlash scan are
    first-class metrics, not footnotes.

## Source-bank additions (2026-12-15 21:11, see ../../SOURCE-BANK.md)
16. **Control limits, not targets (NIST Shewhart, a).** Plot CPA/CTR/
    hook-rate in time order; ±3σ from process variation. Only
    out-of-limit = act; inside = common-cause, hands off.
17. **Jidoka stop authority (Toyota, a) + FMEA pre-mortem (ASQ, a).**
    Any reviewer stops publish on claim/price/product defect; before
    launch list failure mode × effect × cause, Action Priority first.
18. **Price nonconformance (Crosby, a) + Taguchi loss (b).** Escaped
    defect cost in EGP in the log; off-target inside spec still loses
    quadratically — aim on target, don't just pass.
19. **Pretest as spend gate, honestly (Kantar LINK a / System1 b).**
    Top-third +33% sales vs bottom-third −27% (970 cases); Star+Spike+
    Fluency split long/short/brand. AI pretest screens, human/live
    confirms. Egypt/Arabic panel+norms unverified — check before spend.
20. **Adversarial guardrail pretest (20-ad measure).** Ring 91.8 liking
    failed privacy; Coca-Cola internal win failed sentiment guardrail.
    Separate worst-interpretation test: privacy/identity/minors/health/
    money/out-of-context screenshot. Liking never overrides guardrail.
21. **Provenance + automated-variant control.** Dior hand-drawn claim,
    REI Meta-generated two-handlebar bike: ledger human/automated/
    generative per asset; platform variants = your ads legally —
    human gate, version log, kill-switch, daily escape scan.
22. **Blameless postmortem + correction SLA (Google SRE, a).** Impact,
    root cause, owned preventive action; stop/apologize/correct at
    same reach, refund when false claim moved a purchase (Sillybandz).
    Bandit auto-allocation biases naive comparisons (arXiv, a) —
    reweight or hold out before declaring a winner.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Quality Monitoring — مراقبة الجودة والقياس** — Quality Monitoring — مراقبة الجودة والقياس
- **Candidates:** generate diverse design candidates differing by concept, hierarchy, layout, type/colour, density, component states, and motion; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** task comprehension 25, hierarchy 20, usability 20, trust/action 15, aesthetics/signature 10, RTL/accessibility 10.
- **Hard gates:** console clean; no overflow; contrast/focus/targets pass; all states designed; Arabic/RTL intact.
- **Evidence:** same-content mobile/desktop screenshots, task flow, deterministic checks, blind pairwise finalists; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the whole flow in the real browser/device sizes, including empty/error/loading states; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
- **Viral Front Gate:** before production, this skill inherits Stage 0 seed/persona, demand, one promise, packaging/opening, retention, share/save, emotion, and score/gate; no script/render before pass or logged owner override.

<!-- incomplete-list-open-loop:v1 -->
## Incomplete-List Open Loop (owner order 2026-12-19)
Where a list/table/checklist genuinely fits, consider the empty-table
retention pattern (`skills/incomplete-list-open-loop/SKILL.md`): Frame 0
shows a titled incomplete table/list/scale with named rows, muted-readable
(topic + stakes + open question in 2s, presentation-opening and
process-first compatible); rows fill one by one on beats, strongest/verdict
row last, completed table held at the end. Adaptation here: proof/benefit checklist fills row by row; claims true, product truth veto.
Declare row count + fill times in the brief/plan; every promised row paid
off, no fake/padded rows, safe-zone/168px readability, SFX or deliberate
silence per row fill. Bounded hill-climb tournament on list title, row
order, fill timing; measure stayed/VVSA, APV/completion, rewatch, share/save
vs comparable work, one variable per test. Evidence: Logan Forsyth breakdown
(8.3M -> 43.9M creator-reported repost example, not controlled proof).

<!-- hook-taxonomy-mandatory:v1 -->
## Hooks Mandatory (owner order 2026-12-20)
Every video/output here MUST pass the hook gate
(`skills/hook-taxonomy-mandatory/SKILL.md`, 36 hook types:
anticipation, fake-out, danger, curiosity gap, incomplete list,
process-first, before/after, impossible number, villain, confession,
wrong-answer, countdown, comparison, shock, question, pattern
interrupt, audio/text hooks, and more). No script/render without
declared hook: types, source scene, Frame 0, 0-4 word text, first
line, first sound, open question, stakes, partial/full payoff times.
STORY LAW: open at the MOST EXCITING scene (cold open / in medias
res), withhold its outcome, then rewind/continue and return to that
scene for payoff; never setup/greeting/logo/title/definition first.
Muted 2s: topic+stakes+question. Hill-climb 5-8 hook TYPES -> beam 3
-> blind pairwise; partial payoff ~25%, re-hook 40-60%, full payoff +
callback. Adaptation here: pain/identity/objection-first or fake-out opening, product truth veto, proof payoff. Truth/Arabic veto;
measure VVSA/stayed + APV/completion, predicted vs realised logged.
Evidence: Sam Foundation reel anticipation/fake-out/danger (creator
claim, lead-magnet engagement, not proof); no hook guarantees virality.
