# YouTube Algorithm & Viral Channel — خوارزمية يوتيوب والقناة الفيروسية

## When to use
Any YouTube decision: topic, packaging, Shorts vs long-form, why a video
stalled or scaled, channel architecture, kill/scale. Load at PIPELINE
Stage 4 (angle/hook), Stage 9 (publish/distribution) and Stage 10 (measure).
Evidence: **(a)** official YouTube statement/help/measured platform data ·
**(b)** corroborated practitioner/insider reporting · **(c)** heuristic —
test on your channel. **No weights, thresholds, or test-pool sizes are
published (a). Anyone quoting exact ones is guessing.**

## Essence (الزتونة)
YouTube does not promote creators; it matches each viewer to the video most
likely to **satisfy that viewer next** (a). In Todd Beaupré's phrase relayed
by Rene Ritchie: **"automated word of mouth"** — find who was satisfied, find
similar people, recommend to them (a). Viral = a video that keeps satisfying
*new, colder* audiences as the match widens, not a video the system "pushes".
There is not one algorithm: Home/Browse, Suggested/Up Next, Search,
Subscriptions and the Shorts feed rank differently per surface and viewer (a/b).

## How it decides — signal hierarchy (evidence-graded)
Ranking is per-viewer prediction, built from that viewer's history, the
video's performance with similar viewers, and context (device, time) (a).

| Rank | Signal | Grade | What it really means |
|---|---|---|---|
| 1 | **Satisfaction / valued watchtime** — post-watch 1–5★ surveys, modelled for everyone; only 4–5★ counts as "valued" | (a) | The objective. Watchtime that viewers regret is discounted |
| 2 | **Watchtime: AVD + average % viewed** (both used) | (a) | Absolute minutes matter more as length grows; % viewed matters more when short (b) |
| 3 | **Choice rate** — CTR (long-form thumbnail) / % chose to view vs swiped (Shorts) | (a) | The promise test. Worthless alone: clickbait CTR + low AVD self-kills (a) |
| 4 | **Likes, shares, comments, subscribes-from-video** | (a) | Correlates of satisfaction; predicted, not counted raw. A habitual sharer's share is down-weighted for that viewer (a) |
| 5 | **Negative signals** — dislike, "Not interested", "Don't recommend channel", fast abandonment | (a) | Personalisation brake; tells the matcher this audience ≠ this video |
| 6 | **Topic/channel affinity + co-watch patterns** — what similar viewers watched together, how much of a topic/channel this viewer consumes | (a) | Decides *who* gets the first test. This is why niche clarity is a ranking input, not branding |
| 7 | Metadata (title/description/tags), upload time, cadence | (a/b) | Helps classification/search matching. No official boost for posting time or frequency |
| — | **Integrity layer overrides all of the above**: borderline/misinformation demotion, authoritative-source boost for news/info, Community Guidelines | (a) | A satisfying-but-borderline video can be deliberately not recommended |

History that proves the hierarchy (a): clicks-only ranking (pre-2012) →
watchtime added 2012 (views dropped ~20%, kept anyway) → satisfaction
surveys/"valued watchtime" layered on top. Each step traded raw engagement
for *reported* value. Optimise for the last step, not the first.

## CTR × AVD — read them as one product (long-form)
- Funnel YouTube itself teaches: **Appeal (CTR) → Engagement (views) →
  Satisfaction (AVD)** (a). Diagnose in that order; fix the first broken step.
- Half of all channels/videos sit at **2–10% impressions CTR** (a) — context,
  not a target. CTR falls naturally as impressions widen to colder viewers;
  a falling CTR with rising impressions + stable AVD is scaling, not dying (a/b).
- High CTR + low AVD = packaging over-promised → fix title/thumbnail honesty
  or the first 30 s. Low CTR + high AVD = great video, weak shop window →
  repackage (title/thumbnail test), don't remake the video (b).
- Compare CTR/AVD only against your own videos of similar length, topic and
  traffic source (Browse vs Search vs Suggested behave differently) (a/b).

## Shorts — a different choice, same objective
- No thumbnail choice in-feed: the metric is **% who chose to view vs swiped
  away** ("How many chose to view"), plus AVD and average % viewed, likes and
  survey satisfaction (a). Frame 0 + first line *is* the thumbnail.
