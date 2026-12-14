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
