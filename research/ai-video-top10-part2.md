# AI Video Creators / Experts — Part 2 (Next Tier) — ads-legendary

> Researched 2026-12-14 via web search. Part 1 file was not present on disk at research time,
> so this part deliberately avoids the typical first-5 list (general AI-news / tool-roundup
> channels) and picks the next tier: **UGC ad creators, AI filmmaking teachers, and
> voice/TTS emotion experts**. If Part 1 later names any of these five, de-duplicate there.
> Honesty rule: only titles/URLs returned verbatim by search are listed. Where a direct
> YouTube video URL was not returned, the verified source/profile page is linked instead
> and the count says so. No invented channel URLs, view counts are as reported by sources.

## 1. Kavan Cardoza — "Kavan the Kid" (AI filmmaking teacher / director)
- Channel evidence: handle `@kavanthekid` (44–45 videos, ~1.7M subs, ~57M views, Dec 2026 per vidIQ/TubeGrade)
  - https://vidiq.com/youtube-stats/channel/@kavanthekid/videos/
  - https://www.tubegrade.com/@kavanthekid
  - Profile: https://theailiveshow.com/creators/kavan-the-kid/
- Role: Instructor, *Advanced AI Filmmaking 2.0* at Curious Refuge; LA filmmaker, ~15 yrs music videos/commercials; co-founded AI studio Phantom X (2025).
- Best videos (verified titles; 2 with verbatim embed URLs, rest title-only from vidIQ listing):
  1. "The Chronicles of Bone - Prologue Five: The King of the Seas" — most-viewed in vidIQ sample, 7,787,004 views (Mar 6, 2026). No direct URL returned.
  2. "The Chronicles of Bone - Chapter Six: The Ghost of the Dawn Spawn" — 5,072,205 views (Oct 6, 2026). No direct URL returned.
  3. "The Chronicles of Bone," Chapter One: A Vengeful Fairy — https://www.youtube.com/embed/y7gIoHq-YDo
  4. "Echo Hunter: A Memory Too Far" — https://www.youtube.com/embed/7feeEOWYkv4
- Tips extracted:
  - **Continuity first, physically:** builds/buys real masks & costumes, photographs himself wearing them, feeds the photo in as the starting reference — AI works from a real object under real light, not a description. Then tags/iterates (Nano Banana via Freepik) until the character locks.
  - **Directing order is old-fashioned:** script → storyboards → blocking → generation → normal post (Premiere cut, DaVinci grade, After Effects/Blender VFX). "AI is basically the set… you still need storyboards, blocking, continuity, editing rhythm."
  - **Write the whole arc before generating:** five seasons of beats written before episode one shipped — prevents continuity drift and dead-end prompts.
  - **Ad transfer:** lock hero/product identity with a real photo reference first; storyboard every beat; grade/edit like a real commercial — never publish raw output.

## 2. Dave Clark (David Clark) — AI advertising director / teacher
- Channel/presence evidence (no personal YouTube channel URL verified in search — honest count: 0):
  - Course: https://curiousrefuge.com/ai-advertising
  - Interview: https://curiousrefuge.com/blog/a-30-second-ai-commercial-won-500k
  - Podcast ep.: https://curiousrefuge.com/blog//how-ai-changed-advertising-forever
- Role: Co-founder/CCO at Promise; UTA-repped writer/director, commercially repped for advertising (HP, Intel, Google, Snapchat, Cîroc, Pepsi, Lobos Tequila per sources); teaches *AI Advertising* at Curious Refuge; spec ads shown on course page.
- Best works (verified titles; 0 direct video URLs returned):
  1. 30-second AI commercial that won $500K (Grok Super Bowl ad context in other listings) — production "only took a few hours… about two hours building the core idea and generating," rest refining storytelling/pacing.
  2. "NinjaPunk" (AI sci-fi short, per creatorscommunity listing). Title-only.
  3. "Borrowing Time" / "Dismal Swamp" (viral AI shorts / sizzle, per podcast summary). Title-only.
- Tips extracted:
  - **Emotional arc > visuals:** "The biggest mistake people make is focusing too much on visuals and not enough on the emotional arc." Ask first: What do you want to say? What emotional journey? What makes your story different?
  - **Speed comes from ad experience, not the tool:** years of advertising judgment let him decide fast; generation was the cheap part, pacing/story refinement was the work.
  - **Art-direct, don't prompt-and-pray:** in advertising you must art-direct and fine-tune commercial work, graphic design and pitch decks — random prompts don't survive brand review.
  - **Ad structure:** concept → art direction/curation → storyboard/pitch → generation → animation/VFX → edit for pacing. Portfolio of spec ads publicly shared = client acquisition.

## 3. GrowUnit Labs — AI UGC ad creator (channel; individual presenter not named in sources)
- Channel/presence evidence:
  - Walkthrough: https://growunit.net/ai-ugc-video-workflow
  - Independent breakdown: https://soloadlab.com/playbooks/four-scene-ai-ugc-ad-heygen-veo/
- Best video (verified: 1 title, no direct YouTube URL returned):
  1. "How to Make AI UGC Ads for Under $3 (Full Workflow)" (Nov 2, 2026) — 12-second vertical ad for invented perfume brand VELA; written version "How to Create AI UGC Ads from a Product Photo."
