# TOOLS — Ad Production Tool Registry (أدوات الإنتاج والأبسكيل)

Rule: every tool = what · cost/free · quality evidence · workflow step ·
prompt/settings · alternatives · license. Essence only, attributed;
never copy repo code without its license. Checked 2026-12-14 via GitHub API.

## Upscale / restoration (Stage 6 production → Stage 7 QC)
| Tool | What | Cost | Evidence (2026-12-14) | Step + settings | Alternatives | License |
|---|---|---|---|---|---|---|
| Real-ESRGAN — https://github.com/xinntao/Real-ESRGAN | GAN image/video-frame restoration 2×/4×, removes blur/noise/compression | Free, local | 38,140★, BSD-3-Clause, last push 2024-08-06 (stable, not actively developed) | Batch frames: `RealESRGAN_x4plus` general, `RealESRGAN_x4plus_anime_6B` line-art/stickman; tile size down if VRAM low; upscale BEFORE captions/text burn-in | Video2X (GUI), SeedVR2 (diffusion) | BSD-3-Clause (commercial OK, keep notice) |
| Video2X — https://github.com/k4yt3x/video2x | App wrapping Real-ESRGAN/Real-CUGAN + RIFE frame interpolation, whole-video | Free, local (Win/Linux, Vulkan GPU) | 23,097★, AGPL-3.0, pushed 2026-03-07 | First local upscale without code; GUI/CLI; interpolation only if motion QC passes (ghosting check) | chaiNNer (node chains), Topaz Video AI (paid) | AGPL-3.0 (output yours; distributing modified app triggers AGPL) |
| SeedVR2 (ByteDance-Seed) — https://github.com/ByteDance-Seed/SeedVR | One-step diffusion video restoration, invents plausible detail | Free weights, needs strong GPU (GGUF/BlockSwap ≈8GB via ComfyUI node, reported) | 1,497★, Apache-2.0 code+weights, ICLR 2026 (SeedVR2) / CVPR 2025 Highlight (SeedVR) | Heavily degraded AI clips only; NEVER on product label/face/claim frames without frame-compare QC — invented detail = fake claim risk | Real-ESRGAN (safer, less invention) | Apache-2.0 (commercial OK) |
| ComfyUI — https://github.com/Comfy-Org/ComfyUI | Node-graph diffusion GUI/API/backend; repeatable multi-step pipelines | Free, local | 151,276★, GPL-3.0, pushed 2026-12-14 | Lock workflow JSON as the reproducible prompt+settings record (QC Gate 7); built-in upscale-model nodes load Real-ESRGAN, no custom node needed | chaiNNer, code pipelines | GPL-3.0 |

## Upscale QC (added to ad-qc-gates Gate 9)
- Compare before/after at 100%: text/labels/faces must not gain invented
  detail; Arabic ligatures re-checked after upscale, word order intact.
- Upscale before captions; captions rendered at final resolution.
- Log tool + model + scale + settings with the asset (reproducibility).
- Diffusion upscalers (SeedVR2 class) banned on proof/claim frames.

## Character consistency (Stage 3/5)
- Master character sheet + reference image in every prompt (skill:
  character-and-format-fingerprint); surgical one-element edits only.
- Pair character with a sonic sting (Ipsos 8.53× association) — record
  sting file in the asset log like a logo file.

## Voice / Egyptian Arabic TTS (Stage 6 production, checked 2026-12-14)
**DEFAULT (approved by Moaaz 2026-12-14 after listening): ElevenLabs-class expressive
Arabic TTS as target quality; locally accessible now = system TTS Arabic
variant, natural voices, NO pitch-shifting** (pitch-shifted 4-voice render
was the quality failure). Male: Wise Lighthouse / Storyteller class;
Female: Aria class; speed 95; Egyptian colloquial script + tashkeel only
where ambiguous; loudnorm -14 LUFS.
| Tool | Egyptian? | Cost | Evidence / status here |
|---|---|---|---|
| ElevenLabs v3/Multilingual | Arabic listed, Egyptian-accent library voices (e.g. Egyptian podcaster), emotion tags | Free 10k credits/mo no commercial; paid from ~$6/mo | Most natural/expressive class; connector present but NOT connected — connect to unlock |
| Azure AI Speech ar-EG Salma/Shakir | Yes, named Egyptian locale | 0.5M chars/mo free F0, then ~$15/1M | Direct dialect; Edge endpoint blocked from this VM (SSL/proxy), needs Azure key |
| Gemini API TTS ar-EG | Yes listed | Free tier reported | Needs API key/setup |
| Google Cloud Chirp3-HD ar-XA | MSA, not Egyptian | 1M chars/mo free, then $30/1M | Natural but formal; gTTS sample generated = flat |
| Fish Audio / PlayHT / Hume | Arabic varies, dialect unproven | Paid | Test on Egyptian script before adopting |
| Open: NAMAA-Egyptian-TTS (MIT, Chatterbox-based), Habibi, NileTTS | Egyptian-targeted research | Free, GPU | Promising, quality unproven vs ElevenLabs |
Rule: never pitch-shift one voice into fake speakers; distinct natural
voices per character; disclose AI voice; sample-test same Egyptian line
before locking a model.

### Arabic TTS text-prep — essence (Gamal Farag Abdelnaser reel, 2026-12-10)
Source: https://www.facebook.com/reel/1476882233958660/ (@gamalfaragabdelnaser,
236 likes / 173 comments at read 2026-12-14; evidence grade c — creator
tutorial, test on our own line before locking). Core claim: robotic Arabic
in ElevenLabs/Gemini TTS is usually a TEXT problem, not a voice problem.
Three fixes, applied in order:
1. **Write as spoken, not as written.** Script the exact daily dialect
   spelling the ear expects (Egyptian hamza forms, Gulf articulation words),
   keep intended qaf pronunciation explicit where the dialect needs it.
   Formula: if a native would not say it that way, the model will not either.
2. **Short breaths.** Split long sentences into 6–10 word lines so pacing
   breathes instead of rushing. Measurable: no VO line >10 words.
3. **Smart light diacritics.** Never full tashkeel (sounds robotic); add
   minimal diacritics only on ambiguous/key words before important terms.
Apply: every Egyptian ad VO/dialogue script passes these 3 checks before
generation; A/B the same line raw vs prepped and keep the winner.
Viral mechanic in the same reel: one-word comment gate ("صوت") for the
full guide — comments were dominated by the keyword loop (see
engagement-share-comment-secrets skill).

## TikTok research + production (Stage 1/4/6/9, checked 2026-12-14)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| TikTok Creative Center Top Ads — https://www.adrio.ai/blog/tiktok-creative-center | Curated high-performing ads, filter region/industry/objective, sort CTR/2s/6s view rate, second-by-second analytics | Free; login for full list (5 ads logged out, reported) | TikTok help via Adrio/Nolyn guides Dec 2026 (c) | Stage 1/2: region+industry first, sort 6s view rate for hook study, CTR for offer study; save 5–10 with product/result in first 3s | Commercial Content Library (EU/EEA/UK only, no performance), Endless Egypt radar | TikTok terms; inspiration only, never copy creative |
| Creator Search Insights (in-app) | Searched topics, content-gap filter, follower searches (≥1,000 followers) | Free in app | Creator Academy via Captson (c); country list must be checked for Egypt | Stage 4: pick one content-gap phrase, put it spoken+on-screen+caption | TikTok search autocomplete, Creative Center Trends hashtags | TikTok terms |
| TikTok Symphony + Smart+ — https://newsroom.tiktok.com/tiktok-announces-new-automation-updates-for-advertisers-ca?lang=en-CA#new_tab | Symphony generates/dubs/enhances creative; Smart+ automates buying module-by-module | Free tools with ad spend (reported) | Official newsroom (a); INKEY dub 20M+ impressions (case) | Stage 6/9: dub proven winners to new dialect/market before reshoot; keep manual control on targeting/creative modules; reject bad AI outputs | CapCut, local TTS/dub pipeline (TOOLS voice section) | AIGC label required; ad policy |
| ViralMint — https://github.com/openclaw-easy/ViralMint | Local trend scout (outliers 3–20× baseline, view velocity) + Whisper + captioned clip studio | Free, own API keys | 228★, AGPL-3.0, read 2026-12-14 (c) | Stage 1: scout outliers in niche, transcribe, extract hook grammar — essence only | Creative Center Trends, manual radar | AGPL-3.0 (distributing modified app triggers AGPL) |
| tiktok-api-dl — https://github.com/TobyG74/tiktok-api-dl | Node CLI/library: search, profiles, comments, trending, media links | Free, local | 543★, Apache-2.0, read 2026-12-14 (c) | Stage 1/10: research own/public posts + comments at human rate | Official analytics, Creative Center | Apache-2.0 code; TikTok ToS still governs use — no mass scraping/reposting |
| Endless Egypt radar — https://endless.app/ar/radar/tiktok/egypt | Egypt TikTok top videos/sounds/hashtags, 6h refresh, views/likes | Free web | Read 2026-12-14: top video 48.8M, top-30 sum 247.7M (c, unofficial) | Stage 1: daily Egypt grammar check before briefing creators | Creative Center Trends by country | Site terms; cite as tracker, not official |

## YouTube packaging / thumbnail (Stage 4/7/9, checked 2026-12-14)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| NanoThumbnail — https://github.com/yoanbernabeu/NanoThumbnail | Browser studio: generate/edit/critique thumbnails, feed preview (home/search/up-next/mobile/TV, light/dark) vs competitors, variant fork for A/B | Free open-source; BYO Replicate/Gemini/OpenRouter key (generation cost per API) | 55★, MIT, pushed 2026-12-12 (c, young repo) | Stage 4: brief title+scene+text or clean space; critique = small-size legibility/contrast/focal/emotion (NOT CTR prediction); export 1280×720 <2MB into Studio Test & Compare (winner = watch-time share) | Manual design + Studio A/B test; TubeBuddy/vidIQ (paid, untested here) | MIT code; model/API terms govern outputs; disclose synthetic where required |
| YouTube Studio A/B testing (native) | ≤3 title/thumbnail combos, even split, ≤2 weeks, winner by watch-time share | Free, advanced features, desktop | Official Help (a) https://support.google.com/youtube/answer/16391400 | Stage 9 long-form only (no Shorts); test significantly different concepts; ≥1280×720 each | Cross-upload comparison for Shorts (chose-to-view %) | YouTube terms |
Essence taken, no code copied. Avenox/mrpaidsocial thumbnail skills seen
in search (MIT, mascot/Arcads-specific) — not adopted: our fingerprint +
Gate 11 already cover the workflow; revisit if mascot channel launches.

## Facebook / Meta ads research + creative audit (Stage 1/7/9, checked 2026-12-14)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| Meta Ad Library (facebook.com/ads/library) | Every active FB/IG ad by keyword/Page: creative, copy, CTA, platforms, start date | Free, no login | Official transparency (a); spend/reach only political/EU | Stage 1: competitor Page census weekly; longevity = signal (days running, variant count), never performance proof | Official Ad Library API (political/EU only, ID verification) | Meta terms; inspiration/analysis only, never copy creative |
| browser-act/skills facebook-ads-library-search — https://www.agskills.dev/browser-act/skills/facebook-ads-library-search | Agent skill extracting Ad Library rows by keyword/Page ID | Free open skill; BYO browser agent | 6.5K stars reported, read 2026-12-14 (c) | Stage 1: keyword/Page -> structured rows; expect spend/impressions null for commercial | Apify actors reported $0.20-0.70/1k ads (residential proxy; datacenter IPs blocked reported) | Review SKILL.md/scripts before install; Meta ToS governs use, human rate |
| Advantage+ creative (Ads Manager native) | ~30 auto enhancements (16 gen-AI) editing media/text/destination at delivery | Free with ad spend; some default-on | Meta Help list via Guard Nov 2026 (c); no post-2022 Meta lift data | Stage 7/9: audit Enhancements + Advanced preview + account test-features; keep placement-fit, kill unapproved text/image/voice/destination changes; pharma gets subset | Native 9:16/4:5/1:1 cuts + manual variants (preferred) | Advertiser liable for AI output accuracy; disclose synthetic where required |
Essence taken, no code copied. Scavio/AnshumanAtrey/pomlabs Ad Library
APIs seen in search (paid credits/Apify) — not adopted: free Library +
longevity census covers Stage 1; revisit if volume census needed.

