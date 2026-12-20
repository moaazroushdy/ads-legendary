---
name: ai-video-ad-directing
description: Direct AI video ads (UGC + cinematic) — prompting, camera language, character continuity, voice/TTS emotion, music/SFX, editing rhythm, hook-body-proof-CTA structure, QC. Use for any AI-generated ad video.
---

# AI Video Ad Directing — إخراج إعلانات الفيديو بالذكاء الاصطناعي

> Sources: research/ai-video-top10-part2.md (Kavan Cardoza, Dave Clark, GrowUnit Labs,
> Greg Preece/ElevenLabs, Sirio Berati). Verify tool pricing/limits on official pages
> before quoting any price — credits and plans change monthly.

## 0. Golden rules
1. Identity from reference, action from prompt. Never invent face/product from text alone.
2. Storyboard + script before generation; generation is the cheap middle step.
3. One tool per job; hide weak actions (hands, caps, pickups) between cuts.
4. Never publish raw output: edit, grade, caption, label as AI. No fake testimonials.

## 1. Prompt structure (per shot, 60–120 words)
`[Shot size + lens] [Subject + one concrete action] [Setting/time/weather]`
`[One named camera move] [Lighting source/direction] [Style block: palette/grade]`
`[Audio: dialogue in "quotes", SFX, ambience / no music] [Constraints]`
- One action beat + one camera move per clip; abstract verbs ("working") fail.
- Dialects: Veo = full cinematic paragraph + native audio written in; Kling = concise,
  strong motion verb, use negative prompt; Runway = camera instruction first,
  positive phrasing only ("locked-off tripod", never "no shake").

## 2. Camera language (name it like a director)
- Sizes: ECU (product detail) · CU (emotion) · MS (UGC talk) · WS (context) · POV (use).
- Moves: push-in (desire/reveal) · pull-back (context) · tracking (energy) ·
  orbit (product hero) · handheld selfie (UGC trust) · locked-off (proof/demo).
- For exact moves, send a grey 3D/reference clip: "reference = camera path only."
- UGC default: eye-level, slight handheld, product enters frame by second 2.

## 3. Continuity / character consistency
- Lock assets first: character sheet (front/side/back + face CU), product stills,
  empty-background plate, wardrobe/lighting notes — a one-page character bible.
- Derive every scene still from the approved hero still; reuse as avatar "looks."
- Repeat asymmetric details (mole, tattoo side, logo side) in every text prompt.
- Same voice, same grade/LUT, same caption style across all variants.

## 4. Voice / TTS emotion direction
- Write for speech: contractions, short sentences, commas = breath, … = hesitation.
- ElevenLabs v3+ audio tags inline: `[excited] [whispers] [laughs] [sad] [pause]`
  `[sarcastically]` — stack where delivery shifts; use v3-optimized voices only.
- Emotion arc per ad: hook = curious/urgent, body = relatable frustration,
  proof = calm confidence, CTA = warm direct. One emotion per line, not per ad.
- Tags not enough? Record yourself, Voice-Changer copies cadence + emotion.
- Generate VO as one continuous passage; cut picture to voice, not vice versa.

## 5. Music / SFX
- Music under VO at −18 to −24 LUFS relative; duck on every spoken line.
- Diegetic SFX sell realism: spray, cap click, room tone — write into Veo prompt
  or add in edit; silence before the proof reveal = pattern interrupt.
- Beat-cut on music accents for body section; never let music fight the CTA.

## 6. Editing rhythm
- Cut every 1.5–3s in feed ads; new visual information on the word that names it.
- Captions burned in, ≤6 words per card, keyword highlighted; safe zones respected.
- Talking head only where lip-sync is strong; product/hands inserts carry proof.
- End frame holds product + offer ≥1s; loop point matches opening frame if possible.

## 7. Ad structure: Hook → Body → Proof → CTA
- Hook (0–2s): pattern interrupt + named pain/desire + product visible. 3+ variants.
- Body (2–10s): problem → discovery, one idea per shot, spoken like a real person.
- Proof (10–20s): demo/result/before-after shown, not claimed; numbers only if true.
- CTA (last 3s): one action, offer + deadline if real, brand + product hero shot.
- 12s UGC template: talk-open → use close-up → product CU → talk-recommend.

## 8. Tool routing (verify pricing/limits before use)
| Job | First choice | Notes |
|---|---|---|
| Talking UGC avatar / digital twin | HeyGen | Same face across variants; translate + lip-sync |
| Cinematic product/hero shots | Veo | Native audio/dialogue in prompt |
| Portrait image-to-video, hands | Kling | Concise prompt + negative prompt |
| Precise camera/product reveal | Runway | Camera-first prompt, positive phrasing |
| Voice emotion / clone / SFX tags | ElevenLabs | Audio tags; Voice Changer for performance |
| Edit / grade / captions | CapCut / Premiere / DaVinci | Real editor, always |

