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

## Source-bank additions (2026-12-14 22:11, ad-prompting rotation, see ../../SOURCE-BANK.md)
- **Negatives are architecture-dependent (a):** Runway Gen-4 / FLUX.2 /
  Ideogram reject negative prompts (describe what SHOULD appear: "locked
  camera", not "no movement"); Midjourney `--no`, Leonardo, SD use them as
  weights. Mechanism: classifier-free guidance (Ho & Salimans) — negatives
  do nothing at CFG=1 / distilled Turbo. Check model first, never copy a
  negative list across tools.
- **Prompt by input type (a):** still = full scene; image-to-video =
  MOTION only, never redescribe the image (Runway/Kling); reference mode =
  assign each asset a job ("@Image1 = character, preserve face/clothing")
  + timestamped beats/dialogue/audio fields (MiniMax H3). Hero frame →
  motion prompt → asset-role sheet.
- **Copy: examples + position beat adjectives (a):** few-shot >> zero-shot
  (Brown 2020); 3–5 diverse tagged exemplars + explicit format + the why
  (Anthropic); primacy/recency U-curve (Liu 2024) — winning exemplars and
  hard constraints (claims/price/CTA) at prompt TOP and BOTTOM, brief in
  middle. Reasoning exemplars audience→angle→hook→proof (Wei 2022).
- **Word order = priority (a):** FLUX.2/Leonardo weight earliest words
  most; 30–80 words (FLUX), <150 (Ideogram), short+simple (Midjourney).
  In-image text ≤25 chars optimal (Imagen) — long copy in post.
- **Asset-lock before generation (20-ad measure 22:11):** locked reference
  for character/pack/logo/font/colour; prompt MOVES the asset, never
  redesigns it. Product from real photo/scan, AI generates surroundings
  only (Maestro Burger/Sprite Egypt) — generated label = auto-reject.
- **Arabic typography layer separate:** generate image text-free, composite
  designed Arabic, proofread. Egypt winners (بكيفي / هي هي / سيب مهامك)
  use designed type as hook; model-rendered Arabic = letter-risk.
- **Disclosure by design + human-proof pairing:** AI label in caption/
  end-card from v1; planned making-of/BTS as publishable asset (Prada/
  Levi's earned more from proof than film). Realistic AI faces with no
  reason = backlash/withdrawal risk (McDonald's NL, Dec 2026).
- **Variant matrix before production:** hero × 30/15/6s × 9:16/1:1/16:9 ×
  task/audience, one fixed line (Gemini Egypt / MG / Sainsbury's).
- **Prompt eval gate:** prompts are versioned assets — test cases assert
  CTA present, no cure claim, length, price exact (Promptfoo, TOOLS.md).

## Source-bank additions (2026-12-15 09:11, ad-prompting rotation, see ../../SOURCE-BANK.md)
- **Prompt = program, not prose (a):** DSPy signatures/modules compiled
  against a metric beat hand-tuned strings; Self-Consistency votes over
  diverse variants; Tree of Thoughts branches/backtracks for concepts;
  ReAct retrieves facts between steps so claims stop hallucinating.
  Practical stack: golden examples -> metric -> optimize -> eval gate
  (Promptfoo/DeepEval) -> versioned registry (Langfuse).
- **Spatial/reference conditioning beats adjectives (a):** ControlNet
  (edges/depth/pose) locks layout; IP-Adapter/PhotoMaker lock product/
  identity from reference images; GlyphControl shows in-image text needs
  a glyph/layout input — Arabic headline still composited in post.
- **Reference-role tags (b):** assign every asset a job in-prompt
  (@Image1 = pack, preserve label; @Video1 = camera move) and disable
  prompt-extend/auto-rewrite when exact wording/claims matter (ComfyUI/Wan).
- **Settings are part of the prompt (a/b):** CFG 5-15 on SDXL-class
  (higher fries, lower drifts); aspect ratio prompted natively per
  placement, never cropped later; 480p/low-credit preview before hero
  render (CapCut); workflow JSON + seed + model + licence = the asset.
- **Disclosure is a platform field, not a caption afterthought (a):**
  TikTok Shop + Google Ads require AI labels/toggles; label in the ad
  manager from v1, overlay where required, never substitute own watermark.
- **20-ad lesson (09:11):** cutdown-first (Amazon 20s UK 99.7M reported
  vs 214K full film), recurring mascot/asset (Aldi Kevin, Duolingo Duo),
  local usage occasion (Pepsi Egypt Night, Enta El Hal), product proof
  in first 5s (EBank/Housing Bank reach without engagement), AI continuity
  failure = comment backlash even when System1 emotion scores top
  (Coca-Cola trucks, Toys R Us). See QC Gate 28.

## Source-bank additions (2026-12-15, see ../../SOURCE-BANK.md)
- **Stability SDXL / OpenAI PEM / Adobe / Gemini 101 / Copilot / Meta Advantage+ / Cohere / Canva / CapCut / Pika / Suno / Amazon / X Grok / ElevenLabs:** official guidance shows structured subject→action→setting→lighting→mood formula; place compliance constraints at prompt start+end; use CoT/few-shot; prefer short action-oriented prompts. [a]
- **Prompt eval & orchestration:** DSPy for metric-driven optimization; Langfuse for versioning/traces; DeepEval for QA gate before publish. [a]
- **Reference consistency tools:** IP-Adapter for style/product/character; InstantID R&D only (licence caution). [a]
- **Media stack:** ComfyUI/InvokeAI layered or graph workflows; Real-ESRGAN for final still upscale; WhisperX for Arabic word-timed captions; rembg BiRefNet for clean cutouts. [a]

## Source-bank additions (2026-12-15 22:11, ad-prompting rotation, see ../../SOURCE-BANK.md)
- **Model dialect is dated, not universal (c, 7-vendor comparison):**
  Veo/Sora/Runway/Kling/Luma/LTX/MiniMax guides contradict on negatives,
  dialogue quotes and prompt shape; agree only on concrete nouns +
  motion-only image-to-video. Every prompt record carries model+version+
  date; a recipe ported across models is re-tested at low res first.
- **Reference budget: more assets != more control (b/c):** Seedance-class
  reference mode accepts up to 50 assets, stable sweet spot 1-8 subject
  images / 5-10s subject video; start 1 product-or-character + 1 style +
  1 motion. Re-mention @image/@video at each beat to bind role; never
  burn role labels into the image. Skipped character slots = invention.
- **Keyframe-plate fan-out (c workflow):** lock SKU geometry/lighting in
  verified portrait keyframes FIRST, then fan plates to video models by
  shot role (hook/macro/scene); archive plates as statics/covers. One
  prompt never does geometry + motion + layout at once.
- **Optimize exemplars before instructions (a):** APO evidence — exemplar
  selection can eclipse instruction rewriting; reuse validated outputs
  as exemplars, optimize both within budget. Promptbreeder/OPRO/DSPy
  need held-out eval + change control or they overfit the dev set.
- **20-ad lesson (22:11):** winners are asset-locked worlds (LEGO craft,
  Budweiser restraint, Egypt star anthems) — promptability is low where
  value is rented star/craft; AI prompt must protect the one detail that
  cannot be lost and leave CTA/price/claims to editor compositing.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Ad Prompt Engineering — Legendary Ads** — Ad Prompt Engineering — Legendary Ads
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
