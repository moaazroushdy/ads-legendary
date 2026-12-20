# CRO & A/B Testing
Reference: coreyhaines31/marketingskills (MIT) — ideas adapted in own words, no verbatim copying. See ../../SOURCES.md.

## When to use
- Landing/pricing/checkout page exists and gets traffic, but conversion is below what the offer deserves.
- Before scaling paid spend: a CVR lift compounds every ad pound; fix the page before buying more clicks.
- After a winning ad is found (paid-media-ops) and message match to the page is the next bottleneck.
- NOT when traffic is near zero (no statistical power) or the offer itself is unproven — fix offer first (offer-architecture).

## Workflow
1. **Baseline:** record current CVR, traffic/week, device split, top exit point. No baseline = no test.
2. **Friction audit:** walk the page as a stranger on mobile: message match, proof near claim, form fields, speed, trust gaps, one CTA.
3. **Hypothesis:** Changing [element] for [audience] will move [metric] because [psychology]. One variable per test.
4. **Pre-register:** primary metric, minimum sample / runtime, significance threshold, guardrail metrics — written BEFORE launch.
5. **Run clean:** 50/50 split, no mid-test edits, no peeking-and-stopping early on a lucky spike.
6. **Decide:** ship winner, kill loser, or call inconclusive honestly. Log learning either way.
7. **Iterate:** next test attacks the next-biggest friction point; winners become the new control.

## Rules
- One variable at a time; bundled changes teach nothing about what worked.
- Guardrail metrics always: refund rate, complaint rate, lead quality — a CVR win that poisons quality is a loss.
- Mobile first: most ad traffic is phone; test the 390px view before desktop polish.
- Message match: ad headline = landing H1, same promise, same words (see ad-qc-gates gate 6).
- Proof sits next to the claim it supports, not buried in a footer testimonial wall.
- Cut form fields to the minimum the next step truly needs; every field costs conversions.
- Speed is CRO: slow page = paid clicks leaking before the headline renders.
- Pricing page: honest anchor, ethical decoy (real tier, real value), guarantee clarity, FAQ ordered by objection frequency.
- Sample honesty: underpowered test = "directional signal", never reported as proven lift.

## Templates / prompts
- Hypothesis: `Changing [H1/CTA/proof placement/price frame] for [segment] will move [CVR/CTR-to-checkout] by [direction] because [loss aversion / clarity / trust / friction].`
- Test log row: `date | page | variable | control | variant | n | CVR Δ | guardrails | verdict | learning`
- Friction audit prompt: "You are a skeptical first-time visitor on a phone. List every moment you'd hesitate, distrust, or leave, in scroll order. No compliments."
- FAQ order prompt: "Rank these objections by how often they kill the sale, not by how easy they are to answer."

## QC checklist
- [ ] Baseline + primary metric + sample/threshold written before launch
- [ ] Exactly one variable differs between control and variant
- [ ] Guardrail metrics (refund/complaint/quality) tracked, not just CVR
- [ ] Mobile view checked; page speed acceptable on mid-range phone
- [ ] Result logged with learning, win or lose; inconclusive labelled as such

## Ethics / ToS guardrails
- No dark patterns: fake countdowns, hidden fees, confirm-shaming, pre-ticked boxes, disguised ads.
- Decoy/anchor tiers must be real offers a buyer could actually choose.
- Test persuasion clarity, never deception: if the variant only wins by misleading, it fails regardless of CVR.
- Respect consent/privacy law for tracking and experimentation tools; honour opt-outs.

## Sources / attribution
- coreyhaines31/marketingskills (MIT, 66,240★ at 2026-12-14 audit): CRO, ad-creative, analytics, competitor-profiling ideas → this skill + paid-media-ops.
- Adapted in own words; structure follows this repo's skill format. Full audit: ../../SOURCES.md.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **CRO & A/B Testing** — CRO & A/B Testing Reference: coreyhaines31/marketingskills MIT — ideas adapted in own words, no verbatim copying. See ../../SOURCES.md.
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
