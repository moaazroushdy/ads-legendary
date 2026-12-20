---
name: cc0-sfx-frame-exact
description: CC0 sound-effects and music-bed library discipline — per-file licence verification ledger, frame-exact placement by measured peak, loudness/ducking contract. Use for every ad/video sound cue so no unverified audio reaches a commercial supplement film.
---

# CC0 SFX Frame-Exact — صوت CC0 على الفريم بالظبط

Original skill written for Moaaz's ads system (2026-12-17, Adoption phase C).
Attribution of ideas: `soundza/soundkit` (CC0 SFX/music beds landing frame-exact in
code-rendered video) and `howseen-ai/claude-motion-design` / `bestagentkits/motion-video-skill`
(SFX placed by measured peak; measurable audio contract), studied via
`awesome-video-skills-study/promo-avatar.md`. No audio files, code, or text copied;
we build and verify our own library. "CC0" in a repo description is a claim to
verify per file, never a blanket clearance.

## Licence ledger (per file, before first commercial use)
```yaml
file: sfx/pop-01.wav
source: url + author + date downloaded
licence: CC0-1.0 (link to licence deed / source page stating it)
verified_by: name, date
commercial_ok: true/false   # false until verified
used_in: [film ids]
```
- No ledger row = not usable in a paid/commercial film. Unverifiable = treat as
  all-rights-reserved and replace it.
- Keep the licence evidence (screenshot/link) with the library, not in chat history.
- Music beds get the same ledger; "royalty-free" without terms is not a licence.

## Frame-exact placement
1. Work in frames at the film's fps (state it: 24/25/30/60). Every cue in the
   storyboard/shot card names its landing frame (see `shot-cards-library`).
2. Place by **measured peak**, not file start: find the transient peak sample,
   offset so the peak lands on the visual event frame (cut, pop, reveal, CTA).
   Tolerance: peak within ±1 frame of the event; beat splices within ±2ms where
   music is cut on a beat.
3. Trim silence heads, fade tails (5–15ms) to avoid clicks; never time-stretch a
   cue to fit — pick a different cue.
4. Loop-seam check for beds: position + level match at loop point, no audible jump.

## Mix contract (measured on final MP4, not the project)
- Speech first: music bed 4–6 dB under speech while voice is present (ducked),
  SFX peaks below voice intelligibility, hook line clean in first 2s.
- Integrated loudness target stated per platform (presenter delivery ≈ -16 LUFS;
  short-form ads ≈ -14 LUFS), true peak ≤ -1 dBTP, no clipping.
- Muted test still passes (captions carry meaning); sound rewards, never rescues.
- Arabic voice gate unchanged: SFX never mask consonants of product names/numbers.

## Library taxonomy (ours)
`ui-pop · whoosh · paper (collage lane) · impact · riser · sparkle · cash/register ·
notification · ambient-room · bed-calm · bed-energy` — each folder keeps only
ledger-verified files; naming `category-name_vN.wav`, mono/stereo and sample rate
normalised on ingest (48kHz), loudness of each cue measured and logged so mixes
are predictable.

## QC checklist
- [ ] Every cue/bed in the film has a verified ledger row (commercial_ok: true)
- [ ] Peaks land within ±1 frame of visual events; beat splices ±2ms
- [ ] Music 4–6 dB under speech; LUFS/true-peak measured on final MP4
- [ ] No clicks, no loop jumps, no cue masking Arabic product name/numbers
- [ ] Ledger updated with film id after publish

## Verdict template
`Audio: [film] | Cues: [n, all ledger-verified ☐] | Peak alignment: PASS/FAIL | LUFS: [ ] dBTP: [ ] | Verdict: SHIP / FIX [cue]`

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **cc0-sfx-frame-exact** — CC0 sound-effects and music-bed library discipline — per-file licence verification ledger, frame-exact placement by measured peak, loudness/ducking contract. Use for every ad/video sound cue so no unverified audio reache
- **Candidates:** generate diverse voice/audio candidates differing by performer/voice, emotion direction, pace, pause map, music/SFX, and mix; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** intelligibility 30, emotion fit 25, dialect/pronunciation 20, rhythm 15, mix/loudness 10.
- **Hard gates:** Egyptian dialect where required; no meaning-changing pronunciation error; gender/character match; no music unless ordered/appropriate.
- **Evidence:** hardest-line audition, transcribe-back, loudness/true-peak, first-3s and closing listen; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** check voice against picture beats, captions, emotion arc, and ending; then run the repo final-whole climb before ship/publish.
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
