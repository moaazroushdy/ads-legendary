# TikTok Algorithm & Viral Channel — خوارزمية تيك توك والقناة الفيروسية

## When to use
Any TikTok decision: hook/completion design, why a video stalled or scaled,
search vs For You, series/cadence, eligibility or monetisation risk. Load at
PIPELINE Stage 4 (angle/hook), Stage 9 (publish/distribution), Stage 10
(measure). Evidence: **(a)** official TikTok statement/help · **(b)**
corroborated reporting, incl. the labelled 2021 leak · **(c)** heuristic —
test it. **TikTok publishes no weights, pool sizes, or pass thresholds (a).**

## Essence (الزتونة)
TikTok ranks **per viewer, not per video**: for each person it predicts the
probability they will finish, skip, like, comment, share, favourite, follow —
combines those predictions into one score, and serves the highest (a).
Follower count and past hits are **not direct ranking factors** (a) — a
zero-follower video can outrank a celebrity's *for that viewer*. Viral =
completion + rewatch + share behaviour that survives as the audience widens
from people who already like this topic to people who merely might.

## How it decides — the official pipeline (a)
1. **Select** eligible videos (passed moderation; not FYF-ineligible).
2. **Predict** interaction probabilities per viewer (like/share/comment/skip/
   finish/favourite/follow/time spent/sound tap are named predictions).
3. **Rank** by combined score.
4. **Similarity check** — replace near-duplicates in a row (same sound/creator/
   theme) to force variety.
5. **Recommendation rules** — e.g. regional creators included; under-16
   accounts never recommended; duplicates/spam/already-seen excluded.

### Signal hierarchy (evidence-graded)
| Rank | Signal | Grade | Note |
|---|---|---|---|
| 1 | **Watch behaviour: finish vs skip, time spent, rewatch/replay** | (a) | TikTok's own strong-vs-weak example: finishing a longer video ≫ same-country. Interactions incl. watch time are generally weighted heaviest |
| 2 | **Share, favourite/save, comment, follow-from-video** | (a) | Named predictions; rarer + costlier than a like, so more informative (b) |
| 3 | **Like** | (a) | Real but cheap; easily gamed, hence "like bait" suppression (b, leak) |
| 4 | **Negative: skip speed, Not Interested, hide creator/sound** | (a) | Fast skip is the Shorts-swipe equivalent — the first-seconds verdict |
| 5 | **Video information: caption, hashtags, sound, on-screen/spoken topic, length, posting time/region/language** | (a) | Classification: tells the system *who to test it on*. Search ranking leans on query match far more than FYF does (a/b) |
| 6 | Device/account settings (language, country, device) | (a) | Explicitly lower weight — not expressed preferences |
| — | **Eligibility gate before ranking:** Community Guidelines removal, or FYF-ineligibility for broad-audience unsuitability | (a) | Allowed-on-profile ≠ recommendable. See traps |

## The 2021 leak — labelled, historical, use with care (b)
*The New York Times* (Ben Smith, 5 Dec 2021) reported an internal "TikTok
Algo 101" document; TikTok confirmed its authenticity as an explainer for
non-technical staff. It is **not** current code and publishes no usable
weights. What it credibly reveals about the objective:
- Ultimate goal: daily active users, via **retention (coming back)** and
  **time spent** — notably *not* a satisfaction survey like YouTube's.
- Illustrative scoring shape: `Plike×Vlike + Pcomment×Vcomment +
  Eplaytime×Vplaytime + Pplay×Vplay` (predicted probability × value weight).
  Treat as a diagram of the idea, never as the formula.
- Counterweights were already being designed: boost same-author value
  (watching more of a creator compounds), penalise same-tag repetition
  (boredom), suppress like-bait.
Independent bot experiments reported by the WSJ found watch time, rewatches
and pauses drove personalisation fastest (b). Essence: TikTok optimises
*staying + returning*; design for completion/rewatch first, applause second.

