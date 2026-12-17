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
