# AI Video Creators / Experts for Ads — Part 1 (5 persons)

> Research date: 2026-12-14 (EET). Method: web search, paraphrase only, URLs copied verbatim from search results.
> Honest-count rule: "best videos" below = only titles/URLs that actually appeared in search results for this task. It is NOT a full channel catalogue and NOT a view-count ranking.
> Evidence labels: **[Observed]** = stated in a cited source · **[Synthesis]** = practical ad translation inferred from that workflow, not a quote.

## Current tool reality check (why Sora is treated as legacy)

- Multiple late-2026 comparisons report OpenAI shut the Sora app/website in April 2026 and the Sora 2 API in September 2026, leaving Runway / Kling / Veo (via Flow, increasingly rebranded toward Gemini Omni) as the main routes. Sources: https://theradiotv.net/best-ai-video-generators-for-youtube-shorts/ · https://hsnime.org/best-ai-video-generators-2026/ · http://afterpromptapp.com/blog/runway-vs-kling-vs-veo
- Working consensus in those comparisons **[Observed]**: Kling = long/consistent footage, Veo/Flow = native dialogue/SFX/ambience, Runway = generate-and-finish workspace with camera/edit control, HeyGen = talking-head/UGC avatar. For ads, most creators lock keyframes as stills first, then animate the stills.
- Ad implication **[Synthesis]**: do not build a 2027 ad pipeline on Sora prompts alone; keep Sora-era lessons (storyboard, cameo/character reference, physics spectacle) and port them to Kling Elements / Runway References / Veo Ingredients-style references.

---

## 1. Tim Simmons — Theoretically Media

- **Who:** Working filmmaker (site says 17 years in professional film production) who stress-tests AI video/image/audio tools and ships complete AI shorts, not only reviews. **[Observed]** https://theoreticallymedia.com/
- **Channel/platform:** YouTube `@TheoreticallyMedia`, channel ID URL cited in search: https://www.youtube.com/channel/UC9Ryt3XOGYBoAJVsBHNGDzA · Site: https://theoreticallymedia.com/ · X handle cited as `@TheoMediaAI` in https://sloptvnews.com/gpt-6-runway-mcp-ai-film-workflow-theoretically-media
- **Best videos found in search (honest count: 3 video URLs + 1 titled walkthrough without a direct video URL in results):**
  1. "THE BRIDGE: A Stunning AI Film Created with Veo-2" — https://www.youtube-nocookie.com/embed/YDlME4qvER8
  2. Behind-the-scenes workflow video for *The Bridge* (title not given in snippet) — https://www.youtube.com/embed/6MRSaaxhz7A
  3. "The Most Epic AI Short Film You'll See Today (Seedance 2.5 & Astra)" / *The Bridge* remake — https://www.youtube-nocookie.com/embed/f8FHas1dmt8
  4. "This Cinematic AI Film Workflow Changes Everything" (19 min, 2026-09-17, Runway-sponsored remake walkthrough; direct URL not returned) — described at https://sloptvnews.com/gpt-6-runway-mcp-ai-film-workflow-theoretically-media and https://visions.joaoqueiros.com/blog/filme-ia-codex-runway-seedance-davinci-the-bridge/

### Tips distilled for ads
- **Prompting:** Use an LLM to structure/draft actions before generation; Veo-class models have a prompt-length sweet spot — too short is vague, too long drops action/description. **[Observed]** https://www.informediation.com/blog/2025/04/09/tims-ai-workflow-for-the-bridge/ — Ad translation **[Synthesis]**: one prompt = one beat; put subject, action, camera, light in that order and delete adjectives that don't change the frame.
- **Directing:** Script → cast → shot list → references → generation → grade/titles/mix, even when an agent (Codex + Runway MCP) drives generation. Human picks takes and assembles first cut. **[Observed]** https://visions.joaoqueiros.com/blog/filme-ia-codex-runway-seedance-davinci-the-bridge/
- **Camera:** Treat generation as coverage: plan shots in a list first, generate per shot, finish in DaVinci/Premiere. **[Observed/Synthesis]** ibid.
- **Continuity:** Rebuild/remake workflow starts by reconstructing script + shot list from the old film, then regenerating references — continuity is a document, not memory. **[Observed]** ibid.
- **Character consistency:** Midjourney character/location concepts first, then video model rotations/references on Runway. **[Observed]** ibid. Lock the still before paying for motion.
- **Voice/emotion:** Original *Bridge* stack separated voice (ElevenLabs), lip-sync (Hedra) and video (Veo 2, then silent) because the model lacked audio/multi-reference. **[Observed]** https://www.informediation.com/blog/2025/04/09/tims-ai-workflow-for-the-bridge/ — Lesson: if dialogue emotion matters, record/direct voice separately and sync, don't hope the video model acts.
- **Music/SFX:** Udio for music in that stack; mix is a named final phase, not an afterthought. **[Observed]** ibid.
- **Editing rhythm:** Shooting ratio ~10:1 reported for *The Bridge*; budget generations as takes. **[Observed]** ibid. For a 30s ad **[Synthesis]**: plan ~6 shots × 5s, expect 3–10 rolls on hero shots, kill weak shots early in cheap draft mode.

