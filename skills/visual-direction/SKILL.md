# Visual Direction for Ads

## When to use
AI image/video ads, thumbnails, static creative, brand look.

## Rules
1. One focal point, one emotion, one brand color anchor (b).
2. Frame 0 is the ad: end-state or tension visible before play (b, short-form).
3. Lighting is production value: name source/direction/temperature in every prompt (c→test).
4. Lived-in detail beats studio perfection for UGC trust; studio perfection for luxury (b).
5. Negative space top-third for hook text; nothing critical bottom-third/right rail in 9:16 (a: platform safe zones).
6. Faces: eyes to camera for direct response, eyes to product for demonstration (c).
7. Contrast test: readable at 168px, grayscale, 120px stamp (from viral-thumbnails skill).
8. Consistent visual signature across campaign = memory structure (b: Sharp distinctive assets).
9. Show mechanism, not just result: hands using product, before/after split (b).
10. No baked AI text; typography in editor, condensed bold, ≤4 words hook overlay (b).

## Style systems (pick one per campaign)
- UGC raw: handheld, natural light, real room, captions burned.
- Premium minimal: single object, soft shadow, muted palette, serif headline.
- Bold graphic: flat color block, huge type, product cutout, sticker lift.
- Cinematic: anamorphic feel, teal/orange or brand duo, slow push-in.

## QC
- [ ] 168px + grayscale pass
- [ ] Safe zones respected
- [ ] Brand recognizable without logo
- [ ] No AI tells (hands, text, reflections)

## الزتونة (Essence)
The eye votes before the mind reads: one focal point, one emotion, one
brand colour anchor, readable at thumbnail size in grayscale. Visual
direction is memory engineering (Sharp): the same distinctive assets —
colour, character, type, layout, sound — repeated until the brand is
recognised without the logo. Frame 0 is the ad; everything after is
confirmation. Precision specs live in `visual-neuroscience-framing`
(1080×1920 grid, safe stage, centring ±30 px).

## Core formula
`One focal point × contrast (≥7:1 hook text target) × negative space
≥35% × fixed distinctive assets = scroll-stop + memory`.

## Worked example
Static 4:5: dark ground, product hero centre (30–45% of frame height),
single saturated accent on product only, hook ≤4 words top-third,
hands demonstrating mechanism, brand colour strip identical across the
set. Squint test: one shape survives. Grayscale test: promise still
reads. 168 px test: contest/promise legible or re-layout, not re-colour.

## Measurable rules
- 168 px + grayscale + 120 px stamp tests pass before QC (b).
- Safe zones: nothing critical top 220 / bottom 420 / right rail (9:16).
- Lighting named (source/direction/temperature) in every prompt (c→test).
- No baked AI text; condensed bold type in editor, hook overlay ≤4 words.
- Style system picked once per campaign (UGC raw / premium minimal /
  bold graphic / cinematic) — mixing systems dilutes memory.

## Adoption phase C merges (2026-12-17)
- Paper-collage look = `../paper-collage-ad-lane/SKILL.md` (one metaphor, real pack, style-locked keyframes, Arabic type ours).
- Product hero/poster = `../product-hero-fidelity/SKILL.md` (original-pixel paste-back + measured label fidelity; model never invents the pack or Arabic type).

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Visual Direction for Ads** — When to use AI image/video ads, thumbnails, static creative, brand look.
- **Candidates:** generate diverse art/visual candidates differing by silhouette, composition, palette, lighting, camera, pose, and motion language; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** beauty/appeal 25, story clarity 25, character consistency 20, motion readability 15, production feasibility 15.
- **Hard gates:** no crude placeholder as final; character/style locks preserved; anatomy/hands/text checked; safe zones respected.
- **Evidence:** contact sheet, character/style lock comparison, motion strip, mobile-size review, blind pairwise; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** judge art inside the timed sequence with voice, captions, and platform UI; then run the repo final-whole climb before ship/publish.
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
