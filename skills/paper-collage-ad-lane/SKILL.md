---
name: paper-collage-ad-lane
description: Paper-cut collage style lane for ads — one visual metaphor, real brand/product assets, style-locked keyframes, motion previs before final, layered final render, with Egyptian voice and Arabic typography owned by our gates. Use when a tactile collage look is chosen for a supplement or brand ad.
---

# Paper-Collage Ad Lane — إعلان كولاج ورقي

Original skill written for Moaaz's ads system (2026-12-17, Adoption phase C).
Attribution of ideas: `Jane-xiaoer/paper-collage-ad-codex` (one visual metaphor,
real brand assets, style-locked keyframes, motion previs, layered final), studied via
`awesome-video-skills-study/promo-avatar.md`. No code or text copied. Its local
voice-cloning component is deliberately NOT adopted: voice is the approved Egyptian
voice under `egyptian-golden-announcer-voice` / `arabic-ai-voice-pronunciation`.

## When this lane wins
Tactile, handmade trust; explaining a mechanism with cut-out layers; standing out in a
feed of glossy AI renders. It loses when exact product realism is the proof — then use
`product-hero-fidelity` instead. Pick the lane in the brief, not mid-render.

## Rules
1. **One visual metaphor per ad.** The whole film is one paper world (e.g. a paper
   staircase the character climbs = daily routine). A second metaphor = a second ad.
2. **Real assets only.** Real pack photo (natural real-life size, never family-size),
   real logo, real brand colours. Paper texture may frame the pack; it may never
   redraw, recolour, or "improve" the label.
3. **Style-lock before motion.** Lock 3–5 keyframes (hook, mechanism, proof, offer,
   end frame) as stills and get them approved. Palette, paper grain, edge style
   (torn vs scissor-cut), shadow depth, and type style are frozen in a one-page
   style sheet; every later frame is judged against it.
4. **Previs is not final.** A generated motion previs (any image/video model) is for
   timing and camera only — assume its text is wrong and its label is invented.
   Final is built from layered assets (transparent PNG layers / code composition)
   so every pixel of product and Arabic type is ours.
5. **Arabic type is ours.** No baked AI Arabic. Captions/headlines are set in the
   editor with full-glyph Arabic fonts, RTL shaping, safe zones
   (`arabic-video-typography`, `platform-text-safe-zones`). Garbled Arabic vetoes.
6. **Privacy/provenance check.** Every collage element is ours, licensed, or CC0 with
   the licence logged (see `cc0-sfx-frame-exact` ledger habit for audio; same ledger
   for images). No scraped faces, no unlicensed magazine cut-outs in commercial work.

## Pipeline
`Metaphor (1 line) → style sheet → keyframes locked → previs (timing only) →
layered build → Egyptian voice → Arabic type in editor → SFX frame-exact →
ad-qc-gates 7/7 → formats 9:16 + 4:5 + 1:1`
- Beat map first: hook ≤1.5s, one new paper layer/reveal per beat, payoff held,
  end frame = pack + promise + CTA held 1s.
- Motion grammar: layers slide/peel/pop with paper physics (slight overshoot, soft
  shadow shift); one camera move per shot; nothing floats without a paper reason.
- Carry check: something visible survives each beat boundary (colour, shape, layer)
  so cuts feel like turning a page, not changing the subject.

## QC checklist
- [ ] One metaphor, repeatable in 5 words by a stranger
- [ ] Pack is the real photo at natural size; label pixels untouched
- [ ] Keyframes approved before motion; final matches style sheet
- [ ] No baked AI text; Arabic shaped, in safe zones, readable at 168px muted
- [ ] Voice passes Egyptian gate; captions verbatim
- [ ] Asset licence ledger complete; no unlicensed cut-outs/faces
- [ ] `ad-qc-gates` 7/7 on the final MP4 (not the previs)

## Verdict template
`Collage ad: [name] | Metaphor: [ ] | Keyframes locked: ☐ | Pack real/natural: ☐ | Arabic: PASS/FAIL | Licences logged: ☐ | Verdict: SHIP / FIX [item]`

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **paper-collage-ad-lane** — Paper-cut collage style lane for ads — one visual metaphor, real brand/product assets, style-locked keyframes, motion previs before final, layered final render, with Egyptian voice and Arabic typography owned by our gate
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