## 2. Caleb Ward — Curious Refuge

- **Who:** Co-founder/CEO of Curious Refuge (with Shelby Ward, COO), an AI filmmaking school/community; courses include AI Filmmaking and AI Advertising; instructors named on course pages include Dave Clark (AI Advertising) and Kavan Cardoza (Advanced AI Filmmaking 2.0). **[Observed]** https://theailiveshow.com/creators/curious-refuge/ · https://aivideobootcamp.com/blog/best-ai-video-courses-2026/
- **Channel/platform:** Curious Refuge — https://curiousrefuge.com (domain as cited in search; course pages cited as curiousrefuge.com/ai-filmmaking, /ai-animation, /courses in video descriptions) · YouTube via video URLs below.
- **Best videos found in search (honest count: 3 Caleb-taught video URLs + 1 titled tutorial known only via summaries):**
  1. "How to make realistic AI video that doesn't feel like AI" (Artlist Academy, taught by Caleb Ward) — https://www.youtube.com/watch?v=GpyAND2UWLY
  2. "How to get better AI results with fewer credits" (taught by Caleb Ward) — https://www.youtube.com/watch?v=k1YP1hfRhXg
  3. "How to Make Realistic AI Video That Doesn't Feel Like AI (Artlist Academy x Curious Refuge)" — https://www.youtube.com/watch?v=KIZwas7GFB4
  4. "Create Cinematic AI Videos with Runway Gen-2" (2023; direct YouTube URL not returned, summaries only) — https://finechat.ai/blog-Create-Cinematic-AI-Videos-with-Runway-Gen2-11264

### Tips distilled for ads
- **Prompting:** Realism comes from how you reference and prompt, plus how you finish every shot — texture, motion and performance, not model choice alone. **[Observed]** description of https://www.youtube.com/watch?v=GpyAND2UWLY
- **Directing:** Course arc is pre-production → production → distribution over 4 weeks, with homework/feedback; taste/direction stays human. **[Observed]** https://aivideobootcamp.com/blog/best-ai-video-courses-2026/ · https://www.bettereditor.be/curious-refuge-ai-filmmaking-course-reviewed/
- **Camera:** Week-3 style workflow: upscale stills, add camera movement in Runway, composite/finish in After Effects; animate stills classically when generation fights you. **[Observed]** https://www.bettereditor.be/curious-refuge-ai-filmmaking-course-reviewed/
- **Continuity:** **[Synthesis from course structure]** storyboard + reusable stills/character assets before motion; a Wes Anderson-style trailer worked because the visual system (symmetry, palette, framing) was locked across shots.
- **Character consistency:** Start from generated stills (Midjourney in course stack) and animate them, rather than text-to-video from scratch each shot. **[Observed]** ibid.
- **Voice/emotion:** ElevenLabs is part of the paid tool stack students budget for, alongside Midjourney/Runway/Topaz. **[Observed]** ibid. Direct voice as its own track.
- **Music/SFX:** **[Synthesis]** treat sound as finishing layer in edit (course emphasises finishing/upscale/frame-rate); don't accept native audio by default for brand work.
- **Editing rhythm / cost rhythm:** Draft cheap, prompt deliberately, pick model per shot, use stock when generation is wasteful — 5 habits to cut credit burn. **[Observed]** description of https://www.youtube.com/watch?v=k1YP1hfRhXg · Finishing: disable in-generator interpolate/upscale, use Topaz Video AI, target 24fps film cadence, ProRes 422 master. **[Observed]** https://finechat.ai/blog-Create-Cinematic-AI-Videos-with-Runway-Gen2-11264

## 3. Dave Clark — Promise / @Diesol / @Afraid2Sleep