## Satisfaction vs watch time — the platform difference
YouTube explicitly discounts regretted watchtime via surveys (a, see
`youtube-algorithm-viral`). TikTok's public docs name no equivalent survey
objective; its stated criteria are safety, local context, neutrality,
originality and exploration (a), while the leak shows retention/time-spent
as the operational target (b). Practical consequence (b/c): on TikTok a
tense, loopable, slightly-unresolved video can travel on pure watch
behaviour; on YouTube the same trick must also leave viewers glad they
watched. Don't port tactics across without re-testing the ending.

## Cold start / test pools
- Known (a): new *viewers* start from chosen interests or a generalised
  popular feed; diversity/exploration slots intentionally show some videos
  outside expressed interests — that exploration is a new creator's door.
  Similarity + rules steps cap how much of one creator/sound a viewer sees.
- Inferred (b/c): a new video is tested on viewers whose history matches its
  classification (topic/sound/language/region), then widened in waves while
  completion/rewatch/share rates hold against comparable videos. Exact pool
  sizes ("200 / 1,000 / 10,000-view tests") are folklore — **unpublished**.
- Cold-start levers you control (b/c): say/show the topic in second 1
  (spoken + on-screen + caption agree), pick sound/hashtags that classify
  correctly rather than trend-jack wrongly, post when *your* audience is
  active so the first test sample is representative. A misclassified video
  fails its test with the wrong jury.

## Completion / rewatch / share / save / comment hierarchy (design order)
1. **Stop the skip (0–2 s):** visual hook + spoken tension, muted-legible.
   The skip prediction is made here.
2. **Completion:** open loop early, payoff last, no dead air; length is a
   promise — a tight 18 s at 90% completion beats a padded 45 s at 40% (c,
   test per niche). For 1 min+ (Creator Rewards territory) completion is
   harder; earn every 5 s with a state change.
3. **Rewatch/loop:** ending that recontextualises frame 0, seamless loop,
   detail viewers missed. Rewatch is the quiet multiplier (b).
4. **Share:** named receiver ("send to your brother who…"), identity/social
   currency — see `engagement-share-comment-secrets` STEPPS.
5. **Save/favourite:** reference value (list, numbers, steps) stated on screen.
6. **Comment:** ~50/50 contest or prediction lock-in, answerable ≤5 words.
   Comments that start back-and-forth > comment count alone (b/c).
7. **Like:** ask last, if at all; like-bait is explicitly suppressed (b).

## Build a viral channel (system)
1. **Niche = classification clarity:** one audience, one problem/desire,
   spoken in their words. The system must know whose feed you belong in
   before it can widen you.
2. **Format fingerprint:** same premise grammar, set, character, caption
   style, sound signature — recognisable in 0.5 s, variable topic inside.
   Similarity check limits back-to-back sameness per viewer, so series
   instalments should differ in topic/stakes, not just part number (a/b).
3. **Series with open loops:** "Day 3 of…", recurring contest, escalating
   stakes; pin the entry instalment; each video stands alone for cold
   viewers *and* rewards followers (b).
4. **Cadence = experiments/week you can sustain** (c): commonly 1–3/day for
   short native formats while testing, then concentrate on winners. No
   official frequency boost; volume buys test data, quality buys widening.
   Never let cadence force unoriginal filler (eligibility risk).
5. **Search as second engine:** caption + spoken + on-screen keywords for
   the query your buyer types; TikTok search rewards match + engagement (b).
   FYF finds strangers; search finds intent.
6. **Analytics loop (per video, 24 h + 7 d):** completion %, avg watch time
   vs length, rewatch proxy (views vs unique viewers where shown), shares/
   saves/comments per 1,000 views, follower conversion, traffic source
   (FYF vs Following vs Search vs Profile). Judge vs your format median.
7. **Kill/scale:** scale = same format, new topic/stakes within 48 h of a
   winner; also re-shoot the winner's hook with a stronger first frame.
   Kill = 3+ tests below median on completion *and* share rate → retire
   format. A video stalled with high completion but low shares is a
   packaging/audience-fit problem; low completion is a video problem (c).