## 9. QC checklist (all must pass)
- [ ] Face/product identical in every shot; hands, teeth, logo, text clean
- [ ] Lip-sync tight; voice emotion matches line; no robotic pacing
- [ ] Hook readable muted in 2s; captions correct; safe zones clear
- [ ] Claims true, testimonial real or clearly fictional, AI label on
- [ ] Audio: VO clear on phone speaker, music ducked, loudness ~−14 LUFS
- [ ] Correction ledger updated: every failed take → one written DO/DON'T rule

## Source-bank additions (2026-12-14, see ../../SOURCE-BANK.md)
- One scene/beat per generated clip; chain clips by last frame. Dialogue:
  colon, no quotes (Veo official). https://cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice
- Sora API is deprecated/shutting down (reported) — treat Sora prompt dialect
  as legacy; port structures to Veo/Kling/Runway. https://platform.openai.com/docs/guides/video-generation

## 10. Directing system upgrades (2026-12-14 23:11, 20-ad measurement + official docs)
- **AI owns world/volume, humans own identity/voice.** Winners: Telekom full-AI
  world + human edit/sound/grade; Sky real dancers + AI world/previs; Very AI
  versioning inside locked CGI ("AI for volume, not identity"); inDrive Egypt
  live voice + AI puppet/fanous world; BYD Egypt render-locked product.
- **Previs is where directing happens:** test camera moves/timing/lensing in AI
  before shoot/generation (Sky/Framestore, Promise MUSE storyboards). Name an
  AI Supervisor on hybrid jobs; Ford ran an AI review agent that re-rendered
  drift/artefact shots before anyone saw them — automate QC, don't eyeball.
- **Versioning matrix is the deliverable:** Telekom 8 lengths x 3 ratios = 24
  assets from one world; Fresh Step 3x15s one proof each; ixigo 4 films one
  feature each. Plan lengths/ratios before generation, not as cutdowns after.
- **Disclosure is a directing choice:** Telekom/Fresh Step declare AI openly;
  Intermarche/Morrisons sell no-GenAI craft. Either position works; vague
  middle fails. YouTube: realistic AI must be disclosed (official help).
- **Continuity toolkit by model:** Veo Ingredients + Scene Extension; Runway
  last-frame chaining + timestamp beats; Luma frame0/frame1 + Modify tiers
  (preserve performance, restyle world); Kling Motion Brush + Static Brush
  against drift; Firefly structured shot controls beside prompt.
- **Sound-first Egypt rule:** anthem/song films (Orange 334.4M, Banque Misr
  268M, Vodafone 169.9M reported views, paid+organic) prove voice/dialect/
  lip-sync is the gate, picture second. Lock dialect VO before picture;
  dubbing without lip resync (ElevenLabs) needs a lip-sync pass (LatentSync/
  HeyGen Precision) when the speaking face is visible.
- **Prop-lock > face-lock** when budget is thin (SAFE Egypt tomato across
  formats); **rewind-replay** (Allianz Egypt) and **self-vs-AI-self**
  (ixigo) are native AI structures: same locked scene, one variable changed.
- **Frame-0 poster test:** if the beat doesn't read as a static poster
  (SAIB one-numeral OOH), motion won't save it.
- **QC by dimensions (VBench):** subject consistency, background consistency,
  temporal flicker, motion smoothness, dynamic degree, prompt consistency —
  scored separately per clip; credit budget per shot (Runway reported
  12 credits/s Gen-4.5; BYD Egypt 47 takes/50s practitioner-reported).