- **Who:** DGA/commercial director (brands incl. Coca-Cola, HP, Intel, Google in sources), co-founder & chief creative officer of AI studio Promise; teaches AI Advertising at Curious Refuge. **[Observed]** https://www.thedaringcreatives.com/creator-stories/dave-clark-borrowing-time-ai-short-film/ · https://theailiveshow.com/creators/curious-refuge/
- **Channel/platform:** YouTube `@Afraid2Sleep` and X `@Diesol` as cited in https://www.thedaringcreatives.com/creator-stories/dave-clark-borrowing-time-ai-short-film/ · Tribeca Flow screening page: https://tribecafilm.com/festival/archive/behind-the-lens-ai-filmmaking-with-flow-from-google-2025
- **Best videos/films found in search (honest count: 2 video URLs + 2 titled films without direct URLs in results):**
  1. *Borrowing Time* (3-min sci-fi short, Jan 2024) — https://www.youtube.com/embed/WCIsHNQHcKQ
  2. "Putting HappyWan to the Test - Check Out My First Results" — https://www.youtube.com/embed/1Arz5Kw81Hc
  3. *Freelancers* (made in Google Flow/Veo for Google I/O 2025; no direct URL returned) — https://tribecafilm.com/festival/archive/behind-the-lens-ai-filmmaking-with-flow-from-google-2025
  4. *My Friend, Zeph* (hybrid: real actors + generated backgrounds, Adobe MAX 2025; no direct URL returned) — described in https://www.thedaringcreatives.com/creator-stories/dave-clark-borrowing-time-ai-short-film/

### Tips distilled for ads
- **Prompting:** Build a personal image style system (he fine-tuned a custom text-to-image GPT toward his cinematic references) so prompts inherit taste instead of reinventing it. **[Observed]** https://podcasttranscript.ai/library/how-a-hollywood-director-uses-ai-to-make-movies
- **Directing:** Commercial-director mindset: story/rip-o-matic first, AI removes friction, vision stays human. Hybrid route — shoot actors on location/blue screen, swap generated worlds around them. **[Observed]** https://www.thedaringcreatives.com/creator-stories/dave-clark-borrowing-time-ai-short-film/
- **Camera:** Runway Motion Brush-style control: select regions (hair, cloth, smoke, light) to animate, keep the rest still. **[Observed]** https://podcasttranscript.ai/library/how-a-hollywood-director-uses-ai-to-make-movies — Ad use **[Synthesis]**: product stays locked, only steam/hand/light moves.
- **Continuity:** Lighting consistency is a named, recurring problem he teaches on; match light direction/temperature across generated plates before editing. **[Observed]** https://www.thedaringcreatives.com/creator-stories/dave-clark-borrowing-time-ai-short-film/
- **Character consistency:** *Borrowing Time* credits Midjourney + Runway + Pika + D-ID + HeyGen + ElevenLabs + Topaz + Premiere — identity held by stills + avatar/lip-sync tools, not one model. **[Observed]** ibid.
- **Voice/emotion:** Perform the line yourself, then speech-to-speech in ElevenLabs swaps the voice while keeping your acting; he voiced multiple roles this way. **[Observed]** ibid. This is the strongest emotion-control pattern in this file.
- **Music/SFX:** **[Synthesis]** score/mix in Premiere as a film, not as generated filler; separate performance from atmosphere.
- **Editing rhythm:** Beat the "all AI films cut every 4 seconds" trap: export 4K, convert 24→60/120fps in Topaz, then slow/speed-ramp in edit for time effects and varied shot lengths. **[Observed]** ibid.

## 4. Henry Daubrez — Odd Kid / ex-Google Labs Flow resident filmmaker

- **Who:** Belgian creative director/designer (~18–20 years digital work), founder of Odd Kid, first resident filmmaker at Google Labs working with the Flow team; brand history includes Coca-Cola work in sources. **[Observed]** https://www.thedaringcreatives.com/creator-stories/henry-daubrez-junkyard-king-ai-animated-series/ · https://promptscene.substack.com/p/google-labs-artist-henry-daubrez
- **Channel/platform:** YouTube `@henrydaubrez` as cited in https://www.thedaringcreatives.com/creator-stories/henry-daubrez-junkyard-king-ai-animated-series/
- **Best videos/films found in search (honest count: 3 video URLs + 1 titled series chapter without direct URL):**
  1. *Electric Pink* (Google I/O 2025, Flow launch film) — https://www.youtube.com/embed/BmECe8LlQik
  2. *Junkyard King* episode embed — https://www.youtube-nocookie.com/embed/T45hEBQpL0Y
  3. Second embed in interview (title not given in snippet) — https://www.youtube-nocookie.com/embed/riExf1Hv30M
  4. *Kitsune* (5-min film, Veo 2 early access, Christmas break; no direct URL returned) — described in https://promptscene.substack.com/p/google-labs-artist-henry-daubrez