## Competitor census tools (Stage 1, checked 2026-12-14 19:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| the-baweja/competitor-ad-spy — https://github.com/the-baweja/competitor-ad-spy | Claude skill: Meta Library teardown doctrine (variant clustering, longevity signal, demand pairing, gap+test plan) | Free | MIT, 7 stars, updated 2026-12-08 (c, young) | Stage 1: essence adopted into competitor skill; review code before any install | Manual census + campaign-analysis template | MIT code; Meta ToS governs data use |
| proxy-intell/facebook-ads-library-mcp — https://github.com/proxy-intell/facebook-ads-library-mcp | MCP server: brand/keyword Meta ads, min_duration_days filter, new/stopped tracking; hosted version covers Meta/Google/LinkedIn/TikTok-EU | Self-host ~$1.88/1k calls via ScrapeCreators (reported); hosted 20 free credits/day reported | Read 2026-12-14 (c) | Stage 1 only if census volume justifies; verify license in repo before use | Free web Ad Library census (default) | Check repo license; scraping ToS risk labelled |
| Superpixel — https://superpixel.run/ | Chrome extension: domain → marketing tags/pixels + ads pointing to domain across 6 ad libraries | Free | MIT, updated 2026-11-27 (c) | Stage 1: reverse-lookup rival landing domains to find unnamed competitors + their stack | Manual library searches per brand | MIT; library terms govern |
| TikTok Commercial Content Library/API — https://developers.tiktok.com/products/commercial-content-api | Official EU/EEA/UK/CH ad archive + gated API (reach/targeting, 1y) | Free, application | Official (a) | NOT Egypt: use only for EU rival benchmarking; Egypt = Creative Center Top Ads | Creative Center (Egypt) | TikTok research terms, non-commercial API eligibility |
Essence taken, no code copied. Paid spy suites (Minea/PiPiAds/BigSpy)
remain unadopted: free libraries + clustering cover Stage 1; revisit
only with verified Egypt coverage + data-source legality.

## Visual attention pretest + safe zone (Stage 5/7, checked 2026-12-14 20:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| MediaAttention — https://pypi.org/project/mediaattention/0.2.0/ | Predicted attention heatmap/fog, focus, cognitive demand (entropy), memory score for image/video ads; UNISAL retrained on posters/ads (UEyes) | Free; pip install mediaattention; local UI | Self-benchmarked vs eye-tracking posters (c); video mode unvalidated on ad eye-tracking per authors | Stage 7: frame 0 + payoff frame, AOI on product/CTA/hook; hotspot must = message, fog over CTA = redesign; log scores, never report as performance proof | Squint/168px/grayscale tests (free, in skill); DeepGaze IIE (no licence file = all rights reserved, do not ship commercially) | Code Apache-2.0; model weights NON-COMMERCIAL terms — internal pretest only, check before any client/commercial use |
| Meta Ads Manager Safe Zone guardrail | Yellow overlay of UI-covered bands on vertical creative | Free in Ads Manager | Meta spec via secondary guides Dec 2026 (c): top 14%, bottom 35% (40% disclaimer), sides 6% | Stage 7/9: toggle on every Reels/Stories ad; captions end above bottom band (y≤1248 on 1080×1920) | Manual overlay PNG in editor (14/35/6) | Meta terms |
| System1 distinctive-asset test (method) | Timed recognition + misattribution of colour/shape/character/sound | DIY panel free; System1 paid | Guinness harp 1.65s mean, low misattribution (b) | Stage 3/7: 2s exposure, name the brand; pass = fast + correct, fix asset not media | Fame×Uniqueness survey (character skill) | Method essence only |
Essence taken, no code copied. DeepGaze repo studied via search
(matthias-k/DeepGaze, saliency/scanpath models) — not adopted
directly: no licence file; MediaAttention wraps the idea with
documented terms. Commercial heatmap suites unadopted until a
validated Egypt/Arabic benchmark exists.

## Experimentation / MMM / fatigue (Stage 10/11, checked 2026-12-14 21:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| Google Meridian — https://github.com/google/meridian | Bayesian geo/national MMM, adstock/saturation, reach-frequency, experiment-calibrated priors, budget optimizer | Free; analyst/GPU time | Official Google, ~1.6k★ reported (a) | Stage 11: quarterly budget scenarios; feed GeoX/lift results as ROI priors, never MMM alone | Robyn, PyMC-Marketing | Apache-2.0 |
| Meta Robyn — https://github.com/facebookexperimental/Robyn | Semi-automated MMM: ridge, Nevergrad search, Pareto models, diminishing-returns, allocator | Free | Meta Marketing Science, ~1.5k★ (a); maintenance-mode signal, last main commit Jun 2025 reported | Stage 11: channel reallocation after creative tests; calibrate with lift/geo ground truth | Meridian (actively developed), PyMC-Marketing | MIT |
| PyMC-Marketing — https://github.com/pymc-labs/pymc-marketing | Configurable Bayesian MMM (adstock/saturation/priors, geo, lift-test calibration, CLV) | Free | 1.2k+★ reported (b) | Stage 11 when Meridian/Robyn assumptions too rigid | Meridian, Robyn | Apache-2.0 |
| GrowthBook — https://github.com/growthbook/growthbook | Warehouse-native flags + experimentation: CUPED, sequential, Bayesian, SRM checks | Free self-hosted core; Cloud/Enterprise paid | ~8.5k★ reported (b); some stats features Enterprise-gated — verify before relying | Stage 10: assignment, SRM guardrail, readout, PDCA registry | Experiment log template (default, free) | MIT open-core; enterprise dirs commercial license |
| Meta GeoLift / Google GeoX | Geo holdout design + synthetic-control/TBR readout; GeoX feeds Meridian priors | Free | Official Meta/Google (a); GeoLift legacy (last tag May 2023 reported), GeoX v1.0.1 Sep 2026 reported | Stage 9/10: Egypt OOH/radio/TV where user randomization impossible; power/MDE before spend | CausalImpact (post-hoc counterfactual) | MIT (GeoLift) / Apache-2.0 (GeoX) |
| Google CausalImpact — https://github.com/google/causalimpact | Bayesian structural time-series counterfactual from unaffected controls | Free | Official Google (a) | Stage 10 post-launch/interruption readout; controls must be unaffected, pre-period stable | GeoLift/GeoX (designed, stronger) | Apache-2.0 |
| abwise — https://github.com/ioyard/abwise | CLI A/B stats: mSPRT sequential, group-sequential, Bayesian, SRM, CUPED, power, geo DiD; JSON in/out | Free | 5★ young repo (c) — validate vs references before production decisions | Stage 10: peeking-safe readout automation | GrowthBook stats, manual fixed-horizon | MIT |
| Meta Creative Fatigue status (Ads Manager) | `Creative limited` (<2x cost/result vs past) / `Creative fatigue` (≥2x), counts same creative across Page/campaigns | Free in Ads Manager | Meta feature via guide Dec 2026 (c); single-creative ad sets only, excludes Advantage+ catalog/dynamic/app | Stage 10/11: fatigue trigger → materially different creative, wider audience, or Advantage+ variations; frequency alone has no Meta threshold | Frequency+CTR+CPM trend rule (PDCA.md) | Meta terms |
Essence taken, no code copied. LightweightMMM/matched_markets archived —
do not start new work. msprt (GPL) and experiment-toolkit (license
unverified) = ideas only. Statsig/Eppo proprietary = workflow benchmark
only. Pretest suites (Behavio/Alison/Neurons/System1/Kantar) remain
paid/demo; vendor "best overall" claims labelled vendor-sourced.

## Prompt eval / versioning + product placement (Stage 6/7, checked 2026-12-14 22:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| Promptfoo — https://github.com/promptfoo/promptfoo | Eval/red-team prompts, model side-by-side, CI checks | Free OSS; pay model API per eval case | ~28.3k★ reported, MIT, active (b) | Stage 7: YAML cases assert CTA, no cure claim, length, exact price; start small | Langfuse, PromptPilot | MIT; part of OpenAI, remains MIT per README |
| Langfuse — https://github.com/langfuse/langfuse | Prompt versioning, tracing, evals, playground | Free self-host; Cloud free+usage | ~38.5k★ reported (b) | Adopt later: staging/production labels + rollback; heavy infra for solo repo | Promptfoo (eval-first, adopted) | MIT except ee/ commercial |
| f/prompts.chat — https://github.com/f/prompts.chat | Community prompt library text/image/video | Free | ~180k★ reported (c quality unvetted) | Reference only: mine role structures, rewrite + test own templates | natnew/Awesome-Prompt-Engineering (MIT, reference) | Code MIT, prompts CC0 |
| ComfyUI Product Placement (Flux.2 Klein) — https://comfy.org/hub/workflows/product-placement-flux-2-klein-c3e308dab99b/ | ≤3 product shots + reference composition → placed product, label+light matched; Qwen3-VL drafts edit prompt, LTX animates | Open stack local / Comfy Cloud credits | Official Comfy hub (b) | Stage 6: white-BG pack shot + strong reference; verify label spelling 100% zoom | Poster workflow on Comfy hub (paid Cloud) | Open stack; confirm each model license pre-commercial |
| IP-Adapter — https://github.com/tencent-ailab/IP-Adapter | Reference-image guidance, no fine-tuning; Plus-Face | Free | ~6.7k★, Apache-2.0 base (b) | Quick consistency; crop face tight; ~70-80% claimed, plan QC pass | Character LoRA (stronger) | Base Apache-2.0 OK; FaceID/InstantID/InsightFace = research/non-commercial ONLY, never paid ads |
| Kohya_ss — https://github.com/bmaltais/kohya_ss | Train character/product LoRA (SDXL/FLUX/SD3.5) | Free + GPU hours | ~12.7k★, Apache-2.0, pushed 2026-12-14 (b) | 15-30 varied images, trigger word, log dataset/settings per version | IP-Adapter (no training) | Apache-2.0 mostly; base-model license applies |
| Ideogram (text-in-image) | Headline/poster typography in-image | Free tier; Plus $20/mo reported | ~90% first-pass long-text in one independent test, Latin only (c) | Quote exact headline, ≤~8 words, 2K, proofread; TEST Arabic yourself first | FLUX (product volume), designed type layer (preferred for Arabic) | Proprietary terms |
| HeyGen UGC avatars — https://www.heygen.com/blog/best-ai-avatar-tools-ugc-ads | AI presenter UGC, product on camera, hook variants | Free 3 watermarked/mo; Creator $29/mo reported | Vendor-biased ranking; pricing cross-checked (c) | Hook-first 15s variants; disclose AI actor, never fake testimonial | Arcads (~$11/video reported, opaque pricing — not adopted) | Paid plan for ad use |
Essence taken, no code copied. ComfyUI core already registered above
(GPL-3.0). PromptPilot not adopted (overlaps Promptfoo, license unclear).
FLUX klein Apache-2.0, dev non-commercial (reported) — check before use.

## AI video directing / finishing (Stage 6/7, checked 2026-12-14 23:11)

