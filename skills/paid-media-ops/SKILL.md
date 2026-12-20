# Paid Media Ops — تشغيل الإعلانات المدفوعة
Adapted in own words; reference: AgriciDaniel/claude-ads (MIT, 11,763★ at audit 2026-12-14), coreyhaines31/marketingskills ads (MIT, 66,240★). See ../../SOURCES.md.

## When to use
- Launching, auditing, scaling, or killing paid campaigns on any platform (PIPELINE stages 9–10).
- Budget decisions: where the next pound goes, test vs scale split, when to stop.
- Diagnosing decay: rising CPA, creative fatigue, tracking breaks, attribution arguments.
- NOT before ad-qc-gates 8/8 and tracking verification — spend never substitutes for either.

## Audit before spend
- Tracking: pixel/CAPI/UTM/server events verified with a real test conversion, deduplication checked.
- Account structure by intent/funnel stage, not by internal org chart.
- Creative fatigue: frequency climbing + CTR decay + CPM rising = refresh creative, not just budget.
- Landing match: ad promise = page headline (ad-qc-gates gate 6); page speed on mid-range phone.
- Budget vs learning thresholds: enough daily budget per ad set to exit learning, or consolidate.
- Attribution window stated in every report; platform default ≠ truth.

## Platform routing
- Google Search: intent capture — existing demand, exact problem language.
- YouTube: demand creation + retargeting with proof/story creative.
- Meta: creative-as-targeting, broad audiences; the ad does the targeting.
- TikTok: native UGC energy; polished corporate creative underperforms by design.
- LinkedIn: B2B roles/industries where ticket size justifies CPM.
- Amazon/Apple retail: purchase-intent shelf space for product searches.

## Workflow
1. **Pre-register the test:** angle, variable, budget ring-fenced, kill/scale thresholds written (ad-qc-gates gate 7).
2. **Launch test matrix:** few strong angles × hooks, not 40 near-identical ads splitting budget.
3. **Read the funnel in order:** thumbstop → hold/retention → CTR → CVR → CAC → payback; fix the first broken step only.
4. **Kill fast, scale stepwise:** pause losers at threshold; scale winners +20–30% steps or duplicate, watch CPA after each step.
5. **Refresh before fatigue:** new hooks/angles queued while winners still work (shortform-clipping winners feed here).
6. **Weekly loop:** teardown → hypothesis → test → scale/kill → prompt+result asset log (PIPELINE).

## Budget rules
- Test budget ring-fenced from scale budget; tests never starve winners, winners never fund endless tests.
- Kill heuristic (label it heuristic): spend = 2–3× target CPA with zero conversions = pause and diagnose.
- Scale in +20–30% steps or duplicate into new budget; never 5× overnight and blame the algorithm.
- Never optimise to a vanity metric (reach, cheap clicks) when the business needs buyers.
- Egypt/EGP reality: judge CPA against real margin and cash collected, not platform ROAS screenshots.

## Attribution honesty
- Platform numbers overlap and double-count; GA4/CRM/cash-collected triangulation decides.
- Incrementality test (geo/holdout) before any big scale jump justified only by platform reporting.
- Report ranges and windows honestly; a precise-looking fake number is worse than an honest range.

## QC checklist
- [ ] Tracking test event received end-to-end before first pound spent
- [ ] Kill/scale thresholds + test budget written pre-launch
- [ ] Funnel read in order; only the first broken step being fixed
- [ ] Fatigue signals checked weekly; refresh creative queued
- [ ] Results triangulated (platform vs GA4/CRM/cash), window stated

## Ethics / ToS guardrails
- Platform ad policies obeyed (health/finance claims, before/after, personal attributes); no cloaking or ban evasion.
- No fake engagement, bought followers, or misleading landing redirects.
- claude-ads + marketingskills are MIT: ideas adapted in own words with attribution. Full audit: ../../SOURCES.md.

## Adoption phase C merges (2026-12-17)
- No paid render/generation without the quote + retry cap + ceiling in `../ad-compliance-cost-gates/SKILL.md`; actual vs quoted cost logged, >20% variance pauses the lane.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Paid Media Ops — تشغيل الإعلانات المدفوعة** — Paid Media Ops — تشغيل الإعلانات المدفوعة Adapted in own words; reference: AgriciDaniel/claude-ads MIT, 11,763★ at audit 2026-12-14, coreyhaines31/marketingskills ads MIT, 66,240★. See ../../SOURCES.md.
- **Candidates:** generate diverse offer/message candidates differing by audience pain, angle, proof, price framing, guarantee/risk reversal, and CTA; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** qualified response 30, value clarity 25, trust/proof 20, margin/unit economics 15, shareability 10.
- **Hard gates:** truthful claims; product/price accuracy; no unsupported cure/proof claims; economics survive CAC/margin math.
- **Evidence:** offer sheet, unit-economics check, creative contact sheet, bounded lead/spend test where authorised; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** judge creative + landing + follow-up + economics as one funnel; then run the repo final-whole climb before ship/publish.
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
