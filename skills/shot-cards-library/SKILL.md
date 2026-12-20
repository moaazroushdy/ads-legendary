---
name: shot-cards-library
description: Original shot-recipe card system for ad storyboards — card schema, seed families, Arabic-safe framing, variety/history audit across films, and a carry check at beat boundaries. Use when planning shots for any promo/ad so framing, camera, ease, and SFX are chosen from tested recipes instead of invented per film.
---

# Shot-Cards Library — مكتبة كروت اللقطات

Original skill written for Moaaz's ads system (2026-12-17, Adoption phase C).
Attribution of ideas: `kingselyjoe/video-shotcraft-dsh` (shot-recipe cards distilled
frame-by-frame, 2.5D camera, beat cuts, SFX taxonomy), `tugrawork-creator/saas-motion-kit`
(variety audit + cross-film history ledger — ideas only, licence unclear), and
`feitangyuan/onetake` (carry across beat boundaries — **PolyForm Noncommercial:
ideas/reimplementation only, no code, no commercial use of their material**), studied
via `awesome-video-skills-study/promo-avatar.md`. The cards below are written from
scratch for our pipeline; no card text, templates, or assets copied. If a code
renderer (e.g. Remotion) is used, verify its company licence at our scale first.

## Card schema (one card = one reusable shot recipe)
```yaml
id: SHOT-###            # stable, never reused
name: short-slug
job: hook|mechanism|proof|offer|cta|transition
framing: subject size, lens feel, angle, headroom, safe-zone notes (9:16 first)
camera: move + direction + speed curve (named ease, duration in frames @fps)
action: what changes on screen, beat by beat
type: where Arabic/English type sits, max words, entry/exit
sound: SFX/music cue + exact frame it lands (see cc0-sfx-frame-exact)
carry_in: element inherited from previous shot
carry_out: element handed to next shot
avoid: known failure modes (warped label, type under UI, uncanny hands)
evidence: films used in + measured result (retention/CTR) or "untested"
```

## Seed families (write full cards before first use; grow from measured wins)
- **Hook:** end-state first frame · problem close-up · hands already using product ·
  before/after split held · question card with product in frame.
- **Mechanism:** hands demonstrate one step · layer peel revealing inside ·
  ingredient/parts assemble · scale comparison vs hand/coin (natural size proof).
- **Proof:** real pack label readable hold · real document/screen capture ·
  counter/number build from approved fact list only · routine calendar marks.
- **Offer:** pack + price card (approved price only) · bundle line-up ·
  delivery/WhatsApp step shown, not just said.
- **CTA/end:** pack + promise + one verb held 1s · logo asset end frame ·
  comment-trigger question card (natural Egyptian Arabic).
- **Transitions:** shared-shape match cut · paper peel · push-through ·
  colour-field wipe in brand colour · horizon match.

## Arabic-safe framing (every card)
- Critical subject/type inside safe box (x120–888, y288–1248 on 1080×1920);
  captions y990–1240; nothing critical bottom-third or right rail.
- Leave a quiet text zone in the composition; type never fights the product label.
- RTL reading direction: reveal order and camera moves respect right-to-left scan
  for Arabic-first cuts; mirror the card, don't just translate the words.

## Variety + history audit (anti-repetition)
- Keep a ledger: film | date | card IDs | transitions | eases | theme/palette.
- Rule: no identical transition+ease pairing in consecutive films; no card reused
  as hook more than twice in the last 10 films without a measured reason.
- Borrow grammar, never assets: a reference film may inspire a card; its footage,
  music, voice, and people are never reused. Credit the reference in the card.

## Carry check (beat boundaries)
At every cut, name what visibly survives: shape, colour, layer, sound, or motion
direction. Score each boundary carry/no-carry on the storyboard; a film with
mostly no-carry boundaries reads as slides, not a story — rework transitions
before render, not after. (Our own check, inspired by the onetake idea above.)

## QC checklist
- [ ] Every shot in the storyboard cites a card ID (or a new card is written first)
- [ ] Cards carry Arabic-safe framing + quiet text zone; label never warped
- [ ] History ledger checked: no stale transition/ease/hook repetition
- [ ] Carry named at every beat boundary
- [ ] SFX cues have exact frames + licence status
- [ ] Evidence field updated after publish with measured result

## Verdict template
`Storyboard: [film] | Cards: [IDs] | Carry boundaries: [n/m] | Variety audit: PASS/FAIL | Arabic-safe: ☐ | Verdict: RENDER / REWORK [shot]`

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **shot-cards-library** — Original shot-recipe card system for ad storyboards — card schema, seed families, Arabic-safe framing, variety/history audit across films, and a carry check at beat boundaries. Use when planning shots for any promo/ad so
- **Candidates:** generate diverse story/script candidates differing by premise, conflict, escalation, reveal order, emotion arc, and ending; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** hook/promise 20, retention architecture 25, emotional payoff 25, clarity 15, share/save trigger 15.
- **Hard gates:** one promise; payoff earned; no invented facts/quotes; seed fit; ending resolves or loops intentionally.
- **Evidence:** beat sheet, timed read, retention-risk map, emotion arc, blind pairwise finalists; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** judge the complete timed artifact, not the outline alone; then run the repo final-whole climb before ship/publish.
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