| Tool | Job | Cost/free | Evidence | Workflow step / settings | Alternatives | License/notes |
|---|---|---|---|---|---|---|
| LatentSync — https://github.com/bytedance/LatentSync | Lip-sync repaint to locked dialogue | Free, local | ~6.4k★ reported | After VO lock; mouth-region repaint, no motion intermediate | HeyGen lip-sync, Wav2Lip | Apache-2.0 code; weights reported OpenRAIL++ — verify commercial terms |
| Practical-RIFE — https://github.com/hzwer/Practical-RIFE | Frame interpolation / fps raise | Free, local | MIT repo | Smooth diffusion clips; reported v4.22 for diffusion video, v4.25 default; ghosting QC after | Video2X (already registered) | MIT |
| Topaz Video — https://www.revoyant.com/product/topaz-video-ai | Upscale/denoise/stabilize/interpolate | Reported Personal $299/yr, Pro $699/yr | Vendor pricing via source (reported) | Finishing generated footage before captions; Telekom used Topaz Astra 2 4K (reported) | Real-ESRGAN/SeedVR2 (registered) | Paid; verify current pricing |
| Magnific — http://magnific.com/pricing?darkMode=true&opt=monthly&origin_cta=user_menu_upgrade&product=FR-MAGNIFIC&seats=1 | Image/video upscale + relight | Reported Premium $20/mo monthly | Vendor pricing page (reported) | One credit pool upscale+relight for hero shots | Topaz, DaVinci Relight | Paid credits |
| DaVinci Resolve Studio Magic Mask/Relight — https://editboost.eu/en/blog/davinci-neural-engine-ai-features-en | Rotoscope + post relight/depth | Reported $295 one-time Studio | Secondary source (reported) | Fix generated shots: brush-stroke mask + tracking; relight after grade | Runway rotoscope, After Effects | Studio features only |
| HeyGen AI Lip Sync — https://www.heygen.com/en-ca/tool/create-ai-lip-sync-videos | Lip-sync video/photo to new audio | Free tool page reported; plan costs not stated | Official tool page | Speed = front-facing single speaker; Precision = side profile/group | LatentSync (local) | Disclose AI actor |
| ElevenLabs Dubbing — https://artlist.io/blog/new-eleven-labs-dubbing/ | Voice-preserving dub | Paid (not stated in source) | Secondary guide (reported) | Preserves voice/performance but does NOT resync mouth — pair with lip-sync pass | HeyGen video dubbing | Limitation is the lesson |

Already registered earlier (not duplicated): ComfyUI, Real-ESRGAN, Video2X,
SeedVR2 (upscale section above). Repos studied this hour: LatentSync +
Practical-RIFE adopted; ComfyUI/Real-ESRGAN already in registry.

## TikTok scouting / captions / creative analytics (Stage 1/6/7/10, checked 2026-12-15 00:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| TikTok Creative Center + Commercial Music Library — https://ads.tiktok.com/business/en-US/blog/audio-library-royalty-free-music | Official Top Ads/Trends (hashtag/song/creator by region) + pre-cleared commercial music | Free (Business account fuller) | Official TikTok (a) | Stage 1/4: filter business-approved sounds only; general library NOT cleared for ads | Manual radar, Endless Egypt (registered) | TikTok terms; CML pre-cleared |
| Virlo openshortform — https://github.com/Virlo-AI/openshortform | Agent skills: account audit vs own median (outlier N×), trend/sound scout, hook bank | Skills free; data pay-per-call reported ~$0.01-0.90 | MIT, 10★, weeks old (c) — trial only | Stage 1: free audit first; pay only for breakout/sound runs | Manual CSV outlier audit | MIT |
| ScrapeCreators research skills — https://github.com/ScrapeCreators/social-media-research-skills | 13 skills: outlier finder, trend/comment mining, competitor/ad teardown | Skills free; paid API key (price not on repo) | MIT, 9,480★ reported (c) | Stage 1 research; public data only | Creative Center (official) | MIT skills; ⚠️ third-party scraping API — ToS risk with vendor+user |
| TikTok Research API — https://developers.tiktok.com/products/research-api | Official public-data API | Free, approval ~4wk reported | Official (a) | NOT usable: academic/non-profit US/EEA/UK/CH only, non-commercial — recorded so no Egypt ad plan assumes it | Creative Center + own account data | TikTok Research ToS |
| davidteather/TikTok-Api — https://github.com/davidteather/TikTok-Api | Unofficial Python wrapper: trending/users/sounds/comments | Free + own browser/proxies | MIT, 6,789★ reported (c) | Only with accepted risk; breaks on signing changes | Official routes above | MIT; ⚠️ unofficial scraping, ToS/account/IP risk |
| Foreplay — https://ghost.mostly.so/foreplay-review/ | Ad swipe/discovery Meta+TikTok, competitor tracking, creative analytics | Reported $59-459/mo tiers (verify) | Dated pricing reads Dec 2026 (c) | Stage 1/7 swipe + hooks; TikTok tracking weaker than Meta | Manual swipe file | SaaS |
| Motion — https://aivideovault.com/reviews/motion-app/ | Creative analytics Meta+TikTok: hook/format tagging, thumbstop/hold/ROAS leaderboards | Reported from $999/mo (verify) | Nov 2026 pricing reads (c) | Stage 10 only at serious spend (>~$33K/mo) | Ads Manager + spreadsheet | SaaS |
| faster-whisper — https://github.com/SYSTRAN/faster-whisper | Whisper engine, word timestamps, VAD, int8 | Free self-host | MIT, 27,508★ reported; up to 4× faster claimed (b) | Stage 6 captions/transcript mining; TEST Egyptian Arabic VO first | OpenAI Whisper | MIT |
| opencaptions — https://github.com/leogaudin/opencaptions | Word-by-word animated captions, safe-zone guides, SRT/VTT export | Free OSS; Pro one-time reported | AGPL-3.0, 27★, new (c) | Stage 6 TikTok captions trial; Arabic claimed, unproven | CapCut (registered) | AGPL-3.0 — hosted use must publish changes |
| MarioRodrigues10/shorts — https://github.com/MarioRodrigues10/shorts | Local editor: karaoke captions, silence removal, hook suggestion, -14 LUFS export | Free local | MIT, 11★, new (c) | Stage 6 trial; English-first, Arabic unevidenced | CapCut/DaVinci | MIT |
Essence taken, no code copied. Defensible stack = Creative Center +
own ad-account data + manual/CSV outlier audits; scraping routes
flagged, never default. Arabic caption accuracy unevidenced for all
new caption tools — real VO test is the gate.