- Shorts product lead Todd Sherman (2023, relayed by Ritchie): the system
  finds a small set of likely viewers; reach widens or tapers by their
  response — "the audience is the algorithm"; early views are exploratory,
  closer to impressions than earned views (b). Exact pool sizes unpublished.
- Therefore a stall at a few hundred/thousand views usually means the seed
  audience swiped, not a penalty (b). Read chose-to-view % and retention
  shape before blaming suppression.
- Shorts performance does not hurt long-form recommendations (a). Use Shorts
  for discovery, long-form for depth/revenue; bridge with a related-video
  link and same-topic follow-ons, don't expect automatic transfer (b).

## Cold start / test pools (what is known vs inferred)
- Known (a): new videos are matched first to viewers whose history fits the
  topic/channel; performance with them informs wider matching. Topic interest,
  competition among candidate videos at that moment, and viewer history
  explain most reach differences (a).
- Inferred (b/c): widening happens in waves — core/topic audience → adjacent
  audiences → broad. Each wave is colder, so CTR/chose-to-view and % viewed
  decay; a video goes viral when decay is slow because the premise is legible
  to strangers. **No official pool size or pass mark exists — do not build
  plans around "the 200-view test" folklore.**
- Cold channel ≠ cold video: a new channel has no affinity data, so topic
  legibility (title words, spoken/on-screen topic in second 1, consistent
  niche) carries the whole first match (b/c).

## Build a viral channel (system, not luck)
1. **One audience promise, one topic lane** until the matcher knows you:
   every upload should be recommendable to the same viewer. Off-topic videos
   can still find *an* audience, but they don't compound; same-topic
   follow-ons create binge sessions, a strong satisfaction signal (a).
2. **Format fingerprint** (see `character-and-format-fingerprint`): repeatable
   premise + recognisable frame-0/thumbnail grammar + variable topic inside
   it. The format earns the click/swipe-stop; the topic earns the watch.
3. **Series > singles:** numbered/returning premises give Suggested a next
   video to offer and viewers a reason to return; end each video opening the
   next loop, never signalling "the end" early (b).
4. **Packaging before production:** title + thumbnail (or frame 0 + first
   line for Shorts) written first, promise the video can over-deliver.
   Curiosity gap: hide the answer, never the question (see
   `engagement-share-comment-secrets`).
5. **Cadence = test volume you can sustain at quality** (c): no official
   frequency boost; cadence matters because each upload is a new match test
   and a new chance at an outlier. 3–7 Shorts/week or 1–2 long-form/week is a
   workable test rate for most teams — label it a resourcing choice, not an
   algorithm rule.
6. **Analytics loop (weekly):** per video log impressions, CTR (or
   chose-to-view %), AVD, % viewed, traffic source split, subs/1k views,
   shares+comments/1k. Judge against your trailing median for that format.
   Retention dip >5 pts in 1 s = fix that second next time (b).
7. **Kill/scale:** scale = remake the winning premise with a new variable
   (topic, stakes, opponent) within 7 days while affinity is warm; kill =
   after ≥3 honest tests of a format, none beats channel median on
   choice-rate × % viewed → retire the format, keep the lesson in the log.
   Never kill on views alone; kill on choice × satisfaction (c).

## Policy & monetisation traps
- **Reused content:** others' material without significant original
  commentary/transformation → Partner Program rejection/suspension, channel-
  level, even with permission; separate from copyright (a).
- **Inauthentic / mass-produced:** templated, repetitive, low-variation
  uploads (including generic AI-template output) → same channel-level risk.
  AI use itself is allowed if the result is clearly original; disclose
  altered/synthetic content where required (a). *Policy wording changes —
  re-check the live monetisation policy before relying on this.*
- **Borderline demotion:** misleading, sensational or low-quality info
  content is demoted in recommendations even if it doesn't break rules (a).
  Health/finance claims need real expertise + proof on file (PIPELINE truth
  gate).
- Engagement bait, fake giveaways, sub-for-sub and artificial traffic:
  policy risk + they poison your affinity data with the wrong audience (a/b).
- One viral off-niche video can flood you with viewers who never watch again;
  the next on-niche uploads then test against a diluted core (b). Bridge or
  accept the dip — don't chase the accident off-lane.