### Tips distilled for ads
- **Prompting:** Image-first: each *Electric Pink* shot was made as a still in Imagen 3, fixed in Photoshop, then animated in Veo 2. **[Observed]** https://www.thedaringcreatives.com/creator-stories/henry-daubrez-junkyard-king-ai-animated-series/ — Prompt the still until composition/product is exact; motion prompt stays short.
- **Directing:** "Agile filmmaking" + emotional/personal story over sci-fi demo tropes; make the film only you can make, then let tools serve it. **[Observed]** https://promptscene.substack.com/p/google-labs-artist-henry-daubrez
- **Camera:** **[Synthesis from image-first method]** camera is decided in the still (lens, framing, VHS/retro texture); video prompt adds one move only.
- **Continuity:** Long-form proof: *Junkyard King* chapters (Ch.3 = 16 min, Oct 2026 in source) built chapter by chapter with invideo agents after a Seedance pilot. **[Observed]** https://www.thedaringcreatives.com/creator-stories/henry-daubrez-junkyard-king-ai-animated-series/
- **Character consistency:** Reusable character/world design across chapters; fix stills in Photoshop before animation so identity errors never enter motion. **[Observed/Synthesis]** ibid.
- **Voice/emotion:** Narrator voice from ElevenLabs on *Electric Pink*, directed separately from picture. **[Observed]** ibid.
- **Music/SFX:** **[Synthesis]** nostalgic sound world (1980s TV-ad/VHS memory) is part of the concept, not decoration — pick the sonic era before generating.
- **Editing rhythm:** Chapters, not clips: build a pilot beat, prove the character, then extend. For ads **[Synthesis]**: prove 3 seconds (hook + product) before generating the full 30s.

## 5. Matt Wolfe — Future Tools

- **Who:** AI-tools creator/curator behind Future Tools; large YouTube channel (~1M subs cited), small team, known for testing tools hands-on and Friday AI-news breakdowns. **[Observed]** https://scieuro.com/top-ai-tools-for-creators-for-2025/ · https://cybercorsairs.com/a-nearly-1m-channel-pulls-just-6k-month-from-adsense/
- **Channel/platform:** YouTube (Matt Wolfe) + FutureTools.io as cited in https://postsingularityinstitute.com/en/syntheses/UChpleBmo18P08aKCIgti38g_J5_8ugu8mVw/
- **Best videos found in search (honest count: 1 video embed URL + 3 titled videos known via summaries/listings, no direct YouTube URLs returned):**
  1. AI video generators vs code tools walkthrough (title as summarised) — https://www.youtube.com/embed/Zq5Yj8yCiqY
  2. "How to Automate Viral TikTok Videos Using AI Tools" (23 min; ChatGPT lyrics, Suno music, Veo 3/Sora 2 visuals) — listing: https://www.classcentral.com/course/youtube-how-to-automate-viral-tiktok-videos-490913
  3. "The Truth About Sora 2 (Nobody's Saying This)" (2025-10-15) — summary: https://postsingularityinstitute.com/en/syntheses/UChpleBmo18P08aKCIgti38g_J5_8ugu8mVw/
  4. Veo 2 vs Sora Turbo shared-prompt test (~30 audience prompts, no cherry-picking) — https://www.geeky-gadgets.com/google-veo2-ai-video-generator/