## Character consistency / mascot master (Stage 3/5/6, checked 2026-12-15 01:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| ComfyUI-Omnichar .char — https://github.com/omnichar/ComfyUI-Omnichar | One character file: face/body/wardrobe refs + locked description + LoRA + voice | Node free; models/cloud vary | Organisational value (c) | Stage 3/5: 3 slots face/body/clothes + palette; change action/camera only | Manual bible+LoRA folder | Verify node/model licences; .char grants no face/voice rights |
| PuLID — https://arxiv.org/html/2404.16022 | One-photo ID injection SDXL/FLUX, less bg distortion | Free + GPU | Paper: high ID fidelity + editability (b) | Prototype scenes; fidelity ~1.0 then lower | IP-Adapter Plus Face (registered), LoRA | Code Apache-2.0 BUT InsightFace/antelopev2 research-only; FLUX-dev non-commercial — NOT auto-commercial |
| InstantID (via https://iimagined.ai/blog/face-lora-vs-instantid) | SDXL one-photo face + IdentityNet | Free + GPU | Community similarity ~82-86% claimed (c) | Fast prototype before LoRA decision | PuLID, LoRA | Checkpoints+InsightFace research/non-commercial ONLY |
| AI-Toolkit / Kohya character LoRA — https://musetta.ai/blog/best-lora-training-tools-character-2026 | Train identity into weights, 15-30 varied images | Free + GPU | Best for months-long character (b) | Trigger word first; strength 0.7-0.9, adapter 0.5-0.7 if combined | IP-Adapter (no training) | AI-Toolkit MIT / Kohya Apache-2.0; base-model licence follows LoRA |
| Recraft vector mascot — https://litmustools.com/review/recraft/ | True editable SVG mascot/logo, style refs, locked palette | Free limited; Basic ~$10-12/mo reported | Strong native SVG (c) | Stage 3 master: flat shapes, few colours, mono + no-text versions | Illustrator/Figma, VTracer | Free outputs public/no full commercial rights; paid = commercial, no IP indemnity; human redraw + trademark search before registering |
| VTracer — https://vtracer.app/kb/what-is-vtracer | Raster flat mascot/logo -> SVG paths | Free OSS | Excellent flat art (b) | Clean high-contrast source, tune colour precision/speckle, hand-clean nodes | Inkscape Trace, Potrace | MIT OR Apache-2.0; conversion transfers no ownership |
| ElevenLabs character voice — https://www.forasoft.com/learn/ai-for-video-engineering/articles-ai/elevenlabs-pricing-voice-cloning-no-fakes-act | Instant (1-3min) / Professional (30min+) voice clone | Starter ~$6/mo, Creator ~$22/mo reported | Professional stabler long-form (c) | Voice bible first; record in target performance | Live voice actor, F5-TTS | Paid = commercial in terms; explicit informed consent for another's voice; no celebrity/minor impersonation |
| F5-TTS — https://myvoiceclones.com/articles/f5-tts-voice-cloning/index.html | Zero-shot local voice clone <12s ref | Free + GPU | Strong prototype (c) | Prototype only; short lines, exact transcript | ElevenLabs (commercial) | Code MIT, official weights CC BY-NC — NO paid ads |
| TRELLIS.2 3D mascot — https://prompttoprop.com/reviews/trellis-2/ | One image -> GLB PBR | Free self-host, ~24GB VRAM reported | Fast draft, not rigged (c) | Clean front sheet -> draft -> Blender cleanup/rig | Meshy/Tripo, manual Blender | MIT model/code; some deps non-commercial, input rights yours |
| Blender rig/master — https://www.blender.org/about/license/ | Model/rig/shape-keys/animate/render | Free | Strongest reusable 3D master (b) | Pose/expression library, locked palette/camera presets | Maya, Cinema4D | GPL app; output yours, commercial OK |
| Rive — https://www.femaleswitch.com/directories/tpost/rive-alternatives | Interactive vector character, state machines | Free splash; Cadet ~$9/seat/mo reported | Web/app states idle/talk/celebrate (c) | Split head/arms/eyes/mouth layers first | Lottie, Spine | Runtimes MIT; editor by subscription |
| Spine — https://charmotion.app/guides/spine-vs-rive | Skeletal 2D, skins/meshes/IK | Essential ~$69 / Pro ~$379 one-time reported | Strongest continuous 2D character (c) | Layered PSD at joints; clips idle/walk/talk/point | Rive, Moho, Live2D | Runtime needs Spine licence; enterprise tier by revenue |
| Live2D + VTube Studio — https://charmotion.app/guides/live2d-vs-rive | Layered 2D avatar, face tracking | Cubism PRO Indie ~$13/mo reported | Best drawn talking persona (c) | Separate hair/eyes/mouth; rig XYZ/blink/mouth first | VRoid, Rive | Free commercial limits by revenue; performer consent separate |
Essence only, no code copied. Safest commercial stack: original sheet ->
LoRA on commercial-licensed base OR IP-Adapter Plus Face -> SVG/3D/rig
master -> voice with written consent. Face-ID strength usually rides on
research-only InsightFace weights — never build paid campaign on it unchecked.


## YouTube packaging / retention / scouting (Stage 1/4/9/10, checked 2026-12-15 02:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| YouTube Studio A/B Testing — https://support.google.com/youtube/answer/16391400 | Native concurrent test <=3 title/thumbnail combos, winner = watch time | Free, advanced features, desktop | First-party method (a) | Stage 4/9 long-form only, NOT Shorts; >=1280x720; don't edit mid-test | ThumbnailTest, TubeBuddy | Official; disclose realistic AI thumbnails |
| YouTube Analytics API — https://developers.google.com/youtube/analytics/channel_reports | Own-channel retention curve, relative retention vs similar length | Free, OAuth owner-only | First-party data (a) | Stage 10: map dips to beats; filter ORGANIC to remove paid distortion | Studio UI | Official; no competitor retention exists |
| YouTube Data API v3 — https://developers.google.com/youtube/v3/getting-started | Public stats/search/uploads within quota (reported 10k units/day) | Free quota-limited | Official docs (a) | Stage 1 competitor tracking; batch 50 IDs, uploads playlist over search.list | ViewStats, Playboard | Official; quota circumvention prohibited |
| ViewStats — https://vidiq.com/compare/social-blade-alternatives/ | Outlier videos vs channel baseline, thumbnail/title change history | Free; Pro reported $49.99/mo | MrBeast-team built (claimed); revenue = estimates | Stage 1/4: filter outliers by format/recency; preview packaging in collection | 1of10, vidIQ | Aggregator; don't scrape it; label estimates |
| 1of10 — https://1of10.com/blog/1of10-review/ | Outlier finder 10-100x claimed, thumbnail search, AI titles/thumbnails | Free 60 credits/mo; Basic reported $19/mo | Method sound, AI quality inconsistent (reported) | Extract mechanism, never copy composition; own face only | ViewStats, vidIQ | Verify AI commercial terms in ToS, not FAQ; likeness consent |
| vidIQ — https://vidiq.com/compare/vidiq-vs-tubebuddy/ | Keyword demand/competition, outliers, AI thumbnail | Free 150 credits/mo; Boost reported $19/mo | Vendor page (claimed) | Keyword score = relative signal only, not search-volume truth | TubeBuddy, 1of10 | Proprietary model scores; disclosure rules apply |
| TubeBuddy / ThumbnailTest — https://thumbnailtest.com/pricing/ | Rotation-based title/thumbnail tests, bulk edits | Reported $29-99/mo tiers | Rotation confounds time/audience (weaker than Studio) | Only for >3 variants or old-video revival; full-week runs | Studio A/B (free, better) | Sequential rotation is not concurrent A/B — don't claim it is |
| Playboard / Social Blade — https://vidiq.com/compare/social-blade-alternatives/ | Country/category rankings, growth charts | Free + paid reported | Earnings/projections modelled, not measured | Stage 1 Egypt/global scouting; verify videos manually | Data API own tracking | Never quote earnings estimates as fact |
| yt-dlp — https://openpick.ing/r/yt-dlp | CLI metadata/subtitle/download | Free OSS, ~215k stars reported | Unlicense code (reported) | Own/licensed content backup; --skip-download for analysis | Studio download (own) | 🚩 Downloading others' videos violates YouTube ToS; licence covers tool, not content |
| youtube-transcript-api — https://inspect.software/software/jdepoix/youtube-transcript-api | Fetch existing captions by video ID | Free MIT reported | ~8.7k stars reported; cloud IPs blocked | Hook/beat analysis at research scale; cache respectfully | faster-whisper, Data API (own) | 🚩 Unofficial endpoint, scraping-adjacent; don't redistribute transcripts |
| faster-whisper — https://ossaihub.com/compare/whisper-vs-faster-whisper/ | Local STT, word timestamps | Free MIT, compute only | Benchmarks vendor-claimed | Own Shorts captions; large-v3-turbo int8 + VAD; proofread Egyptian Arabic | Descript, YT auto-captions | Clean licence; accuracy is the risk |
| Opus Clip / Descript — https://aivideovault.com/compare/opus-clip-vs-descript/ | Long-to-Shorts clipping / transcript editing | Reported from $15/mo / $24/mo | Virality score unvalidated (claimed) | Own/licensed long-form only; re-hook first 1.5s manually; check Arabic support | CapCut, ffmpeg pipeline | Others' content = copyright risk; AI dub = consent+disclosure |
| SponsorBlock — https://privacytools.io/app/sponsorblock | Crowdsourced sponsor/intro/outro timestamps | Free; DB CC BY-NC-SA reported | ~14k stars reported | Research where sponsor reads sit; keep own skippable segments short/late | Manual timestamping | 🚩 Database NonCommercial — no commercial use without licence |
| Return YouTube Dislike — https://eztoolset.com/return-youtube-dislike-how-to-see-estimated-dislike-counts-in-chrome/ | Estimated dislike ratio | Free OSS | Estimate formula; large error on low-vote videos | Sentiment screen on large old videos only | Own Studio (real data) | Estimates, never cite as counts |
Essence only, no code copied. Defensible stack = Studio A/B + Analytics
API + Data API (free, first-party) + ONE paid outlier tool. No native
Shorts A/B exists — judge Shorts by viewed-vs-swiped + completion.


## Facebook/Meta ads ops + captions (Stage 1/6/7/9/10, checked 2026-12-15 03:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| Meta Ads MCP (official) — https://mcp.facebook.com/ads | Reporting, campaigns, creatives, audiences, CAPI, A/B + lift studies via MCP | No separate Meta price reported; ad spend normal | First-party (a existence); rollout gradual reported | Stage 9/10 official A/B setup/readout; read-only default, approve writes, spending limit | Ads Manager, Marketing API | Proprietary; other businesses need Advanced Access/App Review reported |
| RamsesAguirre777/facebook-ads-library-mcp — https://funcoding.ai/en/mcp/ramsesaguirre777/facebook-ads-library-mcp/ | Self-hosted Ad Library scrape MCP, keyword + URL tools, no token | Free local | Young/unvetted, no stars sourced (c); layout-break + raw fallback documented | Stage 1 census when web Library too manual | Official Ad Library web/API, Apify | MIT reported; scraping Meta ToS/block risk, human rate, essence only |
| soyenriquerocha/claude-ads — https://github.com/soyenriquerocha/claude-ads | Agent audit skill Meta/Google/TikTok ~158 checks, health score, punch list | Free | v2.5.0 reported, no stars sourced (c) | Stage 7/10 pre-launch + weekly audit; findings to PDCA, no auto-apply | Manual QC gates | MIT badge; review install scripts, token never commit |
| TheMattBerman/meta-ads-kit — https://github.com/themattberman/meta-ads-kit.git | Fatigue/winner loop skill, Pixel+CAPI EMQ audit, upload PAUSED | Free | No stars sourced (c); propose/apply safety pattern strong | Stage 10/11 daily fatigue triage template | Official Ads MCP | MIT reported; ads_read minimum, write only approved apply |
| lil-j/meta-ads-mcp — https://github.com/lil-j/meta-ads-mcp.git | Read-only reporting MCP + guarded PAUSED-only writer + placement-preview QA skill | Free local, Meta app needed | Mock-tested reported, no stars (c) | Stage 7/9 placement QA before unpause; read/write split doctrine | Ads Manager preview | Licence unstated in excerpt — verify repo; credentials outside repo |
| hermoso-ai/hermoso — https://github.com/hermoso-ai/hermoso | Self-host marketing platform: library research, creative variants, 16-platform ads MCP paused, HTML→MP4, word captions | Free OSS self-host + API costs | Created 2026-07 reported, no stars (c), broad = audit surface | Stage 1/6/9 reference architecture, borrow module boundaries | Separate point tools | Apache-2.0; 16-platform write = large blast radius, pin/review |
| krillinai/OpenCreator — https://github.com/krillinai/OpenCreator?utm_source=xinthemecom | Translation/dubbing, Whisper, bilingual subs, RTL Arabic reported, SRT export | Free OSS; cloud keys extra | 15,076 stars sourced (b/c popularity, not Arabic accuracy) | Stage 6 AR/EN versioning; proofread Egyptian VO, safe-zone captions | VideoCaptioner, OpenSubs | Apache-2.0; downloader = copyright/ToS risk, disclose AI dub |
| WEIFENG2333/VideoCaptioner — https://github.com/WEIFENG2333/VideoCaptioner | ASR→segmentation→LLM refine→translate→burn, local faster-whisper | Free; some engines API keys | ~16k stars reported secondary (c) | Stage 6 caption chain; LLM refinement essence for Arabic line-breaks | OpenCreator, opencaptions | GPL-3.0 copyleft; Arabic accuracy unevidenced, benchmark first |
| HerRei/local-upscale — https://github.com/HerRei/local-upscale | Offline desktop image/video upscale, per-model licence display | Free local beta | 497 stars sourced (c) | Stage 6/7 non-technical upscale before captions; licence log pattern | Video2X, Real-ESRGAN | AGPL-3.0; each model own licence, 100% zoom proof compare |
| OpenSubs — https://opensubs.app/ | In-browser Whisper, burn MP4 or SRT/VTT/ASS, Arabic fonts claimed | Free, no watermark claimed | No stars sourced (c); Arabic claim vendor-stated | Stage 6 quick Reels caption pass, privacy for unreleased footage | OpenCreator local | AGPL-3.0-or-later reported; proofread every Arabic line |
Essence only, no code copied. Prefer official Meta Ads MCP over unofficial
write agents; borrow propose/apply + PAUSED + placement-QA patterns.
Egyptian-Arabic caption accuracy unevidenced for all — real-VO test gate.

## Engagement / comment / share ops (Stage 1/7/9/10, checked 2026-12-15 04:11)
| Tool | What | Cost | Evidence | Step + settings | Alternatives | License/terms |
|---|---|---|---|---|---|---|
| Meta Business Suite Inbox — https://paperflower.io/guides/meta-business-suite-inbox | FB+IG comments/messages unified, assign/labels/saved replies | Free official | Official (a) | Launch first 2h + sweeps; blocked words AR; saved replies dose-safe | ManyChat, native apps | Official; identical auto-replies = spam/bait risk; never hide legit complaints |
| TikTok Studio + Duet/Stitch/Video-Reply — https://support.tiktok.com/de/account-and-privacy/account-privacy-settings/manage-comments | Comment filters, video-reply, duet/stitch, reuse controls | Free official | Official (a) | Top objection -> video reply <24h; allow reuse ON | IG Remix, YT remix | Permission != ad rights; Spark/UGC needs consent+disclosure; CML music |
| YouTube Studio Community — https://support.google.com/youtube/answer/9482367?hl=en-KH&ref_topic=9257890 | Filters questions/unresponded, pin/heart, AI summary/topics | Free official | Official (a) | Weekly mining; quote audience phrases verbatim | Data API commentThreads (official quota) | AI summary misses dialect/sarcasm; sample raw |
| TikTok Creative Center Top Ads — https://ugcdrop.com/blog/tiktok-creative-center | Top Ads CTR/likes, second-by-second peaks, trends/keywords | Free login fuller | Official sample (a/b) | Pre-script mine 10 category ads; 2s/6s/CTR sorts | Meta Ad Library | Structure only, never copy creative/music |
| Meta Experiments A/B — https://powerads.group/hub/meta-ab-testing-experiments-guide/ | Controlled creative test no overlap, confidence | Ad spend only | Official method (a) | Hook A/B 1 variable >=7d, cost/result primary | Organic 3-hook then promote | Underpowered = false winner; engagement winner may not convert |
| ManyChat comment-to-DM — https://suevu.com/manychat-review/ | Keyword comment -> DM link/price | Free 25 contacts; paid reported $14+/mo | Partner claimed (c) | Transactional CTA only; measure comment->DM->order | Suite automations free | Bait/spam + 24h window rules; viral bill spike |
| Brand24 listening — https://www.aeolists.com/blog/best-brand-intelligence-software-for-startups/ | Mentions, sentiment, share of voice, alerts | Reported $199+/mo | Established, sentiment directional (c) | AR variants/misspellings; report denominator+quotes | Manual, BERTopic | Expensive Egypt SMB; PII handling yours |
| ScrapeCreators comment-mining — https://github.com/ScrapeCreators/social-media-research-skills | Agent skill VOC/objections/exact language | Skill MIT free; API paid unverified | Stars reported (c) | Research sprint public data, sample size stated | Official API+BERTopic | HIGH scraping ToS flag; internal low-volume only |
| BERTopic — https://maartengr.github.io/BERTopic/index.html | Comment theme clustering multilingual | Free OSS MIT ~8k stars reported | Paper+adoption (b) | 500-5k legit-exported comments; label by reading | LLM clustering sampled | VADER English-only, not Arabic sentiment; validate dialect |
| Postiz — https://github.com/gitroomhq/postiz-app | OSS scheduler, first comment, plugs, analytics | Self-host free AGPL; cloud reported $29+ | 42k stars reported (c) | Schedule hero+reply+community; first comment real question | Buffer/Hootsuite | AGPL network clause; cannot read/reply comments |
Essence only. No tool legitimately reveals who saved/shared — aggregate
rates only; vendor promising identities = scraping/ToS violation, reject.

## Competitor analysis tools (2026-12-15 05:11 EET)
Free first: LinkedIn Ad Library (B2B census, EU impressions only,
https://www.linkedin.com/help/lms/answer/a1517918), Metricool free
(5 rival profiles, https://metricool.com/metricool-vs/), Visualping
free (5 pages rival price/offer watch, https://visualping.io/pagecrawl-alternative),
Google Trends for share of search (same-window sets only).
Paid, verify Egypt coverage in trial before buying: GetHookd (Meta
only, run-time sort, from $29/mo reported), Atria (Meta+TikTok library,
Core $129/mo annual reported, prices conflict across reviews),
Share of Searching/Croft (£500/yr single, Binet method), Similarweb
(from $199/mo reported, modelled estimates not measurement), SpyFu
(paid-search history, prices conflict $39-59 Basic), Awario (social
listening from $29/mo annual reported). All spend/click figures from
spy tools are vendor estimates — label, never present as fact.
Repos studied (essence, attribution, no code copied): 
dansugc/reverse-engineer-marketing (MIT, evidence-cited teardown),
dgtlmoon/changedetection.io (Apache-2.0 + commercial licence file —
read before service use; self-host rival page watch),
meka-im/google-trends-for-agent (MIT, share-of-search CLI; unofficial
endpoints, ToS caution), thatrebeccarae/claude-marketing (MIT,
Competitor Ads Analyst scoring), kostja94/marketing-skills (MIT,
separate evidence collection from judgement). Scraping ad libraries
violates platform ToS even when data is public — official libraries
are the safe route; creative copyright stays with its owner.

## Visual science tools/repos (2026-12-15 06:11 EET)
Saliency second opinions (Stage 4/7, prediction != proof): TranSalNet
https://github.com/LJOVO/TranSalNet (transformer heatmap; MIT reported
via MediaAttention table — verify LICENSE before commercial use;
weaker on text-heavy posters CC 0.496 reported, compare vs UNISAL);
SUM https://github.com/Arhosseini77/SUM (WACV 2025, conditional incl.
commercial imagery; licence unverified repo-wide — read LICENSE,
GPU/NVCC likely); MSI-Net
https://huggingface.co/alexanderkroner/MSI-Net/blob/main/README.md
(MIT confirmed, SALICON free-viewing — natural images, not ads).
Two models agreeing = higher confidence; disagreeing = squint test.
Paid: Attention Insight (from EUR29/mo reported, vendor accuracy
claims c-grade, not peer-reviewed; check terms before uploading
unreleased creative) https://www.exploreai.directory/tools/attention-insight
Contrast: WebAIM checker (free, hex pairs, AA 4.5/3)
https://webaim.org/resources/contrastchecker/?fcolor=000&bcolor=fff ;
Colour Contrast Analyser CCA (free desktop eyedropper on actual
frame pixels + colour-blind sim, GPL-3.0)
https://vispero.com/colour-contrast-analyser/ ; Adobe Leonardo
(generate palette FROM target ratio 3/4.5/7, Apache-2.0, deps apca-w3/
colorparsley licence caution) https://github.com/adobe/leonardo .
Explore only: Coolors (free/Pro reported, verify price; final pairs
re-checked in WebAIM/Leonardo) https://veravix.com/coolors-pro-pricing/ ;
Fontjoy (free Latin pairing; NOT for Arabic font choice — verify
Arabic support per font) https://www.webdesignawards.io/tools/fontjoy .
Safe-zone overlay PNG 1080x1920 free
https://www.thumbcrafted.com/safe-zone-overlay — organic measurements
LIGHTER than paid Meta 14/35/6; for ads always take the stricter.
Upscale/restore cautions: Upscayl https://github.com/upscayl/upscayl
(AGPL-3.0, some bundled models non-commercial reported, invents
detail — thumbnails/posters only, never product label/claim);
GFPGAN https://github.com/TencentARC/GFPGAN (README Apache-2.0 but
LICENSE excludes StyleGAN2 NVIDIA non-commercial + DFDNet CC BY-NC-SA
reported — not commercially clean; CodeFormer NTU S-Lab =
non-commercial only). Face restore: blend 60-75% + grain, identity QC,
never on testimonial/claim imagery. Essence only, no code copied.

## Offer / pricing tools (2026-12-15 07:11)
- pricesensitivitymeter (R, Van Westendorp WTP survey: optimal price
  point/range; MIT licence per CRAN PDF; free) — run BEFORE setting
  anchor/tiers https://debian.muug.ca/mirror/mirror/cran/web/packages/pricesensitivitymeter/pricesensitivitymeter.pdf
- GrowthBook (A/B price/offer tests, flags; Starter free <=3 users,
  Pro $40/seat/mo reported, open-source self-host free; re-verify)
  https://www.growthbook.io/pricing
- Evan Miller A/B sample-size calculator (free; prevents underpowered
  price tests/peeking) https://www.evanmiller.org/announcing-evans-awesome-ab-tools.html
Workflow: WTP survey -> tier/default design -> powered A/B -> margin
check. No tool output overrides Gate 26 honesty checks.

## Ad-prompting tools/repos (2026-12-15 09:11 EET)
Already registered, not duplicated: ComfyUI (GPL-3.0), Langfuse (MIT
except ee/), Promptfoo (MIT), Real-ESRGAN (BSD-3). New:
- DSPy https://github.com/stanfordnlp/dspy — MIT, ~39.5k stars reported,
  free + token cost; signatures/modules optimized against a metric
  (BootstrapFewShot ~10 examples, MIPROv2 200+ reported); overfits a weak
  metric — build the eval first. Alt: Langfuse experiments, DeepEval.
- DeepEval https://github.com/confident-ai/deepeval — Apache-2.0, ~20.2k
  stars reported, free + judge tokens; pytest-style golden cases, G-Eval/
  DAG rubrics (hook, claims, CTA, Arabic dialect); LLM judge is
  non-deterministic — deterministic checks stay for price/dose/name.
- InvokeAI https://github.com/invoke-ai/InvokeAI — Apache-2.0, ~29.4k
  reported, free local; layered canvas, regional prompting, PSD export
  for designer revisions; model licences separate from app licence.
- IP-Adapter https://github.com/tencent-ailab/IP-Adapter — Apache-2.0
  reported, ~6.7k reported; image-prompt reference for product/style/
  character, tune weight fidelity vs editability; base model + encoder +
  FaceID licences checked separately; rights clearance still yours.
- InstantID https://github.com/InstantID/InstantID — code Apache-2.0
  reported BUT checkpoints research-only + InsightFace models
  non-commercial reported: NOT commercially clean by default; paid ads
  only with licences + explicit likeness consent. Alt: IP-Adapter FaceID
  (check), PhotoMaker, character LoRA.
- WhisperX https://github.com/m-bain/whisperX — BSD-2, ~26.8k reported,
  free local; word-timed captions/diarization; verify Egyptian Arabic
  alignment on real VO before trusting timings; pyannote terms gated.
- rembg https://github.com/danielgatis/rembg — MIT code, ~26.2k reported,
  free local; product/person cutouts; DEFAULT BRIA RMBG-2.0 model is not
  MIT and reportedly needs paid commercial agreement — pin a commercially
  cleared BiRefNet variant + licence in the production log.
Essence only, no code copied; star counts reported, re-verify licences
before commercial use.

### Prompt orchestration & eval
- DSPy https://github.com/stanfordnlp/dspy — MIT ~39.5k★ reported; programmatic prompt optimization against metrics; cost = model tokens; step: pre-production copy/script tuning. Caution: overfit risk.
- Langfuse https://github.com/langfuse/langfuse — MIT core ~38.6k★; prompt registry + traces + dataset eval; host free or cloud paid. Caution: ee/ folders separate terms.
- DeepEval https://github.com/confident-ai/deepeval — Apache-2.0 ~20.2k★; pytest-style LLM QA gate for hooks/scripts/claims; cost tokens. Caution: calibrate judges.

### Generation & control
- ComfyUI https://github.com/Comfy-Org/ComfyUI — GPL-3.0 ~151k★; node-graph workflows, product/reference conditioning, ControlNet/IP-Adapter, upscales; free. Caution: models/custom nodes licence separate.
- InvokeAI https://github.com/invoke-ai/InvokeAI — Apache-2.0 ~29.4k★; layered canvas, regional prompts, inpaint/export PSD; free. Caution: loaded models licence varies.
- IP-Adapter https://github.com/tencent-ailab/IP-Adapter — Apache-2.0 ~6.7k★; image reference prompting for product/character consistency; weight controls fidelity vs edit. Caution: rights clear reference.
- InstantID https://github.com/InstantID/InstantID — research/R&D; single-photo identity; non-commercial InsightFace dependency—licence check required.

### Media ops
- Real-ESRGAN https://github.com/xinntao/Real-ESRGAN — BSD-3 ~37k★; final still upscale/restoration; free. Caution: synthesizes texture, can blur text/logos.
- WhisperX https://github.com/m-bain/whisperX — BSD-2 ~26.8k★; word-timed captions + diarization; free. Caution: Arabic word alignment verify.
- rembg https://github.com/danielgatis/rembg — MIT ~26.2k★; product/person cutouts; select BiRefNet for commercial; default BRIA model needs paid licence.

## TikTok research tools (2026-12-15 10:11 EET)
Already registered, not duplicated: davidteather/TikTok-Api (MIT),
yt-dlp (Unlicense). New:
- SamuelZ12/research-sources (rsrc) https://github.com/SamuelZ12/research-sources
  — MIT, free, no API keys; reads TikTok search/video/comments via own
  signed-in session for agent research. Unofficial route: TikTok ToS
  restricts automated access, account-limit risk stated by author —
  own account, low volume, research only, never mass-scrape/repost.
- ScrapeIO case-studies https://scrapeio.com/case-studies — measured
  same-day API comparison of 10 brands (median views/engagement);
  use as benchmark method (median + likes/video), verify figures
  before quoting; commercial tool, pricing not verified this hour.
Workflow: rsrc/Creative Center Top Ads scout -> median-benchmark vs
competitors -> Spark only organic-proven -> Gate 29 check.

## Customer-psychology / behavioural testing tools (2026-12-15 11:11 EET)
Repos (essence only, licences as reported — re-verify before commercial use):
- jsPsych https://github.com/jspsych/jsPsych — MIT; browser experiments
  (first impression, message recall, hook/CTA reaction time, A/B creative).
- lab.js https://github.com/felixhenninger/lab.js — library Apache-2.0,
  builder AGPL-3.0 caution; visual study builder for non-coders.
- oTree https://github.com/oTree-org — MIT-adapted + cite paper; pricing/
  trust/social-proof interactive experiments, willingness-to-pay.
- GrowthBook https://github.com/growthbook/growthbook — open-core, bulk
  MIT, Enterprise folders separate; CUPED/sequential/Bayesian/SRM checks.
- PostHog https://github.com/PostHog/posthog — MIT core, ee/ Enterprise;
  A/B + session replay + surveys (why variant won, not only that it won).
- Formbricks https://github.com/formbricks/formbricks — AGPLv3 core,
  SDKs MIT; VoC surveys on landing page (message clarity, objections).
- PsychoPy — GPL-3.0 caution, internal research only, do not embed in
  closed product; precise-timing attention/recall tests (jsPsych lighter).
- vasilyu1983/AI-Agents-public https://github.com/vasilyu1983/AI-Agents-public
  — MIT reported; 16 behavioural primitives each with misuse boundary —
  structure taken with attribution, content rewritten in repo voice.
- deceptive.design https://deceptive.design/llms.txt — dark-pattern
  catalogue (licence unknown: checklist only, never copy text); every
  psychology lever gets a named red line in Gate 30.
Tools:
- Microsoft Clarity https://clarity.microsoft.com/pricing — free forever
  reported; heatmap/replay/rage+dead clicks = post-launch friction audit.
- Lyssna https://www.lyssna.com/pricing/ — free tier reported; five-second/
  first-click/preference tests before production.
- Prolific https://www.prolific.com/customer-success-hub — participant
  panel, no subscription reported; Egypt/Arabic coverage unverified — check.
- Conjointly https://conjointly.com/blog/gabor-granger-or-van-westendorp/
  — Van Westendorp/Gabor-Granger/conjoint pricing; stated WTP overstates
  paid ~21% (meta reported) — treat as ceiling; verify pricing page.
- Wynter https://wynter.com/ai-info-page — B2B message testing, expensive
  reported; ClosaSales-type use only, not Egypt B2C.
- Fomo (social-proof notifications) — real purchase events ONLY; any
  invented notification = fake social proof, banned by Gate 30.
Workflow: Lyssna 5-second -> jsPsych/lab.js message test -> Clarity
friction audit -> GrowthBook/PostHog disciplined A/B -> Formbricks VoC.

## AI video directing tools/repos (2026-12-15 12:11 EET)
- Runway Act-Two — performance capture from filmed actor (reported
  5 credits/s, Standard+); Aleph 2.0 — verb+target edit pass on footage.
  https://help.runwayml.com/hc/en-us/articles/42311337895827-Performance-Capture-with-Act-Two
- Kling VIDEO 3.0 Elements + multi-shot; Hailuo bracket camera commands;
  Seedance native multi-shot; Pika Pikaframes keyframes (via fal, paid);
  Higgsfield Cinema Studio optics-as-settings (paid); Luma Ray3 Draft
  Mode + HDR EXR. Verify current limits/prices in-app before quoting.
- Local/free: Wan2.2 (Apache-2.0) https://github.com/Wan-Video/Wan2.2 —
  previs + LoRA lock on own GPU; LTX-2 (Community License, free below
  reported $10M revenue) https://github.com/Lightricks/LTX-2 — joint
  audio-video; HunyuanVideo-1.5 — EU/UK/S.Korea EXCLUDED by license,
  territory gate; ComfyUI LTX workflows https://docs.comfy.org/tutorials/video/ltx/ltx-2-5
- Finishing: Topaz Video (paid; Proteus/Iris/Gaia by defect)
  https://docs.topazlabs.com/video-ai/filters/enhancement · Adobe
  Generative Extend (Creative Cloud) · MuseTalk lip-sync repair (MIT)
  https://github.com/TMElyralab/MuseTalk · sync. dubbing->lip-sync
  (free tier reported, steps billed separately) https://sync.so/docs/web-app-guides/dubbing-ui
- QC/provenance: VBench-2.0 dimensions https://arxiv.org/abs/2503.21755 ·
  EvalCrafter fixed test-set https://arxiv.org/pdf/2310.11440 · C2PA
  Content Credentials https://c2pa.org/a-new-implementation-guide-for-content-credentials/
Workflow: local draft (Wan/LTX/ComfyUI) -> hero API shots (Veo/Kling/
Runway) -> performance/fix pass (Act-Two/Aleph) -> lip-sync repair
(MuseTalk/sync.) -> upscale by defect (Topaz) -> C2PA export.

## Marketing-plan / templated production tools (2026-12-15 13:11 EET)
- Vercel Satori (MPL-2.0, ~14.2K stars reported) — HTML/CSS -> SVG -> PNG,
  no browser; one coded ad template -> hundreds of size/price/hook variants,
  deterministic + version-controlled. Test Arabic RTL shaping before relying.
  https://grasppy.com/radar/repo/vercel/satori/
- Remotion (source-available licence, NOT open source; ~70-79K stars
  reported, conflicting) — video as React components, data-parameterised
  batch renders. Free for individuals/companies <=3 people reported; larger
  teams pay per seat/render (verify current pricing). Team size = licence gate.
  https://www.stork.ai/en/remotion
- CausalPy (Apache-2.0, PyMC Labs, 1.0.0rc1 reported) — synthetic control,
  geo lift, DiD, ITS in Python; complements GeoLift/CausalImpact when
  randomisation impossible. https://pypi.org/project/CausalPy/1.0.0rc1/
- ChannelAttribution (GPL-3, CRAN) — Markov k-order multi-touch attribution
  (removal effect). Attribution != incrementality: use for digital split,
  MMM/geo for causal decisions. GPL: use as tool, no code copy into MIT repo.
  http://cran.auckland.ac.nz/web/packages/ChannelAttribution/index.html
- Penpot (MPL-2.0, 63,451 stars reported) — open-source self-hostable
  Figma alternative; brand master/design tokens in open tool, export to code.
  https://reporadar.spreix.com/repos/penpot/penpot
- clvkit (BSD-3 reported) — BG/NBD + Gamma-Gamma CLV, validated vs published
  Fader/Hardie estimates; explicit margin. NOTE: classic `lifetimes` lib
  archived 2024-06-28 — tutorials using it are stale.
  https://pypi.org/project/clvkit/0.1.1/
- PyMC-Marketing update: PIE module (alpha reported) predicts incrementality
  for untested campaigns from measured-campaign corpus (Bayesian BART).
  https://github.com/pymc-labs/pymc-marketing
- Essence-only (grade c, attribution): YonasValentin/personal-brand-ops
  (MIT) personal-brand->clients frameworks; mayanthacreates/
  marketing-frameworks-skill evidence-rated frameworks (licence unverified —
  check before use); ArnavPuri/designskills (MIT, 28 stars) draft-cheap ->
  contact-sheet -> winner-expensive pattern; 1749-io/simba-mmm proprietary
  (All Rights Reserved) — no-code MMM UX lesson only, zero code.
Workflow: plan (brand:activation + CEPs) -> Satori/Remotion templated
variants -> CausalPy/GeoLift incrementality -> MMM (Meridian/PyMC) ->
clvkit LTV:CAC -> Penpot brand master.

## Visual framing / design tools (2026-12-15 14:11 EET)
- TranSalNet (MIT reported, verify licence file) — saliency heatmap
  pretest, CC 0.608/NSS 1.25 in MediaAttention benchmark; DeepGaze scores
  higher but NO licence = research only, never commercial. UNISAL
  Apache-2.0 alternative. https://github.com/LJOVO/TranSalNet
- smartcrop.js (MIT) — content-aware crop (edges/skin/saturation/thirds)
  for 1:1/4:5/9:16 variants; add face box as boost.
  https://github.com/jwagner/smartcrop.js
- sharp/libvips (Apache-2.0/LGPL) — batch resize/crop, strategy
  `attention` for faces, `entropy` for product detail; safe-zone overlays.
  https://github.com/lovell/sharp
- culori (MIT) OKLCH palette/DeltaE + Adobe Leonardo (Apache-2.0, but
  apca-w3/colorparsley deps restrict closed/non-web embedding) —
  contrast-target palettes WCAG+APCA. Gate: text >=4.5:1, large >=3:1.
  https://discovergit.app/repo/danburzo/culori ·
  https://deepwiki.com/adobe/leonardo/2-packages
- NanoThumbnail (MIT code, needs paid Gemini API key) — feed preview +
  safe-zones + Test & Compare export 1280x720 <2MB; fork variant, change
  one variable. https://github.com/yoanbernabeu/NanoThumbnail
- rembg (MIT code) WARNING default BRIA RMBG-2.0 = CC BY-NC non-commercial;
  explicitly select `birefnet-general`/`u2net` for ads.
  https://github.com/danielgatis/rembg · BiRefNet (MIT, avoid unlicensed
  DIS5K checkpoint) https://github.com/ZhengPeng7/BiRefNet