## Policy & monetisation traps
- **FYF-ineligible ≠ removed:** unoriginal/reused without creative edits
  (incl. others' watermarks/logos), low-effort/minimally-edited clips,
  engagement bait (like-for-like, false gift/follow incentives), shocking/
  sexualised/dangerous content, unverified harmful claims, undisclosed ads
  can stay on profile but exit recommendation — and repeated offences can
  make the *account* temporarily ineligible (a/b; check live guidelines).
- **Low views ≠ penalty:** TikTok states low views don't necessarily mean a
  rule was broken (a). Check analytics/account status before assuming
  suppression; usually it's skip/completion data.
- **Creator Rewards** (where available): original, ≥1 min, qualified FYF
  views and program eligibility rules apply; FYF-ineligible = not rewardable
  (b — verify current terms/region before planning revenue).
- Artificial engagement, automation, buying views: prohibited + poisons
  classification with fake audiences (a/b).
- Realistic AI content must be labelled per current policy (a/b — verify).
- Trend/sound rights: commercial use of sounds is restricted; a viral video
  you can't legally run as an ad or monetise is a rented asset (b).

## Measurable gates (internal (c) targets — not TikTok thresholds)
- [ ] Frame 0 + first line: topic + tension legible muted in ≤1 s
- [ ] Completion % and avg-watch/length ≥ format trailing median
- [ ] Shares + saves per 1,000 views ≥ median; comment trigger declared
- [ ] Loop/rewatch device present or consciously absent
- [ ] Classification: spoken, on-screen, caption, hashtags all name same topic
- [ ] Originality/eligibility: no others' watermark, no bait, AI/ads disclosed
Diagnose in order: skip problem → completion problem → share problem →
classification problem. Fix one variable per retest.

## Sources (official first; leak labelled)
- TikTok Newsroom, "How TikTok recommends videos #ForYou" (2020) — factor
  groups, strong/weak signal example, follower count not a direct factor,
  diversity/similarity, eligibility:
  https://newsroom.tiktok.com/how-tiktok-recommends-videos-for-you?lang=en
- TikTok Transparency, "Introduction to the TikTok recommendation system" —
  5-step pipeline, named predictions, moderation/eligibility gate:
  https://www.tiktok.com/safety/en/transparency/recommendation-system
- **Leak reporting (b):** Ben Smith, "How TikTok Reads Your Mind", NYT,
  5 Dec 2021 — internal "TikTok Algo 101", retention + time spent objective,
  illustrative scoring shape, like-bait suppression:
  https://www.nytimes.com/2021/12/05/business/media/tiktok-algorithm.html
- Secondary summary of the leak (DeepLearning.AI, The Batch):
  https://www.deeplearning.ai/the-batch/what-makes-tiktok-tick
- Secondary reporting incl. WSJ watch-time/rewatch bot experiments:
  https://www.popsci.com/technology/tiktok-algorithm/

## Source-bank additions (2026-12-14, see ../../SOURCE-BANK.md)
- Official creative bar: proposition in first 3s, hook inside 6s, captions
  5–10 words/sec, 9:16, sound on, safe zones, 3–5 creatives per ad group.
  https://ads.tiktok.com/resources/help/article/creative-best-practices
- Follower count and past virality are NOT direct recommendation factors;
  every video re-earns distribution. https://newsroom.tiktok.com/how-tiktok-recommends-videos-for-you?lang=en

## Hourly evolve additions (2026-12-14 16:11 EET, 20-ad measurement)
Evidence: `research/hourly-2026-12-14-1611-20-ads.md` (20 TikTok case-study
ads, Solid Labs synthesis 2026-12-09 of TikTok's own case studies) +
Egypt trend radar read today. Paid case studies — patterns, not organic proof.

1. **Creators at volume > one face (b, measured in cases).** Goldfish: 6
   creators beside brand assets tripled viewability 10%→30%, avg time in
   view ~5s→~13s. Target creator-led package: 2× blended ROAS, +11% CTR vs
   non-creator. Roadhouse creator first-bites: 2× engagement/€ vs adapted
   Meta ads. Rule: brief 5–10 native creators per angle, each in own style;
   brand film is the control, not the hero. Egypt mirror: a creator-style
   skincare ad sat in Egypt's TikTok top-10 at 9.8M views (2026-12-04, c).
2. **Spark only proven organic (b).** Kleinanzeigen scaled only strongest
   organic creator stories → 54M+ views, +5.4% recall. BVG amplified top
   organic posts → −38% cost/engagement, −15% CPM. Seibu boosted top series
   episodes → −36% CPM, 6s view rate >30%. Paid amplifies a verdict the
   feed already gave; never Spark an untested brand cut hoping money fixes it.
3. **Several hooks per idea, proposition ≤3s (a/b).** Somersby: each
   creative its own opening hook → 38.07% 2-second view-through, +21.3pt
   recall. In the 20-ad score, curiosity GAP was only 8/20 while F0/VIS/SHR
   were 20/20: on paid TikTok, instant proposition clarity beats a mystery
   gap. GAP stays a declared lever, not a gate (confirms 15:11 finding).
4. **Save trigger is a commerce lever (6/20 here vs 1/20 seasonal film).**
   Demos/hauls/catalog (e.l.f., Target, Maybelline, INKEY, M&S, Hormel)
   carried SAV; entertainment/series did not. Declare SAV only when the ad
   teaches/compares/lists something worth returning to.
5. **Search: relevance beats views (a via Creator Academy).** Say it, show
   it, write it: spoken line + on-screen text + caption first line carry the
   exact searched phrase; 2–3 relevant hashtags (long lists = myth, can hurt);
   Creator Search Insights content-gap filter = topics searched often, few
   videos. Check availability in Egypt before planning on the tool.
6. **FYF-ineligible is diagnosable, not a shadowban (a).** Unoriginal/
   watermarked/low-quality → out of For You, possibly harder in search;
   status appears in post analytics, appeal via Safety Center; pre-check
   with Content Check Lite where available. Cross-posted watermark = self-inflicted.
7. **AI behind camera, humans in front (a/b).** INKEY dubbed a proven ad
   with Symphony Translate & Dub → 20M+ impressions in France without
   reshoot. Smart+ = buying automation (module-level control); Symphony =
   creative generation/enhancement inside it. AI content needs AIGC label/
   clear disclaimer or ads are rejected/restricted (a). Pingo Doce AI-cat
   series: 5.33M pilot views, +162% engagement vs brand average — AI works
   as recurring character/series, labelled, not as fake human testimonial.
8. **Egypt today (c, Endless radar 2026-12-14):** @lambadaeg remix dance
   48.8M views (participation/share), @omarmarmoush 28.6M (fame/identity),
   Maggi 'double minced' budget-kitchen utility trending all week (save/
   share under price pressure), #الشعب_الصيني_ماله_حل comedy-invention
   format 315.6B cumulative. Lesson: Egyptian TikTok rewards do-it-with-me,
   football identity, budget utility, and absurd-invention comedy — an ad
   must enter one of those grammars natively or buy its way in via Spark.
9. **Participation mechanic (c):** Duolingo death/revival 1.7B impressions,
   KitKat heist tracker — give viewers a job (revive, track, vote, duet),
   not just a film. Declare the job in frame 0.

### Added QC checks
- [ ] ≥5 creator/native variants per angle OR written reason for single-face
- [ ] Spark budget reserved for organic-proven posts only (threshold pre-written)
- [ ] Search phrase in spoken + on-screen + caption; ≤3 relevant hashtags
- [ ] No other-platform watermark; originality/FYF check before publish
- [ ] AI label/disclaimer present; no AI fake testimonial/claim frame
- [ ] Participation job declared (duet/vote/track/revive) or consciously absent

## Hourly evolve additions (2026-12-15 00:11 EET, 20-ad measurement)
Evidence: `research/hourly-2026-12-15-0011-20-ads.md` (10 Egypt + 10
global; scores from published descriptions, metrics as reported).
Hit rates: face 19/20 · metric published 17/20 · series 14/20 ·
participation 13/20 · cultural grammar 12/20 · commerce 12/20 ·
sound 11/20 · Spark/paid 5/20 · disclosure mentioned 5/20 · search 2/20.

1. **Egypt availability gate (a/b).** Creator Rewards, TikTok Shop
   affiliate, Search Ads, Pulse Tastemakers, TikTok One: Egypt not
   stated/listed in official sources checked. Never build an Egypt
   plan on them without in-account/official launch proof. Egypt
   commerce that IS evidenced: Smart+ catalog + Spark + retargeting
   (Cotmasr ROAS 14 claimed, TikTok case) and brand deals.
2. **Sound is the new logo (b, measured cases).** Fan jingle licensed
   (Dr Pepper 151.3M-view original), paid jingle as reusable asset
   (Vita Coco 8K audio users), heritage remix (Cornetto), shaabi
   clips (Naqla). Brief one re-performable sound per campaign;
   check Commercial Music Library rights before trend-jacking —
   general library is not cleared for business (a).
3. **Participation brief design (b).** Open brief at scale (Yango
   Play Egypt: 1,419 creators, Branded Buzz), vote-decides-next-
   episode (Afia 42M views claimed), reply-to-question format (valU),
   UGC volume target (Unilever Egypt 13K+ pieces reported). Declare
   the job in frame 0; strangers must join without brand in room.
4. **Cultural re-shoot, not translation (b).** CeraVe as Egyptian
   Ramadan soap opera, El Abd Mouled hero-product formula, Pepsi
   Salah x Diab late-night football. Local grammar is the hook.
5. **Hook evidence (a, VidMob 1,678 ads/7.3B impressions):** everyday
   people + direct-to-camera > celebrity/logo-first. Celebrity works
   in Egypt anthem/football scale, but default TikTok hook = real
   face, brand as story hero. Early feed training is fast (~200
   videos, arXiv audit a) — niche consistency compounds.
6. **Disclosure = distribution protection (a).** Paid Partnership
   disclosure does not hurt recommendation; undisclosed commercial
   content can exit For You. AI content labelled (auto-label may be
   irremovable); Symphony output auto-labelled. Spark: creator
   authorization + 18+ only from 2026-03-15 (a) — contract check.

### Added QC checks (Gate 17)
- [ ] Egypt availability verified in-account for Shop/Rewards/Search/
      Pulse/TikTok One, or plan uses evidenced routes only
- [ ] One re-performable sound briefed; commercial rights checked (CML)
- [ ] Participation job declared frame 0 (duet/vote/reply/open brief)
- [ ] Paid partnership + AI labels on; Spark creator 18+ + authorization
- [ ] Search phrase spoken+on-screen+caption (only 2/20 used search)

## Source-bank additions (2026-12-15 10:11 EET, see ../../SOURCE-BANK.md)
Evidence: `research/hourly-2026-12-15-1011-20-ads.md` (8 Egypt + 12 global).

1. **Early additive branding, never logo slap (a).** System1/TikTok
   (887 ads, ~92K users): brand recognition in first 2s +57% happiness,
   -19% attention decay; sonic asset first 2s +191% awareness lift
   reported, logo-in-context +182%, fluent character +57% — but logo
   OVERLAY alone reduced awareness lift. Brand must act in the scene
   (sound, character, product in use), not sit on top of it.
2. **Text is often the first fixation (b, eye-tracking n=20).** Gen Z
   looked at on-screen text before faces; platform-native beat
   high-production; transparent commercial intent + originality won.
   Frame 0 needs readable text hook + native grammar, not polish.
3. **Search is a second feed with 7 intents (a, WARC/TikTok 2025).**
   Inspiration/experiential/relational/learning/research/solution/
   purchase. 86% Gen Z search TikTok weekly (US). Brief which intent
   the video serves; a purchase-intent video needs price/proof, an
   inspiration one needs save/share trigger.
4. **Algorithm claims expire (a, SIGIR 2025).** Sock-puppet audit
   findings reproduce poorly, hold short-term only. Date every
   algorithm rule in this skill; re-test on own account analytics
   before scaling spend on a folklore threshold (e.g. 70% completion).
5. **Egypt SMB proof (b).** Euphoria Denims EGP 1M/month organic
   reported; Naqla shaabi sound -> 305 UGC, installs +243% reported;
   Trident 70M views/12K creator videos reported BUT search-lift
   figure conflicts between secondaries (2.4% vs 2,377%) — quote
   neither without primary case.
6. **Efficiency > volume (b, measured pulls).** Scrub Daddy ~614K
   likes/video from ~170 posts vs Ryanair ~65K from 1,071; Duolingo
   median 878K views. Judge accounts by median + likes/video, not
   follower total or one viral outlier.

### Added QC checks (Gate 29)
- [ ] Brand acts in-scene in first 2s (sound/character/product-in-use);
      no logo-overlay-only branding
- [ ] Frame-0 text hook readable muted; native grammar over polish
- [ ] Search intent named (1 of 7) and proof matches that intent
- [ ] Algorithm rule relied on is dated + re-tested on own analytics
- [ ] Conflicting secondary metrics reconciled to primary or dropped

## Source-bank additions (2026-12-15 23:11 EET, see ../../SOURCE-BANK.md)
Evidence: `research/hourly-2026-12-15-2311-20-ads.md` (10 Egypt/Arab
avg 7.3 + 10 global avg 8.4, analyst-coded TikTok-system /10).

1. **Behaviour before brief (b, measured cases).** KFC Arabia Om Bdr
   (sales +15% record, CTR +91% vs benchmark), Pizza Hut UAE
   Pay-With-Trend, du LIVE-as-proof, Taj Misr guessing: Arab winners
   officialise an existing TikTok behaviour. Listening log (hacks,
   phrases, sounds users already attach to category) precedes brief.
2. **Creator waves -> Spark the winners (a/b).** Eternal Water 12
   waves/$6.24 CPM, Puy du Fou Spark beat made-for-paid (CPA -79%),
   Creative Challenge up to 30 creatives/10 days, new-creative
   variety -29% CPA (TikTok figure). Budget rule: many cheap creator
   cells first, paid money follows organic proof, never precedes it.
3. **Search is media, not metadata (a).** Chipsy Search banner ->
   intent +4.6% Brand Lift; Gap #1 TikTok search launch week; Ipsos
   ~1/4 search within 30s of opening; Search Hubs (World '26).
   Search rank + intent lift belong in KPI set beside views.
4. **Messaging is a TikTok conversion surface (a).** Messaging Ads
   to WhatsApp/Messenger + auto-DM on high-intent comments; reply
   <3 min up to 2.2x engagement (TikTok figure). Egypt route while
   Shop unverified: native video -> DM/WhatsApp -> COD confirmation,
   ads only in staffed hours.
5. **Measurement-grade honesty (a/b).** Egypt cases report views/
   awards/founder anecdotes; decision-grade = Brand Lift, qualified
   leads (Ford Saudi 40%), sales spike vs benchmark, CPA/ROAS.
   Label every figure; views never justify scale alone. Platform
   numbers (Events API +19%, Kantar 3.5x) are vendor/funded — direction.
6. **Disclosure + automation risk (a).** Disclosure raises ad
   recognition without measured brand cost (CHB 2023) and +30%
   authenticity (Ipsos via TikTok); undisclosed creator content is
   the DSA audit blind spot (5-8x minor targeting). >85% moderation
   automated — pre-publish check + appeal path ready.

### Added QC checks (Gate 39)
- [ ] Listening log attached: existing user behaviour/hack/phrase
      the brief officialises, or brief labelled invention-risk
- [ ] Creator-wave plan: >=5 cheap cells, Spark budget reserved for
      organic winners; no paid-first hero
- [ ] Search KPI declared (rank/intent phrase spoken+on-screen+
      caption); Search Hub/banner considered where available
- [ ] Conversion step in-app or DM/WhatsApp with <3 min reply rota
      in staffed hours; Egypt Shop/GMV Max/Creative Challenge
      availability verified in-account or not planned on
- [ ] Every reported figure labelled platform/agency/founder/
      tracker/Brand-Lift; scale decision needs decision-grade metric

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **TikTok Algorithm & Viral Channel — خوارزمية تيك توك والقناة الفيروسية** — TikTok Algorithm & Viral Channel — خوارزمية تيك توك والقناة الفيروسية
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