### Tips distilled for ads
- **Prompting:** Batch-test the same prompt across 3 generators (Veo/Kling/Seedance in sources) and keep the winner; re-roll 4–5× for text, or switch to code tools when spelling/logo accuracy is mandatory. **[Observed]** https://cybercorsairs.com/runway-vs-remotion-heres-the-fast-way-to-pick/
- **Directing:** "95% human video, 5% AI spice" framing — AI for spectacle moments (wall burst, wormhole, creature behind you), human/code for precision. **[Observed]** ibid. Ad translation: real product/presenter base, AI only where filming is impossible/expensive.
- **Camera:** First-frame/last-frame keyframing: export empty-room frame + seated frame from DaVinci, feed both to Runway Custom Keyframe, generate the move between them. **[Observed]** ibid.
- **Continuity:** Start/end frames anchor continuity; re-roll to kill hard cuts. **[Observed]** ibid.
- **Character consistency:** Insert-yourself/cameo features drove Sora 2 adoption; identity reference beats description. **[Observed]** https://postsingularityinstitute.com/en/syntheses/UChpleBmo18P08aKCIgti38g_J5_8ugu8mVw/ — Port to HeyGen avatar / Kling Element / Runway reference today.
- **Voice/emotion:** **[Synthesis from his automation test]** full-auto pipelines frustrate; keep a human performance or directed ElevenLabs read for the selling line. Automation attempt documented at https://www.classcentral.com/course/youtube-how-to-automate-viral-tiktok-videos-490913
- **Music/SFX:** Suno for composed music in the TikTok-automation workflow; native audio baked into Veo/Kling generations can remove separate sound design for intros. **[Observed]** ibid. · https://cybercorsairs.com/a-nearly-1m-channel-pulls-just-6k-month-from-adsense/
- **Editing rhythm:** Minimise post: live-switch scenes (Stream Deck), strip silence automatically (Recut 65→27 min example), polish in DaVinci. **[Observed]** https://cybercorsairs.com/a-nearly-1m-channel-pulls-just-6k-month-from-adsense/ — For ads: design the cut before generation so edit is assembly, not rescue.

---

## Cross-creator ad workflow (HeyGen + ElevenLabs + Kling/Veo/Runway)

Synthesised from the five above plus HeyGen/ElevenLabs workflow sources found in search:

1. **Script first, 4 beats:** hook (0–3s) → problem → product in hand → one CTA; ~60–110 words for 20–40s UGC. **[Observed]** https://www.jordanhongtai.com/guides/ai-ugc-ads-first-client
2. **Never ask one tool to do everything:** talking scenes in HeyGen, silent product close-ups in Veo/Kling, middle voiceover in ElevenLabs, edit in CapCut/Premiere/DaVinci. Worked 12s example: 2 HeyGen clips + 2 Veo clips + 1 VO. **[Observed]** https://soloadlab.com/playbooks/four-scene-ai-ugc-ad-heygen-veo/
3. **Voice before avatar:** generate/approve ElevenLabs narration first (audio tags like `[whispers]`, `[excited]`, one direction per line, pauses via punctuation), upload audio to HeyGen so lip-sync follows a directed performance. **[Observed]** https://diyai.io/ai-tools/video-generation/workflows/heygen-elevenlabs-workflow/ · https://ragdollcat.net/elevenlabs-audio-tags/
4. **Character lock:** one approved portrait → second "look" (product in hand) from same portrait → same voice across HeyGen + VO scenes. **[Observed]** https://soloadlab.com/playbooks/four-scene-ai-ugc-ad-heygen-veo/ · Kling equivalent: textual anchor block repeated verbatim + Elements reference images. **[Observed]** https://videosprompt.org/blogs/kling-3-0-character-consistency · https://promptsrush.com/blog/how-to-keep-characters-consistent-in-kling-ai
5. **Camera/prompt formula:** subject + action + scene + camera + lighting + atmosphere; explicit shot size/lens/move (e.g. medium close-up, eye level, slow push-in, 35mm). **[Observed]** https://videosprompt.org/blogs/kling-3-0-character-consistency
6. **Continuity tricks:** last frame of shot N = start frame of shot N+1; awkward actions (pick up bottle, remove cap) happen between cuts; cut every 2–3s in UGC edit. **[Observed]** https://soloadlab.com/playbooks/four-scene-ai-ugc-ad-heygen-veo/ · https://www.jordanhongtai.com/guides/ai-ugc-ads-first-client
7. **Variants, then localise winners only:** Arcads/HeyGen for hook variants, ElevenLabs dubbing only for proven winners; label AI actors as scripted ads, follow platform AI-disclosure rules. **[Observed]** https://promptsrush.com/blog/ai-ugc-ads-workflow · https://www.heygen.com/avatars/ugc

## Gaps / next part candidates

- Kavan Cardoza (Kavan the Kid, Phantom X) and László Gaál surfaced strongly but with fewer direct tutorial URLs in this search; verify in Part 2. Sources: https://delirio.ai/blogs/karloff/kavan-cardoza-and-the-future-of-cinema · https://theailiveshow.com/creators/
- No subscriber/view counts were verified from primary channel pages in this pass; do not quote reach from this file.
- Tool versions/prices change monthly (Veo→Omni renaming, Kling 3.0→4.0 in sources); re-verify before buying credits.
