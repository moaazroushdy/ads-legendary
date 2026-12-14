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
