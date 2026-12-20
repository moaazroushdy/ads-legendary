# Shortform Clipping & Repurposing
Reference: zhouxiaoka/autoclip (MIT, 24,144★) — ideas adapted in own words. See ../../SOURCES.md.

## When to use
- Long video, podcast, live, webinar, or interview exists and short-form output is needed fast.
- One strong long asset should feed Shorts/Reels/TikTok for a week instead of one post.
- Testing angles cheaply: clips that win organically become paid ad creative (paid-media-ops).
- NOT for content you don't own or have licensed — rights check comes before clipping, always.

## Workflow
1. **Ingest + transcribe:** full transcript with timestamps; mark topic shifts and story beats.
2. **Score candidates:** hook strength (first 2s), emotion peak, standalone clarity (works with zero context), payoff completeness.
3. **Cut tight:** start at the tension, not the setup; end on the payoff or an open loop into comments.
4. **Reframe 9:16:** face-track crop, speaker centred, no critical content in bottom-third/right-rail UI zones.
5. **Captions burned in:** word-timed, ≤6 words per card, readable muted at arm's length.
6. **Package:** hook text on frame 0, title = search phrase a viewer would type, no hook/title duplication.
7. **Publish native per platform,** then read retention: winners get sequels, remixes, and ad spend.

## Rules
- A clip must stand alone: if it needs "as I said earlier", it isn't a clip yet.
- Frame 0 is the thumbnail: face + tension + hook text readable <1s (ad-qc-gates gate 1).
- One idea per clip; two ideas = two clips, double the output.
- Keep the speaker's real words and meaning — cutting must never reverse what they said.
- Captions are not optional: most short-form starts muted.
- Length follows payoff: 15–45s typical; pad nothing, but never amputate the payoff for a round number.
- Log every clip (source timestamp, angle, hook, result) so winners are findable and repeatable.

## Templates / prompts
- Candidate score: `Hook 0–3 + Emotion 0–3 + Standalone 0–3 + Payoff 0–3 → clip ≥9, maybe 7–8, skip ≤6`
- Mining prompt: "From this transcript, list moments where a stranger would stop scrolling: surprising claim, conflict, confession, number, story turn. Quote exact lines with timestamps; invent nothing."
- Hook text frame: `[Number/contrast] + [specific tension]` — e.g. "3 mistakes killing your clinic's bookings"
- Title frame: `[Search phrase]: [curiosity gap]` — searchable first, clever second.

## QC checklist
- [ ] Rights confirmed: own or licensed content, speaker consent where required
- [ ] Frame 0 readable at 168px; hook text ≠ title text
- [ ] Captions accurate, word-timed, safe-zone clear on all platforms
- [ ] Standalone test: a stranger gets it with no prior context
- [ ] Source timestamp + angle logged; winner/loser verdict recorded after publish

## Ethics / ToS guardrails
- Own/licensed content only; clipping others' work needs permission or a valid licence — credit alone is not a licence.
- No deceptive edits: no spliced sentences, fake reactions, or out-of-context quotes that change meaning.
- Follow each platform's reused-content and disclosure rules; label AI-generated/altered media where required.
- autoclip is MIT: ideas/tooling patterns may be adopted with attribution; keep licence notices if code is reused.

## Sources / attribution
- zhouxiaoka/autoclip (MIT, 24,144★ at 2026-12-14 audit): long-to-short clipping workflow ideas.
- Packaging rules align with viral-thumbnails + ad-qc-gates in this repo. Full audit: ../../SOURCES.md.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Shortform Clipping & Repurposing** — Shortform Clipping & Repurposing Reference: zhouxiaoka/autoclip MIT, 24,144★ — ideas adapted in own words. See ../../SOURCES.md.
- **Candidates:** generate diverse design candidates differing by concept, hierarchy, layout, type/colour, density, component states, and motion; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** task comprehension 25, hierarchy 20, usability 20, trust/action 15, aesthetics/signature 10, RTL/accessibility 10.
- **Hard gates:** console clean; no overflow; contrast/focus/targets pass; all states designed; Arabic/RTL intact.
- **Evidence:** same-content mobile/desktop screenshots, task flow, deterministic checks, blind pairwise finalists; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the whole flow in the real browser/device sizes, including empty/error/loading states; then run the repo final-whole climb before ship/publish.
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