- Real-ESRGAN (BSD-3) 4x upscale rescue; Upscayl AGPL-3.0 internal only.
  Never upscale garbled Arabic text into fake legibility — re-set type.
  https://github.com/xinntao/Real-ESRGAN
- Fontora (MIT code, fonts OFL/Apache per family, verify Arabic support)
  variable-font specimens/pairings. https://github.com/KurutoDenzeru/fontora
Workflow: rembg/BiRefNet cutout -> sharp attention crops -> Leonardo/culori
contrast gate -> TranSalNet heatmap -> NanoThumbnail safe-zone/feed preview.

## Character consistency / persona tools (2026-12-15 15:11 EET)
Licence lesson: code licence != weights licence != output licence !=
likeness/voice rights. Traps live in weights and free tiers.
- Flow Ingredients / Kling Elements / Runway References+Act-Two —
  saved character per shot; free tiers watermarked/non-commercial
  (Kling Basic, Flow free); paid = commercial, verify plan terms.
  Kling reported identity-strongest for series; Flow cheapest tests.
  https://hyperframes.studio/blog/ai-video-generator-character-consistency
- Midjourney Omni Reference (--oref/--ow; legacy --cref/--cw) — stills/
  mascot exploration; >$1M-revenue companies need Pro/Mega to own
  outputs; public by default, Stealth Pro/Mega only.
