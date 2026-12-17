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
