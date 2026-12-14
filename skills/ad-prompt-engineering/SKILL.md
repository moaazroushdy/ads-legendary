# Ad Prompt Engineering — Legendary Ads

## When to use
Any AI-generated ad: image, video, UGC script, primary text, headline set. This is the core skill; load hook-and-copywriting + visual-direction + offer-architecture with it.

## Evidence labels
(a) measured/platform-documented · (b) classic practitioner consensus · (c) creative heuristic — test, don't trust.

## The one rule
A prompt is a creative brief, not a wish. Generic prompt → generic ad → no scroll-stop (b). Every prompt must name: audience moment, single promise, proof, visual scene, style system, negative constraints, output contract.

## Master formula (image/video generation)
```
[Subject + exact action] in [specific setting with lived-in detail],
[lighting: source, direction, temperature], [camera: lens feel, angle, movement],
[composition: focal point, negative space for hook text, rule-of-thirds anchor],
[color palette: 2-3 named colors + brand color], [mood in one word],
[format: 9:16 / 4:5 / 1:1, safe zones], photorealistic / [named style],
no text, no watermark, no extra fingers, no logo distortion
```
Why it works: setting+action gives story, lighting+camera gives production value, negative space gives hook room, negatives remove AI tells (b/c).

## Master formula (LLM ad copy)
```
ROLE: senior direct-response creative strategist.
PRODUCT: [one sentence + price]. AUDIENCE: [age + situation + pain, specific].
AWARENESS: [unaware/problem/solution/product/most-aware — Schwartz].
PROMISE: [single outcome]. PROOF AVAILABLE: [only real proof; invent nothing].
OBJECTION #1: [...]. VOICE: [3 adjectives + example line].
OUTPUT: 6 concepts, each: angle name / hook line 1 / primary text / headline /
visual prompt (formula above) / CTA. Angles must differ: problem, story,
curiosity, proof, enemy, identity. Flag any claim needing a real figure.
```

## Creator method: AbdUlrh Man (@abdullrhmaaan) — surgical edit system
Identified 2026-12-14 (Dubai, 357k FB followers; reel 1951891879499930 analyzed; YouTube channel not yet located — see research/creator-analysis.md). Observed method, why his AI ads look clean:
1. **Edit one thing only:** `[keep this scene identical: lighting, perspective, all other elements] change ONLY [X] to [Y], match shadows/reflections`. Tiny scope = model consistency holds (b/c).
2. **Mascot continuity:** same character (his chicken) in every scene = distinctive asset; fixed subject, infinite contexts (Absolut formula, research/best-ads-top10-analysis.md).
3. **Before/after one cut:** show transformation, never describe it. Frame 0 = curiosity object; payoff = product retrieved/revealed.
4. **Impossible scale hook:** giant hand / miniature world / surreal swap in first second.
5. **Localization swap:** same scene, sign/text English↔Arabic — one master visual, per-market variants.
6. **Layer isolation:** extract element as sticker/layer, recompose — build asset library per product.
Prompt skeleton (inference labelled c until his channel/prompts seen):
```
Edit this image: keep everything identical. Replace only [element] with [new element],
same position/scale, match [light direction, color temperature, shadows]. Photorealistic.
```
Iteration: one element per generation; chain edits; never regenerate whole scene to fix one detail.

## Iteration loop (how beautiful ads actually happen)
1. Generate 6 angles, not 6 versions of one angle (a/b: creative diversity beats volume of sameness).
2. Kill by QC gates (ad-qc-gates skill), keep 2.
3. Vary ONE variable per round: hook, first frame, proof, offer framing.
4. Winner → produce 3 formats (9:16, 4:5, 1:1) + 3 hook swaps.
5. Log prompt + result in campaign-analysis template; prompts are assets.

## Prompt anti-patterns
- Adjectives without scene ("stunning premium ad") (c).
- Three promises in one ad (b: one ad, one idea — Bernbach/Reeves).
- Fake proof, fake testimonials, invented numbers — never (a: platform policy + trust).
- Text baked into AI image (garbled); add text in editor, keep negative space.
- Stock-photo smile + logo slap = invisible (b).

## QC checklist
- [ ] Audience moment named, not demographic only
- [ ] One promise, proof real or flagged
- [ ] First frame/line stops scroll without sound
- [ ] Negative space + safe zones for hook text
- [ ] Negatives listed; no AI tells
- [ ] Output contract: angles differ, formats listed

## Source-bank additions (2026-12-14, see ../../SOURCE-BANK.md)
- Veo dialogue syntax (official): `Character says: line` — colon, NO quotation
  marks; quotes can render as on-screen text. One focused scene/beat per clip.
  https://cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice
- Character consistency = verbatim character block pasted unchanged into every
  shot prompt + same seed where supported (Google best-practice doc above).
- Image-to-video: prompt the MOTION only, never redescribe the image
  (Runway guidance, secondary-reported — grade c).