- IP-Adapter Plus-Face (Apache 2.0 weights) — commercial-safe local
  identity in ComfyUI, weight ~0.8, clean face crop. Do NOT confuse
  with FaceID. https://iimagined.ai/blog/ip-adapter-face
- TRAP: InstantID / PuLID / IP-Adapter-FaceID — InsightFace face models
  + checkpoints research/non-commercial only. No paid ads without
  written licences. https://iimagined.ai/blog/instantid
- TRAP: FLUX [dev] family incl. Kontext [dev], [klein] 9B + derived
  LoRAs = non-commercial without BFL licence/API. SAFE: FLUX.1
  [schnell], FLUX.2 [klein] 4B = Apache 2.0.
  https://help.bfl.ai/articles/9272590838-self-serve-dev-license-overview-pricing
- Character LoRA: ai-toolkit (MIT, ~12.7K stars reported) / kohya
  sd-scripts (mostly Apache) — LoRA inherits base terms; train on
  SDXL OpenRAIL or Apache bases; 15-30 captioned images, unique
  trigger, caption what varies. https://www.gstars.dev/repo/ostris/ai-toolkit
- ElevenLabs voice persona — free = non-commercial forever (even after
  upgrade); paid = commercial; clone only with documented consent;
  stock avatars barred from health claims.
  https://theaivideoreport.com/elevenlabs-commercial-license/
- HeyGen avatar presenter — free personal/non-commercial; budget
  credits/minute by avatar tier, not headline price.
  https://adtoolbench.com/guides/heygen-pricing
- Rive rigged mascot state machines — runtimes royalty-free, free
  exports splash-screened; paid seat for clean ad output. SparkToro
  audience-persona research (Persona Builder, Business plan).