## Measurable gates (internal targets, labelled (c) — not YouTube thresholds)
- [ ] Packaging: title/thumbnail (or frame 0) states topic + tension in ≤1 s,
      muted, at 168 px; promise ≤ what the video delivers
- [ ] Choice: CTR / chose-to-view % ≥ your format's trailing median
- [ ] Satisfaction proxy: % viewed ≥ format median AND no retention cliff
      >5 pts in the first 30 s (long) / first 3 s (Shorts)
- [ ] Depth: shares + comments per 1,000 views ≥ median; subs/1k tracked
- [ ] Lane: a cold viewer can name the channel's topic from this video alone
- [ ] Originality: clearly your creation/transformation; synthetic content
      disclosed where required; claims proven
Fail choice → repackage. Fail satisfaction → fix hook/payoff. Fail both
twice → kill the premise, log it.

## Sources (official first)
- YouTube, "On YouTube's recommendation system" (2021) — satisfaction,
  valued watchtime, signal list, borderline demotion:
  https://blog.youtube/inside-youtube/on-youtubes-recommendation-system/
- YouTube Help, Search & discovery tips (video):
  https://support.google.com/youtube/answer/11914225?hl=en-GB&co=YOUTUBE._YTVideoType=video
- YouTube Help, Search & discovery tips (Shorts) — chose-to-view, AVD, % viewed:
  https://support.google.com/youtube/answer/11914225?co=YOUTUBE._YTVideoType=shorts&hl=en-GB
- YouTube Help, Content tab analytics — Appeal→Engagement→Satisfaction funnel:
  https://support.google.com/youtube/answer/12942217
- Rene Ritchie, "Rene's Top Five" 25 Jul 2024 — Beaupré "automated word of
  mouth", same-topic/binge guidance:
  https://blog.youtube/creator-and-artist-stories/renes-top-five-july-25-2024/
- Rene Ritchie, "Rene's Top Five" 29 Feb 2024 — performance vs viewer-match:
  https://blog.youtube/creator-and-artist-stories/renes-top-five-february-29-2024-edition/
- YouTube, 2012 watchtime change:
  https://blog.youtube/news-and-events/changes-to-related-and-recommended/
- TeamYouTube, Reused Content & Partner Program FAQ:
  https://support.google.com/youtube/community-guide/271248162

## Source-bank additions (2026-12-14, see ../../SOURCE-BANK.md)
- Shorts signals (official): % chose to view, avg view duration, avg %
  viewed, likes, post-watch satisfaction surveys — satisfaction, not raw
  watch time alone. https://support.google.com/youtube/answer/11914225
- One weak video does not doom a channel; each video is judged on its own
  audience response. https://blog.youtube/inside-youtube/on-youtubes-recommendation-system/

## Hourly evolve additions (2026-12-14 17:11 EET, 20-ad measurement)
Evidence: `research/hourly-2026-12-14-1711-20-ads.md` (5 Egypt Ramadan
2026 + 10 global Christmas 2026 + 5 YouTube creator-retail holiday).
Paid-inclusive counts — patterns, not organic proof.

1. **ABCD 5-second audit for paid YouTube (a).** Attention (tight frame,
   ≥2 shots/5s, face first), Branding (show+say brand ≤5s, rich assets),
   Connection (think/feel something), Direction (one CTA). ABCD ads:
   +30% short-term sales likelihood, +17% long-term brand contribution
   (Google/Kantar reported). Shorts flips order: Connection first —
   real talent using product, own POV. Google's own playbook adds:
   pair creator cuts beside brand ads in paid; supply 16:9+9:16+1:1.
2. **A/B test winner = watch-time share, not CTR (a).** ≤3 title/
   thumbnail combos, long-form only (Shorts excluded), ≤2 weeks,
   advanced features + desktop Studio; inconclusive keeps first option.
   Test significantly different concepts (background/text/placement),
   ≥1280×720 or all downscale. Packaging workflow (Galloway, b):
   100→10→1 ideas, ≥10 titles, ~5 thumbnail concepts sketched pre-shoot,
   ≥3 clearly different finals; unpackageable idea = scrap before filming.
