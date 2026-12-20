---
name: frame-pinned-review-desk
description: Frame-pinned review workflow — every note pinned to an exact frame/timecode with severity and owner, builder-never-judge critic pass on the real render, resolution states, and re-check of only the fixed pins. Use for reviewing any ad/video cut instead of vague timestamp comments.
---

# Frame-Pinned Review Desk — مكتب مراجعة على الفريم

Original skill written for Moaaz's ads system (2026-12-17, Adoption phase C).
Attribution of ideas: `iamredmh/rushes` (local frame-pinned review desk),
`talsiach/take-one` (frame-pinned review room feeding the next take, fresh-eyes
honest score), and `echris6/motion-video-kit` (builder ≠ judge gauntlet with a
ledger — judged on the real render), studied via
`awesome-video-skills-study/promo-avatar.md`. No code or text copied; schema and
workflow below are ours and tool-agnostic (works in a spreadsheet, JSON, or a
local review page).

## Principle
"Fix the middle part" is not a note. A note is a pin: exact frame, exact defect,
exact fix, exact owner. Review happens on the rendered MP4 (phone size, muted
first), never on the plan, script, or preview alone.

## Pin schema
```yaml
pin_id: REV-###
film: id + version (v1, v2, …) + fps
frame: 1234            # and timecode derived from fps
shot_card: SHOT-###    # if storyboarded (shot-cards-library)
category: hook|arabic-text|arabic-voice|label-fidelity|safe-zone|audio|claim|cost|motion|other
severity: veto|major|minor   # veto = Arabic garble, wrong claim, warped label, unlicensed asset
note: what is wrong, observable in this frame
fix: the specific change requested
owner: builder name
status: open|fixed|verified|wontfix(reason)
evidence: before/after frame grabs for veto+major pins
```

## Workflow
1. **Fresh-eyes pass:** reviewer who did not build the cut watches muted, then
   with sound, phone in hand. First pass = pins only, no fixing during review.
2. **Score honestly:** reviewer states a plain score/verdict (e.g. 7/10) with the
   single biggest defect named. Inflated scores are a process failure.
3. **Fix by pin:** builder fixes pins, not vibes; each fix bumps the version and
   attaches after-frame evidence. Veto pins block publish until verified closed.
4. **Re-check narrowly:** reviewer verifies fixed pins at their frames; if a fix
   touched hook/offer/Arabic, re-run the affected `ad-qc-gates` gates in full.
5. **Ledger:** pins, versions, scores, and verdicts kept per film so recurring
   defects become new gate rules instead of repeated surprises.

## Standing pin checks (every review)
- Frame 0 readable muted at 168px; hook ≤7 words; safe zones respected.
- Arabic: shaping/ligatures, word order, caption verbatim vs locked script,
  voice transcribe-back spot-check on product name + numbers.
- Label fidelity (product-hero-fidelity heatmap attached where relevant).
- Carry at beat boundaries; no frozen/still frames that read as a stall;
  no one-frame flashes/pops unintended; loop seam clean if looping.
- Audio: peaks on visual events, music ducked, loudness measured on final file.
- Claims/cost: every number sourced (ad-compliance-cost-gates), AI labelled.

## QC checklist
- [ ] Reviewer ≠ builder; reviewed the rendered MP4, muted first
- [ ] Every note is a pin (frame + category + severity + fix + owner)
- [ ] All veto pins verified closed with before/after evidence
- [ ] Honest score + biggest defect stated
- [ ] Ledger updated; recurring defect promoted to a gate rule

## Verdict template
`Review: [film vN] | Reviewer: [ ] | Score: [x/10] | Pins: veto [n] major [n] minor [n] open [n] | Verdict: SHIP / FIX pins [ids] / REWORK`

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **frame-pinned-review-desk** — Frame-pinned review workflow — every note pinned to an exact frame/timecode with severity and owner, builder-never-judge critic pass on the real render, resolution states, and re-check of only the fixed pins. Use for rev
- **Candidates:** generate diverse production/QC candidates differing by workflow, check order, evidence capture, threshold, and repair lever; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** defect detection 35, false-alarm control 20, speed/cost 15, evidence quality 15, learning value 15.
- **Hard gates:** hard gates cannot be averaged away; no fake scores; calibrated probability only; final artifact verified in real environment.
- **Evidence:** frame/evidence strip, gate ledger, before/after metrics, calibration log; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the shipped/published whole and feed measured outcomes into the next climb; then run the repo final-whole climb before ship/publish.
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
