# Facebook Algorithm & Viral Page — خوارزمية فيسبوك والصفحة الفيروسية

## When to use
Any Facebook decision: Feed vs Reels vs Groups, why reach collapsed or
scaled, Page architecture, unoriginal-content/monetisation risk. Load at
PIPELINE Stage 4 (angle/hook), Stage 9 (publish/distribution), Stage 10
(measure). Evidence: **(a)** official Meta statement/engineering/transparency
· **(b)** corroborated reporting, incl. labelled 2021 leaked-document
reporting · **(c)** heuristic — test it. **Meta publishes signal/prediction
categories, never weights (a).**

## Essence (الزتونة)
Facebook is **several ranking systems** (Feed, Reels, Video, Groups, Search,
Stories), each predicting per person: *how valuable is this post to this
viewer?* — from 100+ prediction models (like, comment, share, watch, hide,
report…) combined into one relevance score, minus integrity demotions (a).
Two inventories compete in Feed: **connected** (friends, followed Pages,
joined Groups) and **recommended/unconnected** (accounts you don't follow).
Followers only buy entry into the connected inventory — ranking still
decides if/when you're seen (a/b). Viral on Facebook = a post/Reel whose
predicted conversation + share + watch value stays high for strangers, so
the recommendation system carries it beyond your Page.

## How it decides — the official pipeline (a)
1. **Inventory:** recent posts (or posts with new activity) from connected
   sources; Community Standards violations excluded.
2. **Signals:** thousands — explicit (like/share/comment/follow) and implicit
   (viewing, dwell, skipping); about you, the post, the poster, and past
   engagement with similar content.
3. **Predictions:** personalised probabilities — will you comment, share,
   watch the video, will friends comment if you share, will it spark
   back-and-forth discussion — plus predictions that content is problematic
   and should get reduced distribution.
4. **Score & order:** higher predicted value ranks higher; recommended
   (unconnected) content is interspersed for discovery; format-diversity
   rules avoid e.g. video-after-video monotony (a/b).
Engineering essence (a): each prediction is P(action) × value weight, summed
into one objective — **long-term value**, calibrated by surveys asking how
meaningful an interaction was / whether a post was "worth their time".
Meta deliberately withholds some demotion signals so they can't be gamed (a).

### Signal hierarchy (evidence-graded)
| Rank | Signal | Grade | Note |
|---|---|---|---|
| 1 | **Conversation: comments, replies, back-and-forth between people** | (a) | The 2018 "meaningful interactions" priority; still named in current prediction examples (comment, friends-comment-if-shared, discussion) |
| 2 | **Shares (esp. shares that generate downstream comments/shares)** | (a) | Meta's own example of a value indicator worth predicting |
| 3 | **Watch behaviour on video/Reels: watch, completion, rewatch, dwell vs scroll-past** | (a/b) | Time-viewing predictions are a named model family; Reels behave like other swipe feeds (b) |
| 4 | **Reactions/likes, saves, profile/Page taps, follows-from-post** | (a/b) | Real, cheaper, weaker alone |
| 5 | **Relationship/affinity: past interaction with poster/topic, Group membership** | (a) | Connected inventory advantage; why Groups/community compound |
| 6 | Post features: format, recency, topic, link/domain quality, originality | (a) | Duplicate/unoriginal content is actively reduced (a, 2025) |
| 7 | Negative: hide, snooze, unfollow, report, "show less", fast scroll-past | (a) | Explicit user controls feed the models |
| — | **Integrity demotions override:** clickbait, engagement bait, fact-checked misinformation, borderline/policy-risk content, spam/fake engagement | (a) | Reduced distribution without removal is the standard penalty |

## Meaningful interactions — official promise, leaked-document lesson
- Official (a, Jan 2018): Feed would "prioritize posts that spark
  conversations and meaningful interactions between people", friends/family
  over public content; Pages warned reach/watch time could fall;
  engagement-bait explicitly demoted. Live video cited at ~6× interactions.
- **Leak reporting (b, historical):** the 2021 Facebook Files (WSJ, from
  Frances Haugen's documents) and Washington Post reporting described the
  internal MSI scoring: reactions/reshares weighted ~5× a like at one point,
  significant comments/messages/reshares far higher; internal research found
  angry-reaction posts disproportionately toxic/misinforming, and the extra
  angry weight was reportedly zeroed in 2019. Lesson, not a tactic: **any
  single engagement proxy, weighted hard, gets gamed by outrage** — Meta has
  since added integrity/survey counterweights (a/b). Build conversation you
  can defend in public; outrage reach is borrowed and demotion-prone.
- Current language (a): Transparency Center speaks of predicted value/
  relevance, not "MSI" — quote the mechanism, not the 2018 slogan.

## Satisfaction vs watch time
Meta, like YouTube, calibrates with surveys (meaningful / worth-your-time)
and combines behavioural + survey-based predictions (a). But Feed's social
graph adds what neither rival has: **who** interacts matters — a comment
from a friend, a share into a Group, discussion among people who know each
other are predicted-value multipliers (a/b). Design for *people talking to
each other about it*, not only watching it alone.

## Cold start / test pools
- Known (a): a Page post enters followers' connected inventory and must win
  ranking there; recommendation to unconnected viewers is a separate system
  with its own predictions. Post-level insights in Professional Dashboard
  show distribution limits; Support Home shows recommendation/monetisation
  risk (a/b, 2025).
- Inferred (b/c): early response from your warmest audience (followers,
  Group members) is the test sample; strong conversation/share/watch rates
  there predict stranger value and unlock recommended distribution in waves.
  No pool sizes/thresholds are published — "post and pray for the first hour"
  is a heuristic, not a rule. Recency matters more in Feed than in
  YouTube Search; an old post with new comment activity can re-enter
  inventory (a).
- Cold Page levers (b/c): Reels for unconnected discovery (native, original,
  no other-platform watermark), Groups for connected conversation (value
  first, no link-dropping), profile/Page completeness + consistent topic so
  classification is unambiguous.

## CTR / completion / share / save / comment hierarchy (by surface)
- **Feed post:** stop-scroll (first line + visual) → comment conversation →
  share-to-friend/Group → save → reaction. Link posts fight clickbait
  demotion; put value natively, link in comments only if it serves readers
  and policy allows (b/c — test, don't assume).
- **Reels:** skip-stop (frame 0) → completion/rewatch → share (Messenger/
  WhatsApp forwarding is Facebook's native share path, b) → comment → follow.
  Same design order as TikTok/Shorts, older + more family/Group-driven
  audience: legibility and share-to-a-specific-person beat trend slang (c).
- **Groups:** question/advice posts that members answer each other > Page
  broadcasts. Admin/mod trust is a distribution asset; spam burns it (b).
- **Live:** conversation density is the product; schedule, pin the question,
  reply by name (a/b).

## Build a viral Page (system)
1. **One audience, one promise, native formats:** Reels (discovery) + Feed
   posts (conversation) + Group (community) as one system, same topic lane.
2. **Format fingerprint:** recognisable frame 0, caption voice, recurring
   premise/character; each instalment standalone for strangers (see
   `character-and-format-fingerprint`).
3. **Conversation design:** ~50/50 contest, advice-seeking, identity tag,
   local/dialect specificity — questions people answer *each other* on.
   Reply to early comments fast, pin the best thread, turn top comments
   into next posts (b; triggers in `engagement-share-comment-secrets`).
4. **Share design:** name the receiver; family/Group relevance ("send to
   your mother who…"); practical value worth forwarding on WhatsApp.
5. **Cadence (c):** sustainable daily-ish Reels while testing + fewer,
   stronger Feed conversation posts; no official frequency boost. Protect
   quality/originality — volume of filler trains demotion, not reach.
6. **Analytics loop (weekly):** reach split (followers vs non-followers),
   watch/completion for Reels, comments+shares+saves per 1,000 reach,
   negative feedback (hides/reports), follower conversion, post-level
   distribution warnings. Judge vs your format median, by surface.
7. **Kill/scale:** scale = winner's premise re-shot with new variable +
   Group discussion post + follow-up answering top comments. Kill = 3+
   tests below median on conversation+share rate → retire format. A Reel
   with views but no shares/comments is rented reach; a post with modest
   reach but dense conversation is a compounding asset (c).

## Policy & monetisation traps
- **Unoriginal content (a, Jul 2025 crackdown):** repeatedly reusing others'
  videos/photos/text without meaningful enhancement → lose monetisation
  access for a period + reduced distribution on *everything* you share;
  duplicate videos' distribution cut so the original gets the views.
  Stitching clips or adding a watermark ≠ enhancement. Reaction/commentary/
  trend-with-your-take and properly licensed + transformed use are the
  allowed side. Check Professional Dashboard/Support Home for flags.
- **Engagement bait** ("comment YES", tag-10-friends, vote-by-reaction
  gimmicks): demoted since 2018 (a). Engineer real conversation instead.
- **Clickbait / sensational links, misinformation:** demoted; fact-check
  ratings reduce distribution (a).
- **Fake engagement / spam behaviour:** account action + distribution cuts;
  Meta reported action against ~500k such accounts in the 2025 update (b).
- **Monetisation eligibility** (Partner/Content Monetization policies,
  originality, country/program terms) changes — verify live terms before
  planning revenue; never build the business on one program's payout (b).
- Health/finance claims: substantiate, disclose, no cure/before-after bait —
  integrity demotion + ad-account risk (PIPELINE truth gate).

## Measurable gates (internal (c) targets — not Meta thresholds)
- [ ] First line + frame 0: topic + tension legible muted in ≤1 s
- [ ] Conversation trigger declared; answerable ≤5 words; ~50/50 split
- [ ] Share receiver named; save reason present or consciously absent
- [ ] Reels: completion % ≥ format median; Feed: comments+shares/1k reach
      ≥ median; non-follower reach share tracked
- [ ] Originality: filmed/created by you or meaningfully transformed;
      no other-platform watermark; no bait wording
- [ ] Negative feedback (hides/reports per 1k reach) not rising vs median
Diagnose in order: stop-scroll → conversation/share → originality/
eligibility flag → audience-fit. Check Dashboard insights before theorising.

## Sources (official first; leak labelled)
- Meta, "Bringing People Closer Together" (Jan 2018) — meaningful
  interactions, friends/family priority, engagement-bait demotion:
  https://about.fb.com/news/2018/01/news-feed-fyi-bringing-people-closer-together/
- Meta, "How Does News Feed Predict What You Want to See?" (2021) —
  inventory→signals→predictions→score, survey-calibrated long-term value:
  https://about.fb.com/news/2021/01/how-does-news-feed-predict-what-you-want-to-see/
- Meta Engineering, "News Feed ranking, powered by machine learning" (2021):
  https://engineering.fb.com/2021/01/26/core-infra/news-feed-ranking/
- Meta, "How AI Influences What You See on Facebook and Instagram" (2023) —
  system cards, connected vs unconnected, integrity demotion, controls:
  https://about.fb.com/news/2023/06/how-ai-ranks-content-on-facebook-and-instagram/
- **Leak reporting (b):** WSJ Facebook Files / Haugen testimony coverage —
  MSI weights and outrage side-effects as reported from internal documents:
  https://techcrunch.com/2021/10/05/facebook-whistleblower-frances-haugen-testifies-before-the-senate/
- Reporting on Meta's Jul 2025 unoriginal-content crackdown (a/b):
  https://techcrunch.com/2025/07/14/following-youtube-meta-announces-crackdown-on-unoriginal-facebook-content/

## Source-bank additions (2026-12-14, see ../../SOURCE-BANK.md)
- Ranking = inventory → signals → predictions → relevance score, mixing
  connected + recommended content. https://engineering.fb.com/2021/01/26/core-infra/news-feed-ranking/
- Originality is a ranking input: reposted/unoriginal content is demoted
  (reported 2025 crackdown, grade c until Meta doc cited). Engagement bait
  and clickbait are demotion triggers — never use them.

## Hourly additions 2026-12-14 18:11 EET (system cards + Widely Viewed + Advantage+)
- **Reels card predictions (a via quoted card, Jun 2026):** watch time,
  completion, watch-vs-skip, like, **share to WhatsApp / share via
  Messenger / how many people**, keep-watching-session, start-session,
  move-to-next, see-more/see-less, hide. Signals include others'
  completions/skips, length, author, topic match, **whether original**.
  Design order: finishable + privately sendable to a named person >
  publicly likable. Muted-in-chat legibility (captions) is a share
  feature, not accessibility garnish.
- **Feed mix measured (a data, US Q2 2026 Widely Viewed):** recommended
  unconnected 36.6% (peak 41.0% Q4 2025, now easing 2 quarters),
  friends 20.2%, followed Pages 14.8%, joined Groups 14.6%, link posts
  1.1% of views. Implications: (1) strangers are the biggest slot —
  every post standalone; (2) Groups ≈ followed Pages — community is a
  channel, not a comment section; (3) link posts are near-invisible —
  native value first, link only as reader service. US organic Feed
  only; Egypt direction, not Egypt numbers.
- **Your Algorithm (a, Oct/Nov 2026):** users edit Interested/Not-
  Interested topic lists in plain language; interests drive 4 retrieval
  sources, exclusions filter every funnel stage; quality requests
  (less AI/suggestive) map to demotion signals. You cannot see/buy
  settings — your only lever is unambiguous topic + format consistency
  so classification lands in the right interest bucket. Topic drift =
  retrieval mismatch.
- **Originality definition tightened (a, Mar 2026):** original =
  filmed/produced by owner, or third-party material with genuinely new
  information/analysis/storyline enhancement. Unoriginal = watch-along,
  facial reaction, stitching clips, narrating what's on screen, borders/
  captions/speed-change edits. Meta-reported: original Reels views +
  time ~doubled H2 2025 YoY; Oct 2025 recommendations surfaced 50% more
  same-day Reels (freshness matters, reported b). Since Jun 2025 every
  video (except Stories/Live) is a Reel, no length cap.
- **Advantage+ creative audit (paid; b/c):** Meta lists ~30
  enhancements (16 gen-AI: animation, music, overlays, background
  generation, text generation/improvements, visual/video touch-ups,
  translation...), some default-on, Business Suite default-on; pharma/
  special categories may get fewer. Keep placement-fitting when you
  lack native cuts; turn OFF anything rewriting offer text, product
  image, voice/face, or destination unless preview-approved. Check 3
  places: ad Enhancements, Advanced preview Advantage+ tab, account
  Advertising settings test-features. No Meta lift data post-2022 for
  enhancements alone — test on/off, don't trust defaults. Health
  claims: AI-rewritten text is still your legal claim.
- **Creator Fast Track (b, Mar 2026):** US/Canada only, $1-3k/mo x3mo,
  15 Reels/30d — not an Egypt plan; signal is Meta paying for original
  supply, reinforcing originality economics.
- **Measured 18:11 (20 ads):** SHR/COM/F0/VIS 20/20, SAV 1/20 (utility
  only, 3rd platform), FPR 11/20 but Egypt rented except B.Laban owned
  apology format (returned year 2) — format > celebrity. Backlash
  lesson: attacking a loved incumbent flipped conversation negative,
  ad removed; sentiment gates conversation value.

## Hourly evolve additions 2026-12-15 03:11 EET (GEM/Andromeda + exit predictions + 20-ad measure)
- **Exit > likes (a/c):** Reels card ~10 predictions, only 1 like, 4 exit
  (skip/hide/see-less/leave); UTIS surveyed true-interest-match beyond
  watch time (old heuristics 48% precision, Meta-reported). Gate: first
  2s prevent skip AND promise topic right niche recognises.
- **Creative is targeting (a Meta-reported / c secondary):** GEM central
  ads model + Andromeda retrieval + Advantage+ — distinct concepts/
  personas per ad set beat interest stacks and near-duplicate variants
  (look-alikes share learnings). QC counts distinct ideas, not ad count.
  Meta-reported GEM gains (+3.5% FB clicks etc.) are vendor figures.
- **Caption gate, link not gate (a/c):** unrelated/long captions,
  hashtag spam, bait → followers-only/demonetised; clean link not
  officially demoted. Caption relevant, <=5 hashtags, no bait CTA.
- **Learning discipline (c):** ~50 optimisation events/week/ad set or
  consolidate/move up-funnel; creative/targeting/event edits reset
  learning — batch edits, never drip-edit live winners.
- **Measurement honesty (c):** CAPI dedupe event_name+event_id 48h,
  EMQ/coverage before trusting ROAS; scale on Conversion Lift/geo
  holdout where feasible, not Ads Manager attribution alone.
- **Measured 03:11 (20 ads, Facebook lens):** Egypt/Arab 4.8/10 vs
  global 7.7/10; Egypt save 0/10, group/community 0/10, brand-early
  2/10, CTA 2/10, credible metric 2/10; conversation/private-share
  9/10 borrowed from singer/season. Banque Misr Facebook split
  reported 71M views = 5.3K shares + 2.8K comments/2 days: counter
  ≠ conversation. Fix: owned format (B.Laban) + variant system
  (Almarai) + save-version + Group post + published FB split.
- **Gate 20 Facebook QC:** frame0 muted legible; exit-prevention hook;
  named private-share receiver; save reason or conscious absence;
  group/community path; brand in joke/product/price early; distinct-
  concept count declared; caption relevant no bait; CAPI dedupe
  checked; judge shares+comments+saves/1k reach vs own median.

## Hourly evolve additions 2026-12-15 17:11 EET (FB split + length peak + CTWA)
- **FB split or it didn't happen (c cases):** NBE published 710M+
  Facebook-only reported; Amr Diab split FB 391.4M of 1.557B reported.
  Most Egypt heroes publish cross-platform only. Gate 33: report FB
  counter + shares/comments/saves per 1k views, paid labelled.
- **Length peak (b, Socialinsider 23.6M videos):** FB Reels engagement
  peaks 120-180s, >3min near-peak; avg FB engagement 0.15%, Reels
  0.18%, links 0.05% (25M posts). Hero 2-3min native on FB; cutdowns
  serve TikTok/Shorts. Posting -22% YoY, engagement flat: fewer,
  better. Buffer median reach 403/post (52M posts, vendor sample).
- **Originality account risk (c, Meta Jul 2025/Mar 2026 reported):**
  repeat unoriginal = reduced distribution on everything + ~90d
  monetisation loss; own content across own Pages allowed; duplicate
  copies cut so original wins. Check Support home before season.
- **Conversation ethics (b paper):** engagement-weighted ranking
  amplifies polarization (Germano et al. 2026, MSI evidence). Design
  awe/utility/lyric conversation, never outrage bait; sentiment gate
  scales with comment volume.
- **Egypt commerce = CTWA (c):** click-to-WhatsApp free entry window
  up to 7d if reply <=24h reported; marketing template $0.0644 Egypt
  reported 1 Oct 2026 — reply speed cuts media cost. Opt-in required.
- **Measured 17:11 (20 ads, FB lens):** Egypt/Arab 5.6 vs global 7.4
  analyst-coded; Egypt wins counters, loses split/save/group/CTWA
  design; B.Laban owned format 7.2 = Egypt proof.
- **Gate 33 Facebook system QC:** FB split published; shares+comments+
  saves/1k views vs own median; 120-180s hero or justified shorter;
  originality standing checked; caption relevant <=5 hashtags no
  bait; CTWA reply SLA <=24h staffed; sentiment checked before
  scaling conversation.

## Source-bank additions (2026-12-16 05:11 EET, see ../../SOURCE-BANK.md)
Evidence: `research/hourly-2026-12-16-0511-20-ads.md` (Egypt/Arab
6.2/10 vs global 6.6/10 analyst-coded, Facebook lens).

1. **Negative feedback is the documented penalty (c/a).** Show less/
   hide/Not interested temporarily lowers similar-content score for
   that user; no public angry-reaction formula. Wrong-audience reach
   trains exclusion — narrow promise beats broad bait. Monitor
   hide/see-less rate where available, not just comments.
2. **Public corpus = search inventory (a/b).** Groups Search hybrid
   lexical+semantic (MTML clicks/shares/comments) + AI Mode answers
   from public Groups/Reels/posts. Write posts as searchable Q&A:
   exact member words + concept, public Group/Page version exists.
   Private-only content cannot be retrieved/cited.
3. **Comment quality diffuses (a).** Social-feedback comment ranking
   raised viewed quality 0.2->0.45 and response quality (Berry
   experiment); intimate/positive comments drive satisfaction beyond
   count (ICWSM 2017). Seed first comments with story/utility, pin
   best, reply with substance in first hour — staffed, never fake.
4. **Dwell is relative, click-return is disappointment (a).** Time
   vs other stories signals relevance; predicted post-click time +
   bounce-back penalises headline/landing mismatch. Pause density
   in post, payoff honesty on link.
5. **Live = simultaneity (a).** Live ranked up while live, >3x time
   vs replay (Meta 2016); graphics-only voting polls reduced. Real
   host interaction + comments-per-minute staffing; replay re-hooked
   as Reel, not raw dump.
6. **Fatigue is creative-level, cost-defined (c, Meta-quoted).**
   Creative limited >past cost/result, fatigue >=2x; all Page
   exposures count, new campaign resets nothing; Meta target
   2-3/person/7d reported. Refresh = materially different concept
   via creative test + keep winner running, or widen audience.
7. **Diversification counted in concepts (c).** Andromeda groups
   look-alikes, learnings shared; >=20 diversified ads Advantage+
   sales (Meta guide reported), Creative diversity column check.
   314-card audit: distinct texts = concept ceiling. Audit first
   frames, not card count.
8. **Three distribution states (a).** Removed (Standards) vs reduced
   (Distribution Guidelines: borderline/sensational-health/
   unoriginal) vs not-recommended (allowed, not for strangers).
   Diagnose reach drops in that order: Account Status/Support home
   first, then format, then competition.

### Gate 46 — Facebook system QC v2 (added 2026-12-16 05:11)
- [ ] FB split + shares/comments/saves per 1k views, paid labelled
- [ ] Public searchable version: exact audience words + Q&A shape
- [ ] First-comment quality seed + pinned best + staffed replies
- [ ] Negative-feedback risk checked (promise/audience match)
- [ ] Originality + AI-label standing checked (Support home)
- [ ] Paid: distinct-concept count + Creative diversity + fatigue status
- [ ] CTWA/commerce path staffed <=24h reply where selling
- FAIL: cross-platform counter only, bait comments, unlabelled realistic AI, look-alike ad pile

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Facebook Algorithm & Viral Page — خوارزمية فيسبوك والصفحة الفيروسية** — Facebook Algorithm & Viral Page — خوارزمية فيسبوك والصفحة الفيروسية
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