## 11. Directing upgrades (2026-12-15 12:11, 20-ad measure + official docs)
- **AI in exactly one seat:** previs-only (OpenAI SB: Sora previs, human
  animation final), volume/versioning only (Almarai 25->1,200+), world/
  impossible only (NBE/Jirian/B-Laban live comedy + AI effects), deliberate
  chaos with no continuity to break (Kalshi), or declared refusal on old
  identity (Aerie/Anthropic). Losers: remake of a beloved icon
  (Coca-Cola 2025, Toys"R"Us), generated human face in an emotional beat
  (McDonald's NL pulled in 3 days, Guess/Vogue), missing visible craft in
  a craft-selling brand (Valentino bag vs Vans film).
- **Beloved-icon gate:** AI remake of an emotionally loved asset is banned
  by default; exception needs shot-by-shot continuity audit (Coca-Cola
  truck same in only 2/11 shots, reported) + social-sentiment pre-test
  beside emotional testing (System1 5.9 stars vs 89% negative comments —
  the two tests can disagree; believe both, ship neither blind).
- **Performance is directed, not prompted:** Act-Two (film actor waist-up,
  face+hands visible frame 1, start pose = character still); Aleph 2.0
  fix-pass on real footage; Luma Modify tiers. Generated face = last resort.
- **Multi-shot native:** Kling 3.0 Elements + per-character voice,
  Seedance cut list in one prompt, Pika Pikaframes keyframes, Hailuo
  bracket camera vocabulary (<=3 combined), Higgsfield optics as settings.
  Vendor claims: test identity drift on your own character before client use.
- **Identity governance before generation (H&M standard):** written
  consent, model owns twin, pay per use, withdrawal right, visible label.
  Egypt rule: resurrecting deceased icons (Soad Hosny, Umm Kulthum) without
  documented heir rights = legal/taste risk logged in Gate 31.
- **Brand-lock != character-lock:** Svedka locked the robot, brand match
  7% vs 63% norm (iSpot reported). 3-second "whose ad is this?" test on
  every AI version before publish.
- **Price-of-product rule for AI UGC:** reported benchmarks: AI wins/
  ties clicks under ~$100, conversion trust drops above (8% >$100, 14%
  >$500, one benchmark; Taboola 500M+ impressions: AI CTR 0.76% vs 0.65%
  raw, tie after strict controls; winner = AI that does not look AI).
  Expensive product -> real human face/voice in front, AI behind.
- **Effort is not a QC metric:** 70K clips (Coca-Cola) and 7 weeks/
  thousands of takes (McDonald's) still failed. Gate measures output
  (continuity, brand match, sentiment), never inputs; every cost claim
  names exclusions (Kalshi ~$2K excludes director fee + airtime).
- **Keep-rate budgeting:** plan ~4% keep rate (Kalshi 300-400 -> 15,
  reported); draft cheap/local (Wan2.2 Apache-2.0, LTX-2, ComfyUI,
  Luma Draft Mode), spend API credits on hero shots only; upscale by
  defect (Topaz Proteus/Iris/Gaia), lip-sync repair (MuseTalk/sync.)
  instead of regenerating.
- **Provenance deliverable:** C2PA Content Credentials through export;
  TikTok Shop: label AI, never alter product size/color/features —
  supplement pack on screen = real pack, natural size.

## 12. Directing upgrades (2026-12-16 01:11, 20-ad measure + Kantar/System1)
- **Seamless or declared, never almost-real (Kantar, hundreds of ads):**
  seamless GenAI >40% top-tier branded cut-through; obvious/distracting
  AI worse; emotion stronger but net positivity LOWER. QC question is not
  "does it look AI?" but "does the tell steal the brand moment?"
- **Brand at the emotional peak:** Kantar Liquid Death case — brand early,
  absent during peak-engagement scenes = bottom-25% memorability. Put
  pack/mascot/sonic inside the peak beat, not only bookends.
- **Curated vs uncurated reconciles System1 vs Kantar:** 18 curated AI ads
  3.4 stars vs 2.3 norm (small/biased) vs hundreds uncurated lower
  branding. Craft selection is the variable; volume generation without
  selection/QC is the failure mode.
- **AI-as-subject fatigue:** Super Bowl LX 15/66 AI ads, bottom-third
  likeability, "WTF" top descriptor; Anthropic Super Clio + bottom-3%
  likeability. Industry applause is not audience evidence.
- **Vendor-exit is a directing deliverable:** Sora discontinued
  2026-04-26 (official page). Archive model-agnostic: reference sheets,
  ingredient images, prompts per shot, seeds/settings, VO masters, edit
  project — any film must be re-shootable on another model in one day.
- **Consent standard for likeness:** attestation + owner controls who
  uses the character + revoke anytime + owner sees drafts (OpenAI
  characters model; H&M twin terms). Egypt deceased-icon resurrection
  needs documented heir rights before generation, not after backlash.
- **Mascot = actor with a reference sheet:** LikeCard Monster (reported
  68.2M views, 64 takes/76 stills one day): official sheet locked first,
  anatomy checklist per take (4 fingers, leg length, fur material).
- **Cultural mediator role (Egypt):** HVIM study (NBE/Pepsi cases):
  named human signs off landmarks, food, dress, dialect, religious/
  seasonal cues and corrects model bias — a credit line, not a prompt.
- **Endpoint-first directing:** FramePack anti-drifting = lock final
  frame/pose, generate toward it; VACE compose reference+mask+edit in
  one pass; SkyReels diffusion-forcing for long takes with artifact
  budget per 10s. Long != free: drift QC every section.
- **Licence chain per shot:** code licence != weights licence != detector
  licence (LivePortrait InsightFace non-commercial; FramePack Hunyuan
  weights; SkyReels community licence; Firefly partner models outside
  Adobe indemnity). Log all four before client work.
- **Camera-control QC (WorldScore):** test the exact move (orbit/push/
  reveal) for 3D/photometric consistency on your scene; demo reels
  overstate controllability.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **ai-video-ad-directing** — Direct AI video ads UGC + cinematic — prompting, camera language, character continuity, voice/TTS emotion, music/SFX, editing rhythm, hook-body-proof-CTA structure, QC. Use for any AI-generated ad video.
- **Candidates:** generate diverse edit/transition candidates differing by cut point, motion direction, sound bridge, rhythm, and information reveal; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** comprehension 25, retention/state change 25, continuity 20, emotion 15, technical cleanliness 15.
- **Hard gates:** no still/dead gap beyond format limit; cuts on meaning/beat; no confusing camera chaos; captions/audio stay synced.
- **Evidence:** frame strip around cuts, motion QA, loudness/sync checks, muted and sound-on review; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** watch the full sequence for rhythm, fatigue, and payoff timing; then run the repo final-whole climb before ship/publish.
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
