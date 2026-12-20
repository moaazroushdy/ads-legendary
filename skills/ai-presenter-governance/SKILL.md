---
name: ai-presenter-governance
description: Governed AI presenter / avatar lane for ads and explainers — provider-neutral adapter (HeyGen-class providers), consent and labelling, cost quote + pilot + retry cap, stage-lock evidence, and a hard Egyptian-Arabic voice + lip-sync test before any paid render. Use whenever a synthetic presenter, digital twin, voice clone, or auto-dub is proposed.
---

# AI Presenter Governance — مقدّم ذكاء اصطناعي بحوكمة

Original skill written for Moaaz's ads system (2026-12-17, Adoption phase C).
Attribution of ideas: `cclank/lanshu-create-ai-presenter-video` (provider-neutral
presenter governance, approvals, pilot, stage-lock) and `heygen-com/skills`
(official HeyGen avatar/video/translate adapter shape), studied via
`awesome-video-skills-study/promo-avatar.md`. No code or text copied from either.
Provider terms, pricing, and API behaviour must be re-verified live before use;
nothing here assumes a paid account exists.

## Non-negotiables (veto, not preference)
1. **Consent first.** A presenter's face/voice is used only with documented rights:
   identity of the person, adult status, written consent for likeness + voice clone
   + commercial use + territory/duration, and the exact source photo/recording approved.
   No consent record = no generation, even for a "test".
2. **Labelled, never impersonating.** The synthetic presenter is disclosed as AI where
   the platform requires it and never presented as a real doctor, pharmacist, customer,
   or testimonial. For supplements this is absolute: no AI person endorses efficacy.
3. **Arabic hard gate.** Egyptian pronunciation + lip-sync + on-screen Arabic typography
   (`arabic-ai-voice-pronunciation`, `egyptian-golden-announcer-voice`,
   `arabic-video-typography`, `platform-text-safe-zones`) veto the video regardless of
   visual quality. Fusha dubbing is not Egyptian dialect.
4. **Cost before render.** No paid call without a written quote, a capped pilot, and a
   retry cap (see `ad-compliance-cost-gates`). Auto-dub/translate of supplement claims
   is forbidden without re-running the full claim + Arabic gates on the dubbed script.

## Provider adapter contract (provider-neutral)
Keep the pipeline ours; the provider is a replaceable adapter behind this contract:
- Inputs: approved script (locked text), approved presenter asset ID, voice ID,
  aspect (9:16 / 4:5 / 16:9), captions on/off, background plate, delivery spec.
- Outputs: rendered MP4, SRT/word timings if offered, actual charged cost, job ID,
  provider + model/version string, seed/settings if exposed.
- A persistent `AVATAR.md` record per presenter: consent reference, asset hashes,
  voice ID, approved use cases, expiry/review date, pilot verdict. Never store raw
  credentials in it; API keys live in the secure credential flow only.
- Billing route stated before use (e.g. API-key billing vs subscription/MCP billing
  can differ) — record which route a job used and its unit price.

## Two routes — pick one, state it
- **Presenter route:** synthetic person delivers the locked script to camera.
  Use for trust/explainer formats only after the Arabic test below passes.
- **Styled-explainer route:** no synthetic person; voice + designed visuals/captions.
  Default route when consent, cost, or Arabic lip-sync is unproven. A missing avatar
  never blocks shipping the explainer version.

## Stage-lock state machine
Each stage locks with evidence before the next starts; unlocking a stage invalidates
downstream evidence and is logged with a reason.
`CONSENT → SCRIPT-LOCK (claims + Arabic) → QUOTE → PILOT → ARABIC-TEST → FULL RENDER → QC → PUBLISH`
Evidence table per job: stage | artefact/link | approver | date | cost so far.
Human approval is required at CONSENT, QUOTE, and PUBLISH. Paid/AI steps are never
auto-approved by a model.

## Egyptian-Arabic voice + lip-sync test (pilot gate)
Run on the cheapest pilot (shortest duration / lowest resolution the provider allows):
1. Script = hardest lines first: product names (Mepapple / Mepatendo as spoken),
   numbers/prices spoken separated, one emphasis word per sentence, dialect words
   a fusha voice would flatten.
2. Transcribe the pilot audio back; diff against locked script word by word.
   Any garbled product name, wrong number, or dialect break = FAIL.
3. Lip-sync check frame by frame on bilabial/plosive sounds (ب، م، پ) and on pauses:
   mouth must close on ب/م and rest during pauses; drift > ~2 frames at 30fps = FAIL.
4. Captions: verbatim locked script, shaped RTL, inside safe zones, readable at 168px.
5. Delivery audio: loudness-normalised (target ≈ -16 LUFS integrated for presenter
   delivery unless platform spec says otherwise), no clipping, music ducked under speech.
Pilot FAIL → styled-explainer route or a different provider; do not "fix in captions"
a broken voice. Pilot PASS is per provider + voice + language, not transferable.

## Cost discipline
- Quote = unit price × duration × variants + expected retries, stated before the pilot.
- Retry cap written in advance (default: 2 paid retries per job); hitting the cap stops
  the job and returns to SCRIPT-LOCK or route change — never silent re-rolls.
- Log actual vs quoted cost per job; variance >20% pauses the lane for re-quote.

## QC checklist
- [ ] Consent record + adult + commercial scope on file; `AVATAR.md` current
- [ ] AI disclosure planned; no doctor/customer impersonation; claims from approved fact list only
- [ ] Script locked; Arabic pilot passed (transcribe-back + lip-sync) for this provider/voice
- [ ] Quote, pilot cost, retry cap approved by a human before paid render
- [ ] Captions verbatim RTL in safe zones; loudness/clipping checked on final MP4
- [ ] Evidence table complete; actual cost logged

## Verdict template
`Presenter job: [name] | Route: presenter/explainer | Provider: [ ] | Consent: ☐ | Arabic pilot: PASS/FAIL | Quote: [ ] Actual: [ ] Retries: [n/cap] | Verdict: RENDER / EXPLAINER-ROUTE / STOP`

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **ai-presenter-governance** — Governed AI presenter / avatar lane for ads and explainers — provider-neutral adapter HeyGen-class providers, consent and labelling, cost quote + pilot + retry cap, stage-lock evidence, and a hard Egyptian-Arabic voice +
- **Candidates:** generate diverse text/script candidates differing by angle, wording, structure, rhythm, typography, and call to action; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** clarity 30, audience fit 25, retention/persuasion 20, correctness 15, readability/safe-zone fit 10.
- **Hard gates:** correct Arabic shaping/RTL; selective tashkeel only; no broken glyphs; claims truthful; text inside safe zones.
- **Evidence:** rendered-frame glyph check, read-aloud/transcribe-back where spoken, safe-zone overlay, blind pairwise; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** check words with visuals, voice, timing, and platform overlays together; then run the repo final-whole climb before ship/publish.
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