3. **Public views ≠ engaged views (a).** Shorts view = every start/replay
   since 2025-03-31; engaged views (stayed past initial seconds, no
   loops) drive YPP/revenue and live in Analytics. Egypt mega-counts also
   include paid plays + (late 2026) start-counting/TV co-viewing — never
   compare raw views across years/platforms; judge chose-to-view %,
   engaged views, AVD/% viewed vs own format median.
4. **Retention diagnosis by key moments (a).** Intro % after 30s tests
   title/thumbnail promise match; spikes = rewatched/shared (make more),
   dips = skipped/left (cut/move), top moments late = move earlier.
   Compare vs typical retention (last 10 similar); wait 1–2 days for data.
5. **Inauthentic ≠ AI ban (a).** 2025-07-15 rename of repetitious policy:
   mass-produced/interchangeable uploads ineligible regardless of tool;
   AI storytelling welcome, disclose realistic synthetic. Series format is
   fine; interchangeable template with swapped words is the trap — vary
   premise, story, visuals genuinely per upload (queue risk check).
6. **Character sequel > campaign (measured pattern, b/c).** Christmas
   2026: returning wolf/Kevin/Wallace&Gromit + visible craft (Prada hand
   pencil, Levi's ~2,000h stop-motion) carried FPR 6/10 vs Egypt 1/5
   rented celebrity. Walmart warning: #2 views, most negative comments —
   credibility before emotion; seen ≠ loved. AI: 75% say prefer human,
   blind-liked AI film 72% vs human 67% (Ideally) — disclosure/trust is
   the risk, label honestly and show the hands (making-of = content).
7. **Creator + Shopping = save/commerce lever (a cases).** Etsy creator
   ads with Shopping links: 4.5× consideration (brand-reported). SAV hit
   only in commerce/creator-utility ads (5/20) across both platforms
   today — declare SAV only with gift-guide/demo/list utility + product
   tag/link path. Sale timing (Pathfinder, c): launch variants 2–4 weeks
   before peak; post-peak views halve daily.

### Added QC checks
- [ ] ABCD ≤5s: face, brand shown+spoken, tight frame, one CTA (paid)
- [ ] ≥10 titles + ≥3 different thumbnails pre-production; A/B test set
      (long-form) or frame-0 variants logged (Shorts, no A/B available)
- [ ] Judged on engaged views/chose-to-view/AVD vs median, not raw views
- [ ] Intro-30s promise match; spikes/dips read after 1–2 days
- [ ] Not interchangeable with last 10 uploads; synthetic disclosed


## Hourly evolve additions (2026-12-15 02:11 EET, 20-ad measurement)
Evidence: `research/hourly-2026-12-15-0211-20-ads.md` (10 Egypt/Arab +
10 global, YouTube lens: Egypt/Arab avg 5.2/10 vs global 7.2/10;
credible metric 1/10 vs 4/10; commerce path 0/10 Egypt).
Paid-inclusive counters — patterns, not organic proof.

1. **Read CTR by surface, expect decay (a).** CTR falls as impressions
   widen to colder viewers; Search CTR (high intent) and Home CTR
   (discovery) are different sports — compare only within traffic
   source. High CTR + AVD still may not earn impressions if the topic
   is narrow or contested. Falling CTR + rising impressions + stable
   AVD = scaling, not dying.
   https://support.google.com/youtube/answer/16767369
2. **Two-stage system: be retrievable, then be satisfying (a).**
   Candidate generation pulls hundreds from millions using viewer
   history; ranking predicts watch time, not clicks (Covington 2016).
   Practical: topic legibility + audience fit decides whether you are
   even a candidate; packaging/retention decide the rank. Suggested/
   end-screen topical match raises satisfaction (Jeong 2019, n=149,
   reported — small sample).
3. **Metadata hygiene, official (a).** Tags: minimal discovery role,
   misspelling insurance only. Hashtags: max 3 shown, >60 ignored.
   Chapters: manual, 00:00 start, >=3, >=10s, titled as searchable
   promises. End screens: last 5-20s is conversion space (<=4
   elements), design the visual room for it. Trends tab: mine Top
   searches (28d) + Shorts content gaps for YOUR audience.
4. **Paid thresholds shape the cut (a).** Engaged-view conversion:
   Shorts/in-feed ads >=5s or CTA, skippable in-stream >=10s — first
   5s of a Shorts ad must earn the threshold, not just hook. Demand
   Gen can optimise on subscriptions/follow-on views, not CPV alone.
   Brand Lift (recall/consideration) needs large minimum budgets —
   never promise it on small spend; Reach Planner forecasts are
   modelled ranges, not promises.
5. **Artist channel captures the search, brand channel pays (measured
   pattern).** Khatfoony: 80.7M on Amr Diab channel vs 6.76M brand
   cut. Egypt anthem search intent belongs to the singer. Fix:
   co-release/full song on brand channel, brand-named searchable
   title, Shorts hooks linking to the long film, end screen to next
   brand asset. Counter trap mirror: Starbucks 71M unlisted =
   bought, not earned — always check listing/search presence and
   sibling cuts before celebrating a counter.
6. **Inventory beats hero film (measured pattern, b).** Dunkin'
   66% view-through on 7 min, Uber Eats series >20M, Almarai 1,200
   variants 56.8% completion: teasers + Shorts + playlist + extended
   cut give the matcher stock to recommend. One Ramadan film with no
   Shorts cuts, no next-video path and no product tags wastes the
   spend after the counter stops.
7. **Thumbnail idea > thumbnail polish (a, ASONAM 2024).** Brightness/
   colourfulness/quality did not significantly predict interaction in
   study sample; broadly appealing topics did. Spend on premise and
   curiosity gap first, colour second. MrBeast doc (c, leaked/
   reported): title+thumbnail = contract paid in minute 1,
   re-engagement beats ~min 3 and 6 — copy structure, not budget.

### Gate 19 — YouTube QC (added 2026-12-15)
- [ ] CTR/chose-to-view read within traffic source; decay expected
- [ ] Title searchable by brand+topic, not only singer/celebrity name
- [ ] <=3 hashtags, chapters as promises (long-form), tags = misspellings
- [ ] End screen space designed; next-video/playlist path exists
- [ ] Shorts cuts + teaser + extended cut planned (inventory, not orphan)
- [ ] Paid cut clears EVC threshold (5s Shorts / 10s in-stream) by design
- [ ] Judged on engaged views/completion/shares, counter labelled paid+organic


## Source-bank additions (2026-12-15 16:11 EET, see ../../SOURCE-BANK.md)
Evidence: `research/hourly-2026-12-15-1611-20-ads.md` (10 Egypt/Arab
avg 6.43/10 vs 10 global 7.86/10 analyst-coded, YouTube lens).

1. **Search is a separate ranker (a).** Relevance (title/tags/
   description/content match) + engagement (watch time for that query)
   + quality (expertise/authoritativeness/trust), personalised, no
   paid organic placement. Egypt anthem films win star search, not
   necessarily brand+topic search — title must carry both.
2. **Shorts exits are plumbing, not links (a/c).** URLs in Shorts
   descriptions/comments are non-clickable. Clickable routes:
   related-video link (advanced features required), channel profile
   links, mentions/hashtags. Pinned comment = signpost naming the
   exact long-video title, never a dead URL.
3. **Advanced features are a dependency (a).** Pinned comments,
   related video, clickable long-form links, A/B tests and custom
   thumbnails need phone + history/ID verification by primary owner.
   Declare eligibility in the brief; unverified channel = tactic
   unavailable, plan the fallback.
4. **Series/playlist = next-video inventory (a).** Shorts series
   (Shorts-only playlist, <=180s, seasons/episodes, custom thumbnails,
   watch-series button) and playlists decide what plays next instead
   of suggestions. Sequel characters (Intermarche wolf) compound;
   orphan hero films decay.
5. **Captions + reviewed dub widen match (a).** Captioned videos see
   higher watch time on average (YouTube); auto-captions are
   default-language only. Auto-dub is on by default for eligible
   creators and skips music-only/fast/copyrighted audio — for ads
   publish dubs manually after brand/idiom check, add translated
   title/description (dub is audio only).
6. **AI label/likeness governance (a/c reported).** Undisclosed
   photorealistic AI may be auto-labelled (reported from 2026-05-27);
   label alone does not change recommendations per YouTube.
   Likeness detection lets faces find altered-face uploads — star/
   icon remakes need documented consent before publish.
7. **Counter honesty (measured pattern).** Egypt: 334.4M official-
   upload YouTube vs 400M/48h and 1B/5d cross-platform claims;
   Intermarche 3.6M YouTube vs 300M cross-channel claim. Never rank
   cross-platform totals against single-upload counts.

### Gate 32 — YouTube system QC (added 2026-12-15 16:11)
- [ ] Every counter tagged source/platform/read-date/type; no merging
- [ ] Title wins brand+topic search, not only star/song search
- [ ] Shorts cuts + related video + playlist/series + end screen planned
- [ ] No dead URLs in Shorts description/comment; profile link set
- [ ] Advanced-features eligibility verified for promised tactics
- [ ] Edited captions uploaded; auto-dub reviewed or held manual
- [ ] AI disclosure filed; likeness consent documented for real faces

## Source-bank additions (2026-12-16 03:11 EET, see ../../SOURCE-BANK.md)
Evidence: `research/hourly-2026-12-16-0311-20-ads.md` (Egypt/Arab
6.4/10 vs global 7.6/10 analyst-coded, YouTube-system lens).

1. **Originality is now a distribution input (a).** From 2026-10-01
   re-uploads without significant own addition lose Shorts feed reach;
   aggregator channels hit hardest. Proven-story imitation must add
   own format/perspective visibly (new staging, commentary, structure)
   — near-copy uploads are a reach risk, not just a rights risk.
2. **First-frame views everywhere (c, reported 2026-08-24).** Public
   counter = playback start, all formats; engaged views govern YPP/
   earnings and AVD/APV. Any pre/post Aug-2026 comparison must restate
   the definition or it invents growth.
3. **Hype is a launch surface with borders (a).** 500-500K subs,
   long-form, 7-day window, smaller = bigger bonus, country
   leaderboard; Jewels hype is paid disclosed endorsement. Egypt
   availability unverified — never promise Hype in an Egypt plan
   until Studio shows it.
4. **Shopping affiliate may now include Egypt (a/c).** Official page
   gates on YPP + threshold + eligible country; secondary read
   2026-12-14 lists Egypt in affiliate/Amazon-tagging lists. Verify
   in Studio > Earn per channel; commission settles after
   cancellations/refunds (60-120d reported), book net only.
5. **Creator-format beats brand upload (c, Gospel Stats week).**
   Weekly branded chart topped by creator-integrated videos
   (126M/117M) vs brand-channel Christmas films (1.3-29.2M).
   Egypt mirror: artist channel captures anthem search. Plan the
   host channel as a media decision, not an upload default.
6. **Few formats, one line (c, AdSee censuses).** Liberty Mutual
   26 ads/2.7B, Mint one price in half of top ads, Adobe Acrobat
   outsells Photoshop: repeatable format + remembered line compounds
   in recommendations; variant sprawl resets learning.
7. **Tool split (c).** vidIQ = what to make (outliers/keywords),
   TubeBuddy = optimise library (bulk, CTR A/B), Studio Test &
   Compare free but watch-time winner only. One licence/one channel;
   prices/ownership changed 2026 — re-read pricing before quoting.

### Gate 44 — YouTube originality/launch QC (added 2026-12-16 03:11)
- [ ] Originality delta vs source visible (format/perspective), no re-upload
- [ ] Counters restated for first-frame definition; engaged views judged
- [ ] Hype/Shopping eligibility verified in Studio for Egypt channel
- [ ] Host-channel decision written (brand vs artist/creator) + search capture
- [ ] Format/line repeatable across series; sequel character planned
- [ ] A/B winner metric declared (watch-time vs CTR) before test

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **YouTube Algorithm & Viral Channel — خوارزمية يوتيوب والقناة الفيروسية** — YouTube Algorithm & Viral Channel — خوارزمية يوتيوب والقناة الفيروسية
- **Candidates:** generate diverse audience/angle candidates differing by seed viewer, demand evidence, promise, format, and distribution surface; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** seed fit 30, demand evidence 25, promise clarity 20, repeatability 15, measurement quality 10.
- **Hard gates:** exact seed declared; no borrowed/poisoned audience; no invented platform thresholds; calibrated claims only.
- **Evidence:** demand/reference evidence, seed sheet, packaging silent test, outcome ledger with minimum evidence; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** compare outcomes by seed/format batch, not one noisy post; then run the repo final-whole climb before ship/publish.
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