- Tips extracted (the most directly copyable UGC workflow found):
  - **Never ask one tool to do everything:** person only talks in first + last scenes (HeyGen); middle scenes are hands/product only (silent Veo clips) — no lip-sync needed, awkward actions (pick up bottle, remove cap) happen between cuts.
  - **4 scenes / ~12s structure:** talking opening (product on table) → product-in-use close shot → product close-up → talking recommendation (product in hand). Five files: 2 HeyGen talking + 2 Veo product + 1 voiceover.
  - **Continuity via stills first:** write 4 scenes before generating; build empty scene, save background without person; make one 4K source portrait; derive the other three stills from the approved portrait; add held-product still as a second "look" of same avatar in HeyGen.
  - **Voice continuity:** same ElevenLabs voice in HeyGen and for middle-scene VO, generated as one continuous passage; "More Expressive Motion" off for realism.
  - **Honest costing:** ~$1.33 accepted assets, ~$2.78 with tests/retries (their credit math) — budget retries, call it "a creative to test, not proof it will sell."

## 4. Greg Preece — voice/TTS emotion direction (ElevenLabs v3)
- Presence evidence: https://gregpreece.com/articles/11-labs-tutorial-elevenlabs-v3
  (article says "Prefer to watch? Here's the video" — direct video URL not returned; honest count: 1 tutorial, 0 verified video URLs, channel not verified.)
- Best work (verified title):
  1. "11 Labs Tutorial: How I Use ElevenLabs V3 for Ultra-Realistic Voices" (updated 29 Sep 2026).
- Tips extracted:
  - **Direct emotion inline with audio tags:** `[laughs]`, `[whispers]`, `[sad]`, `[excited]`, `[sarcastically]`, `[angry]`, `[pause]` — bracketed words are performance cues, not spoken; stack tags where delivery shifts.
  - **Pick v3-optimized voices:** filter the voice library for voices that can handle dynamic inflection; a flat voice + tags still sounds flat.
  - **Multi-speaker dialogue in one generation** + inline SFX tags (e.g. `[thunder]`, `[door creak]`) — fewer seams than stitching separate takes.
  - **Script like a director:** short sentences punch, commas = micro-breaths, ellipses = hesitation; break sentences where you want breath/emphasis; test on phone + headphones.
  - **Voice Changer as performance capture** (ElevenLabs guidance): record the line yourself, let the AI voice copy your cadence/timing/emotion when tags aren't enough. Tutorial: https://www.youtube.com/watch?v=eKSVnRvBTXc (ElevenLabs' own, returned in search).

## 5. Sirio Berati — prompting systems / camera control / editing rhythm
- Presence evidence:
  - Repo: https://github.com/sirioberati/YouTube-AI-Motion-Graphics.git (as printed in source)
  - Breakdowns: https://www.500xengineer.com/blog/claude-explainer-boards/ · https://pixeldojo.ai/guides/seedance-2-5-camera-control-guide
- Best videos (verified titles; 1 with verbatim URL):
  1. "Create INSANE AI Text Animations from One Prompt (FREE & No VFX Software)" — https://www.youtube.com/watch?v=hqor6qax5ZU
  2. "How to Make YouTube Explainer Videos With Claude (Not Higgsfield)" (Oct 27, 2026) — title-only, no URL returned.
- Tips extracted:
  - **Prompt formula, every time:** subject → scene → motion → aesthetic control (camera angle, light, lens, framing) → stylization; use a chat model as prompt engineer to generate variations from the fixed formula.
  - **Camera control by reference, not adjectives:** send a grey 3D clip of the exact move (137 moves built in three.js); prompt states the clip is only for camera path/framing/timing, words define people/place/look, move written in numbers.
  - **System > clever prompt:** visual language + numeric layout rules + reusable boards/templates + correction ledger (every correction becomes a DO/DON'T rule checked each frame) + verified render pipeline.
  - **Editing rhythm from the transcript clock:** transcribe word-by-word, sync every visual to the word that names it, nothing sits still >5s; one scene per sentence; hook approved before production; QA pass/fail before final export.
  - **Ad transfer:** correction ledger = brand QC checklist; template boards = reusable ad scenes; transcript-synced cuts = caption/beat-locked editing.

## Cross-cutting synthesis (for the skill)
1. Identity from reference images/photos, action from prompt — never both from text alone.
2. One tool per job: avatar talk (HeyGen), product motion (Veo/Kling/Runway), voice emotion (ElevenLabs tags), edit/grade in a real editor.
3. Story/emotional arc and storyboard before generation; generation is the cheap middle step.
4. Hide AI's weak points between cuts (hands, caps, pickups); talk only where lip-sync is strong.
5. Direct voice like an actor: tags + punctuation + pauses; or perform it and Voice-Changer it.
6. Keep a correction ledger; every failed take becomes a written rule.
7. Label AI ads, never fake testimonials (FTC rule since Oct 2024, per HeyGen guide:
   https://www.heygen.com/en-ca/blog/ai-ugc-video-generator).