Repos studied (essence, licence): ComfyUI GPL-3.0 node-graph =
reproducible character workflows; tencent-ailab/IP-Adapter Apache 2.0
separate conditioning per identity element; ostris/ai-toolkit MIT
character as versioned config+dataset; omnichar/ComfyUI-Omnichar
GPL-3.0 (146 stars, young) .char file = portable licensable character
sheet standard. https://github.com/omnichar/ComfyUI-Omnichar
Workflow: SparkToro persona -> Midjourney/IP-Adapter stills -> LoRA or
Ingredient/Element lock -> Flow/Kling/Runway shots -> ElevenLabs voice
ID locked in character sheet -> Rive states for web/app reuse.


## YouTube research / packaging tools (2026-12-15 16:11 EET)
Licence lesson: tool licence != content rights. Metadata/caption
research is not permission to re-upload; downloading violates
YouTube ToS except via provided features.
- yt-dlp (Unlicense, free) — competitor teardown without video:
  --skip-download --write-subs --write-auto-subs --write-info-json;
  needs ffmpeg to merge streams. https://github.com/yt-dlp/yt-dlp
- youtube-transcript-api (MIT, free) — transcript by video ID incl.
  auto-captions/translation; undocumented endpoint, cloud IPs blocked,
  run locally + cache. https://github.com/jdepoix/youtube-transcript-api
- video-watch (MIT, young repo) — local transcript + sound map +
  timestamped frames for agent analysis; pin version.
  https://github.com/AAyberkU/video-watch
- VidHoist (GPL-3.0) — RTL-first Arabic UI, search clips by spoken
  words; copyleft, internal use. https://github.com/sagheerys/vidhoist
- Native first: Studio Trends (Top searches/Content gaps), Test &
  Compare (long-form), Shorts series custom thumbnails, auto-dub
  manual review, edited SRT captions — all free, eligibility-gated.
Workflow: Trends gap -> title/thumbnail concepts -> publish with
captions + series/playlist + related video -> retention key moments
-> transcript teardown of winners (yt-dlp/transcript-api) -> next cut.

## Facebook research / commerce tools (2026-12-15 17:11 EET)
- Meta Ad Library (free, no login) — keyword/advertiser, country =
  delivery country; no spend/results for normal commercial ads
  outside EU/UK. Longevity = proxy, not proof of profit.
  Guide: https://getscaleforge.com/blog/facebook-ad-library-guide
- proxy-intell/facebook-ads-library-mcp + the-baweja/competitor-ad-spy
  (MIT) — already registered in competitor-analysis source bank;
  min_duration_days=90 winner filter, template-first teardown.
- meta-ads-collector (PyPI, free) — reverse-engineered GraphQL,
  ToS/rate risk; prefer official Library/API. Essence only.
  https://pypi.org/project/meta-ads-collector/1.4.2/
- Buffer benchmarks (free page) / Socialinsider benchmarks (paid
  tool, free reports) — median reach/engagement by tier+format;
  vendor samples, directional for Egypt.
  https://buffer.com/social-media-benchmarks/facebook
- Click-to-WhatsApp (Meta native) — Egypt: reply <=24h opens free
  window up to 7d reported; marketing template $0.0644/msg reported
  1 Oct 2026; opt-in required. Staff reply SLA before launch.
Workflow: Ad Library longevity scan -> teardown winners -> FB hero
120-180s + save/group/CTWA design -> publish, judge shares+comments+
saves/1k views vs own median -> scale distinct concepts only.

## Competitor intelligence tools/repos (2026-12-15 18:11 EET)
Prices/stars from search snippets Nov-Dec 2026, verify before buying.
- Foreplay $59/mo, Workflow $175 (Spyder competitor tracking gated);
  Atria Core $159/$129 annual reported; MagicBrief CLOSED 31 Jul
  2026 reported, team to Canva Grow — do not buy, export swipe files.
  https://www.foreplay.co/swipe-file
- BigSpy free FB-only, Growth $159 multi-network; Minea $49
  ad->product->shop->supplier; PiPiAds $49 promo TikTok-first
  credits; AdSpy $149 Meta depth; PowerAdSpy breadth paywalled.
  Egypt/TikTok Shop coverage unverified — test before paying.
- SpyFu $39 search-ad history; Semrush AdClarity, Similarweb Ad
  Intelligence, MediaRadar, Adbeat, Sensor Tower (apps), Motion
  (creative tagging) — all spend/traffic modelled estimates.
- Repos/actors (essence, licence/ToS check, no code copied):
  apify/awesome-skills apify-ads-intelligence router (312 stars
  claimed) routes Meta/Google/TikTok/LinkedIn/X actors;
  harshmaur + kyamasam Meta Library scrapers (Apify paid / OSS
  PyPI, HTML-breakage + Meta ToS risk); Efesngl TikTok Creative
  Center scraper (Top Ads sample, not census);
  yun87457-web/google-ads-transparency-mcp (no licence declared —
  do not copy); ralf9090/adpulse-competitor-ad-spy (MIT claimed,
  ad+landing teardown, verify). NiubiGEO Apache-2.0 AI-answer
  brand visibility. Scraping = ToS/breakage risk; official
  libraries first, low volume, public data only.
Workflow: official libraries census -> Foreplay/Atria boards
(export quarterly) -> SpyFu/AdClarity estimates labelled ->
logo-swap + proof-file + commerce-step teardown -> 6 gap angles.

## Engagement measurement tools/repos (2026-12-15 19:11 EET)
- Buffer benchmarks free / Socialinsider free reports (paid tool) —
  median engagement by format; vendor samples, label denominator.
  https://buffer.com/resources/state-of-social-media-engagement-2026/
- EDO Super Bowl ranker (free page) — engagement multiple vs median
  ad; predictive TV outcomes, preliminary. https://www.edo.com/resources/super-bowl-lx-top-ads
- SocialPulse (open-source, AAAI paper) — BERTopic+VADER+bot
  detection comment sensemaking; Reddit-first, licence check.
  https://birkelbachs.github.io/pdf/SocialPulse.pdf
- social-mcp (MIT claimed) — read-only YT/IG engagement, outlier vs
  median, top comments; never posts. Verify before install.
  https://glama.ai/mcp/servers/nilaydatta1234/mcp-social-tools
- Native first: IG sends/reach + saves, TikTok shares/saves, YT
  comments/heart/pin — free, account-owner only.
Workflow: share object brief -> publish -> unique-reply rota 2h ->
per-1k split + stance sample -> UGC repost with consent -> next cut.

## Offer/pricing/closing tools+repos (2026-12-15 20:11 EET)
Prices vendor-claimed Dec 2026 snippets, verify before buying.
- sellX Egypt landing+COD+WhatsApp confirm+Pixel/CAPI: free 30
  orders/mo, 499-1,999 EGP/mo claimed, 0% commission claimed;
  no independent reviews found. https://sell1x.com/en
  Alt Thikaa WhatsApp bot Egypt $9.99/mo claimed.
  https://thikaa.com/whatsapp-chatbot-egypt?lang=en
- Paymob Egypt checkout cards/wallets/cash/BNPL (valU/Souhoola/
  Aman/Forsa reported): Egypt price NOT published currently
  reported Nov 2026, older 2.75%+3 EGP unverified — written quote
  before pricing. https://paymentreview.com/reviews/paymob/
- Sympl Egypt BNPL 3-5 payments any bank card, no application:
  limits/fees conflicting reports (300-30,000 EGP, service fee
  100-200 EGP at IKEA Egypt reported) unverified; bundle-only for
  130-250 EGP products. https://akta.pro/company-profiles/0002pfe/sympl
- Intelligems Shopify price/offer A/B, profit/visitor, server-side
  price: $69-349+/mo, price testing excluded from trial, 3mo min
  reported; 4.8/5 ~204 reviews reported.
  https://apps.shopify.com/intelligems?surface_intra_position=1&
- Repos: coreyhaines31/marketingskills pricing/offers/paywalls
  (MIT, ~66k stars, already in SOURCES/ad-prompting bank; sponsored
  mentions labelled); growthbook price-test QC SRM/sticky/CUPED
  (already above, enterprise dirs commercial); shawnpang/
  startup-founder-skills LAER+4 closes (MIT ~400 stars, stale
  Mar 2026 reported) https://github.com/shawnpang/startup-founder-skills
Workflow: offer stack -> landing all-in price -> COD/BNPL checkout
-> WhatsApp confirm <=5min -> same-day recap -> price test only
with SRM+sticky assignment+profit/visitor.

## PDCA/quality/verification tools (2026-12-15 21:11 EET)
Prices vendor-claimed/reported Nov-Dec 2026, verify before buying.
- DV vs IAS verification: IVT/viewability/suitability, MRC-accredited
  SIVT; no public rate card, ~$0.07/1k DV avg fee FY2025 reported.
  Programmatic/CTV scale only — overkill Meta/TikTok native Egypt SMB.
  https://aboutmartech.com/blog/ias-vs-doubleverify-vs-human/
- CreativeX CQS / VidMob: machine QC score vs brand/channel rules,
  Quality-Spend %; quote-only enterprise. Essence: encode our gates
  machine-checkable + one score in PDCA log; 74% ROAS vendor claim (c),
  score ≠ performance prediction (vendor admits).
  https://hawky.ai/blog/best-creative-testing-tools
- Zappi Amplify pretest ~$2,500-5,000/test reported, n=400; Swayable
  RCT exposed-vs-control ~24h, quote-only. Hero film only; Egypt/
  Arabic panel+norms UNVERIFIED both — confirm before spend.
  https://www.swayable.com/insights/frequently-asked-questions/
- Statsig free 2M events/mo, Pro $150/mo reported Dec 2026; sequential
  + CUPED auto. Eppo/Datadog $450/exp/mo reported — copy stats bar,
  don't buy solo. Export registry to repo (ownership churn).
  https://aboutmartech.com/blog/best-ab-testing-experimentation-tools-marketing-teams/
- axe-core MPL-2.0 free WCAG CI gate landing pages (~57% auto-found
  vendor claim, manual Arabic order/contrast still needed);
  Subtitle Edit/Aegisub caption CPS QC free (>20 CPS flag, English
  norm — validate Arabic CPS with Egyptian readers; licence reports
  conflict, verify LICENSE before redistribution).
  https://github.com/dequelabs/axe-core
- QCTools free GPLv3/BSD-3 video QC (freeze/black/loudness/range) +
  ffprobe/ebur128 asserts vs spec LUFS written in brief, never assumed.
  https://raw.githubusercontent.com/bavc/qctools/master/README.md
- Great Expectations Apache-2.0 data tests nightly on leads/spend
  (GX Cloud shut down reported — self-host, pin version); Evidently
  drift Apache-2.0 (Cloud discontinued, self-host only); Uptime Kuma
  MIT ~95k stars monitor landing/order links, alert Telegram/WhatsApp.
  https://panoply.io/tools/great-expectations-gx/pricing/
Workflow: spec targets -> machine QC score + axe + caption CPS +
ffprobe/QCTools -> hero pretest (causal > norms, panel verified) ->
uptime monitor links -> data checks before readout -> sequential+
CUPED readout -> DV/IAS only programmatic scale -> PDCA log.

## Ad-prompting tools/repos (2026-12-15 22:11 EET)
- ComfyUI-Prompt-Enhancer (repo, licence per weights): local GGUF VLM
  expands brief -> model-native prompt (Qwen PE / MiniMax H3 refs).
  https://github.com/xiaowuapple-pixel/ComfyUI-Prompt-Enhancer
- ComfyUI-ShotWorkspace (experimental 0.2.0): storyboard -> reviewed
  shot plan + reference prep inside ComfyUI; authoring != generation.
  https://github.com/ai2764/ComfyUI-ShotWorkspace
- ComfyUI-MiniMaxH3-Prompt-Writer (MIT): brief+refs -> timed prompt,
  history/queue; strip metadata before sharing, remote API = assets leave.
  https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer
- 1-photo->3-video ComfyUI workflow: keyframe plates then 3-model fan-out
  by shot role; API/credit cost per model unverified — test low-res.
  https://dev.to/wyun100/turn-1-product-photo-into-3-vertical-tiktok-shop-reels-ad-videos-in-parallel-with-comfyui-13gd
Workflow: brief+facts vault -> plate lock -> model-dialect prompt ->
low-res single-variable retries -> editor composites CTA/price/Arabic.

## TikTok LIVE / hook / caption / Arabic-sentiment tools (2026-12-15 23:11 EET)
- zerodytrash/TikTok-Live-Connector (AGPL-3.0, 2,383 stars read
  2026-12-15): unofficial LIVE chat/gifts/viewer timeline for own
  LIVE objection mining; reverse-engineered, NOT production-ready,
  ToS risk, never share session credentials with signing services.
  https://github.com/zerodytrash/TikTok-Live-Connector
- nglmercer/TikTools-app (MIT, 29 stars): desktop LIVE moderator
  view, points/rankings, OBS overlays; trial own LIVE only,
  automation must never fake engagement.
  https://github.com/nglmercer/TikTools-app
- shixinzhang/tiktok-viral-hooks (CC BY-NC-SA badge): daily hook
  teardowns, pattern names/structure only — NON-COMMERCIAL, do not
  copy templates/transcripts into ads or this repo.
  https://github.com/shixinzhang/tiktok-viral-hooks
- 0xpratzyy/dissect (MIT, 66 stars): frame-accurate hook blueprint
  (first-3s sheet, cuts, text boxes, beat grid) + rebuild score;
  yt-dlp download = ToS/copyright risk, own/licensed study only.
  https://github.com/0xpratzyy/dissect
- tmoroney/auto-subs (MIT, ~4.6K stars reported): on-device
  word-timed captions into Resolve/Premiere/AE + SRT; GATE: prove
  Egyptian Arabic + RTL before ad use. https://tom-moroney.com/auto-subs/
- CAMeL-Lab CAMeLBERT-DA sentiment (Apache-2.0 model): dialectal
  Arabic comment sentiment; old Twitter-era data — validate on
  Egyptian TikTok comments, aggregate only, hand-read sarcasm sample.
  https://huggingface.co/CAMeL-Lab/bert-base-arabic-camelbert-da-sentiment/blob/main/README.md
- Viewlify MCP / Crawlora tiktok-research / HasData tiktok-shop-mcp
  (MIT clients, 1-star/young, paid scraping APIs reported): trend/
  sound/Shop research; Egypt coverage unproven, US Shop only for
  HasData — test before paying, ToS risk labelled, keys in env only.
  https://serverdex.io/server/io-github-benjaminb10-viewlify
  https://www.corpusiq.io/docs/hermes/skills/catalog/crawlora-skills-setup
  https://ai.tn/mcp/com-hasdata--tiktok-shop
Workflow: listening log -> creator waves -> Spark winners ->
search/messaging conversion -> LIVE objection mining -> next hook.

## AI video directing tools (2026-12-16 01:11 EET)
- lllyasviel/FramePack — endpoint-first anti-drifting I2V, minute-long
  on ~6GB VRAM; code Apache-2.0, HunyuanVideo weights licence separate.
  Workflow: lock final frame -> generate toward it -> drift QC/section.
  https://github.com/lllyasviel/FramePack
- ali-vilab/VACE (Wan2.1-VACE 1.3B/14B, Apache-2.0) — reference-to-video
  + video-to-video + masked edit composed in one pass; swap prop/wardrobe
  in real plate, expand aspect. Free/local, 8-24GB+ VRAM reported.
  https://github.com/ali-vilab/VACE
- KwaiVGI/LivePortrait — driving-video portrait animation, stitching +
  eye/lip retargeting; MIT code, InsightFace detectors NON-COMMERCIAL —
  swap detector before paid ads. https://github.com/KwaiVGI/LivePortrait
- antgroup/echomimic_v2 — audio+hand-pose half-body presenter from one
  still + locked VO (Apache-2.0 code; verify weights + Arabic lip-sync).
  https://github.com/antgroup/echomimic_v2
- SkyworkAI/SkyReels-V2 — diffusion-forcing long takes/extension;
  Skywork Community Licence (not OSI), read commercial terms first.
  https://github.com/SkyworkAI/SkyReels-V2
- Google Gemini Omni Flash — conversational editing + multimodal
  referencing, reported $0.10/s; edit-loop pricing, Flow/API surfaces.
  https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni-flash-nano-banana-2-lite/
- Meta Movie Gen / Vibes — text-edit existing video, personalised
  identity, synced audio; consumer surfaces, verify Egypt availability.
  https://ai.meta.com/research/movie-gen/
- Adobe Firefly partner models — commercially-safe/indemnity covers
  Firefly models ONLY; partner outputs = creator's legal call.
  https://legacy.feisworld.com/blog/adobe-firefly-partner-models-commercial-use
Workflow: sheet/ingredient lock -> endpoint frame -> model-per-shot ->
seamless test -> brand-at-peak check -> licence/consent log -> archive.

## Customer-psychology tools/repos (2026-12-16 02:11 EET)
- System1 Test Your Ad / Competitive Edge — emotional response, Star
  Rating (long-term) + Spike (short-term) + fluency/recall vs category;
  paid, verify Egypt panel. Workflow: pre-test 2 cuts, kill low-fluency.
  https://www.advanced-television.com/2026/01/06/system1-top-10-global-ads-from-2025/
- Kantar LINK / Creative Effectiveness — consumer-judged creative
  pre-test database; paid. Workflow: benchmark vs category winners
  before media spend. https://www.kantar.com/campaigns/creative-effective?utm_source=newsletter.nathouse.mn&utm_medium=referral&utm_campaign=7
- commons-os/patterns Behavioral Economics — CC-BY-SA-4.0 pattern
  (attribution + share-alike); choice-architecture checklist, free.
  https://commons-os.github.io/patterns/behavioral-economics/
- Skillopedia marketing-psychology — evidence-graded effect table with
  replication record; free reference, verify primary before citing.
  https://www.skillopedia.ai/skills/marketing-psychology
Workflow: ELM route + CEP brief -> STEPPS sharer check -> pre-test
(System1/Kantar or 5-second) -> Clarity friction audit -> bridge metric.

## YouTube-system tools/repos (2026-12-16 03:11 EET)
- TubeBuddy — library optimisation, bulk edits, CTR/engagement A/B
  (Legend reported $32.99/mo); ownership/pricing changed 2026, re-read.
  Workflow: post-publish packaging tests + catalog fixes.
  https://thumbo.ai/blog/tubebuddy-vs-vidiq
- vidIQ Egypt trends — hourly views/hour chart for format scouting;
  free page. Workflow: Stage 1 Egypt velocity census, refresh first.
  https://vidiq.com/youtube-trends/eg/
- faborsky/youtube-cli-app — Data+Analytics API CLI, views vs
  engagedViews; licence unverified, check before reuse.
  https://github.com/faborsky/youtube-cli-app
- YouTube Advanced Suite — unofficial local SQLite Studio capture +
  read-only MCP (MIT reported); automated-access risk, prefer
  official Reporting API. https://www.ai-primer.com/creative/stories/youtube-advanced-suite-local-analytics
- digitalsamba youtube-stats — dated snapshot/delta workflow,
  AVP>100% looping rule. https://skillsafe.ai/skill/@digitalsamba/youtube-stats/
Workflow: outlier census (vidIQ) -> packaging test (Studio/TubeBuddy,
metric declared) -> snapshot delta (CLI/stats) -> engaged-view verdict.

## Visual-attention tools/repos (2026-12-16 04:11 EET)
- MediaAttention (pranikz) — open predicted attention: heatmap/fog,
  AOI lift, focus/complexity; UNISAL Apache-2.0 default, Ads v1
  fine-tune CC 0.752 held-out posters (vendor-reported). Free.
  Workflow: Frame-0/OOH pretest flag -> redesign fog elements.
  https://pranikz.github.io/MediaAttention/
- UniSal LiteRT — on-device saliency 6.5MB, ~3.7ms GPU measured,
  Apache-2.0. Workflow: in-browser/mobile QC at frame rate.
  https://huggingface.co/litert-community/UniSal-Saliency-LiteRT
- DeepGaze II/IIE — most accurate saliency, NO licence file in repo:
  research use only, never redistribute/commercialise without rights.
  https://ar5iv.labs.arxiv.org/html/1610.01563
- Brainsight DOOH — commercial predictive eye-tracking for outdoor
  glance (price unpublished in source). Alternative: MediaAttention
  free pretest + real 5s viewer test.
  https://www.brainsight.app/post/improve-dooh-advertising
Workflow: upfront-gist sketch -> saliency flag -> contrast check ->
de-branded 1s test + message playback -> ship/fix one variable.

## Facebook research tools/repos (2026-12-16 05:11 EET)
- RamsesAguirre777/facebook-ads-library-mcp — free self-hosted MCP,
  MIT, scrapes public Ad Library no token; fragile to layout change,
  ToS caution, no spend/impressions. Workflow: competitor concept
  census by Page/keyword/country -> distinct-concept count.
  https://www.skillget.dev/listings/ramsesaguirre777-facebook-ads-library-mcp?lang=en
- harshmaur apify-facebook-ads-library-scraper skill — MIT skill over
  paid Apify Actor (~$0.50/1k ads free plan reported), creative/
  dates/disclosed reach-spend. Alternative: manual Ad Library UI.
  https://skillmd.ai/skills/apify-facebook-ads-library-scraper/SKILL.md
- Official ads_archive API — political/issue worldwide, all ads
  EU/UK only: not an Egypt commercial source. Never estimate
  undisclosed spend/reach from either route.
Workflow: Ad Library census -> first-frame concept clustering ->
diversity/fatigue check -> new-concept brief (Gate 46).

## Competitor-intel tools/repos (2026-12-16 06:11 EET)
- gooseworks-ai/goose-skills competitor-ad-intelligence — MIT skill,
  Meta/TikTok/Google/LinkedIn teardown; needs ScrapeCreators credits
  (100 free reported). Workflow: rival name+domain -> weakness map.
  https://www.shapemeetsform.com/guides/reverse-engineer-competitor-ads
- AdsSpy (Brdx47) — MIT, official Meta Ad Library API only, zero-dep
  Python; EU/UK+political only, identity check. Free. Egypt blind.
  https://pypi.org/project/adsspy/
- ScrapeCreators/social-media-research-skills — MIT skills
  (ad-library-teardown, competitor-social-research); paid data layer.
  https://github.com/ScrapeCreators/social-media-research-skills
- AdMazad OOH Pulse — Egypt OOH spend/share census (Nov EGP 853.6M).
  https://admazad.com/bulletin/admetrics-november-2026-pulse/
Workflow: domain-first census (Meta+Google+TikTok+OOH) -> signal
stack -> style patterns -> AI-SOV repeat panel -> counter-brief.

## Engagement / comment-mining tools (2026-12-16 07:11 EET)
- ScrapeCreators comment-mining (MIT skill, paid data layer):
  questions/objections/intent/language; label sample n + confidence.
  https://alyn.dev/skills/comment-mining
- xhoantran/scrapeio-agent comment-insights (MIT SKILL.md):
  theme counts + likes + exact quotes; 1 credit/page reported.
  https://www.typingmind.com/skills/xhoantran-comment-insights
- JensBender/youtube-channel-analytics (MIT): YouTube API ->
  RoBERTa sentiment -> Power BI, comments/1k views. Free; English
  model — Arabic dialect validity must be checked before use.
  https://github.com/JensBender/youtube-channel-analytics
Workflow: artefact brief -> sends/reach + saves + stance split ->
comment mine (n labelled) -> unique replies -> UGC to commerce page.
