# PIPELINE — صناعة أفضل إعلان في العالم (End-to-End Workflow)

> One system, twelve stages, no stage skipped. Research → psychology → offer →
> creative → media → SEO → closing, in that order, Egypt/dialect aware, with an
> ethics/QC gate before any money is spent.
>
> **Golden rule:** no creative before offer + positioning; no spend before
> QC 8/8 + pre-written kill/scale thresholds; no claim without proof on file.

## 0. Trend Idea Mining — قبل البريف والسكربت
Skill: `skills/trend-idea-mining`. Trend Brief بمصدرين وسكور ≥6/8 قبل أي سكربت إعلان.

## How to use this pipeline

- Work top to bottom. A stage is done only when its **exit gate** passes —
  not when its output merely exists.
- Every stage writes one named artifact. Keep artifacts in one campaign folder
  so the next stage (and the next person) can audit inputs, not just outputs.
- Time boxes are for one campaign cycle with inputs ready. If a stage blows
  its box, the usual cause is a missing input from the stage before — go back,
  don't push forward.
- Skills live in `skills/<name>/SKILL.md`. Load the routed skill(s) at the
  start of the stage; don't improvise the stage from memory.
- Label every number as **measured**, **assumption**, or **target** until it
  is measured. Assumptions are allowed; unlabelled assumptions are not.

## Stage map

| Stage | Name | Primary skill(s) | Time box |
|---|---|---|---|
| 0 | Brief | marketing-plan | 1–2 h |
| 1 | Research | social-listening + lead-research | 0.5–2 d |
| 2 | Competitor analysis | competitor-ad-analysis | 0.5–1 d |
| 3 | Psychology & offer | customer-psychology-desire + offer-architecture + sales-closing-legends | 0.5–1 d |
| 4 | Angle & hook | hook-and-copywriting | 2–4 h |
| 5 | Prompt | ad-prompt-engineering | 1–3 h |
| 6 | Production | ad-directing-production + visual-direction + film-style-library-99 (pick 1 of 99 code film styles before prompts) + **Arabic Quality System: arabic-ai-voice-pronunciation (heard) + arabic-video-typography (read) + **platform-text-safe-zones (any burned text: coordinates locked at plan, overlay QC before publish)**, all gates mandatory** + shortform-clipping | 0.5–3 d |
| 7 | QC | ad-qc-gates | 1–2 h |
| 8 | SEO & landing | ads-seo + cro-ab-testing | 0.5–1 d |
| 9 | Publish | publishing-distribution + paid-media-ops + platform algorithm skill (below) | 2–4 h |
| 10 | Measure | paid-media-ops + campaign-analysis | daily, 30 min |
| 11 | Iterate | cro-ab-testing + outreach-gtm | weekly, 0.5 d |

---

## Stage 0 — Brief

- **Input:** business facts (product, price, margin if known, geography,
  capacity), the one commercial goal, deadline, budget ceiling, hard
  constraints (compliance, claims we may/may not make, channels off-limits).
- **Skill routing:** `marketing-plan` (template:
  `templates/marketing-plan-template.md`).
- **Output:** one-page brief — audience moment, promise, proof available,
  offer sketch, single success metric, owner + approver.
- **Exit gate:** the offer can be written in one sentence a stranger
  understands; goal is a number with a date; approver named. If the promise
  needs a claim we cannot prove, rewrite the promise now, not at QC.
- **Time box:** 1–2 h. Longer means the goal or the offer is not decided —
  escalate, don't draft around it.

## Stage 1 — Research

- **Input:** signed brief; where the audience actually talks (groups,
  comments, reviews, search queries, sales calls, WhatsApp threads with
  consent).
- **Skill routing:** `social-listening` (voice of customer) +
  `lead-research` (who/where the buyers are, reachable channels).
- **Output:** phrase bank (verbatim lines, dialect preserved), trigger list
  (moments that make people buy), ICP card (segment, circumstance, JTBD
  sentence, awareness level), source links for every claim about the market.
- **Exit gate:** every key insight traces to a verbatim quote or a counted
  source — no "people probably feel…" without evidence. At least one trigger
  moment is specific enough to stage in frame 0 of an ad.
- **Time box:** 0.5–2 d depending on market familiarity. Stop when new
  sources stop adding new phrases (saturation), not at a fixed count.

## Stage 2 — Competitor analysis

- **Input:** phrase bank + ICP; competitor list (direct, indirect, and the
  "do nothing" alternative).
- **Skill routing:** `competitor-ad-analysis`.
- **Output:** teardown table per competitor — angle, hook, proof, offer,
  price anchor, landing, longevity (how long the ad has run), links/screenshots;
  gap angles nobody is using; angles that are saturated and must be avoided.
- **Exit gate:** every teardown row has a link or capture and a longevity
  signal; at least two credible gap angles identified; no angle copied
  verbatim from a competitor.
- **Time box:** 0.5–1 d. Longevity beats opinion: an ad running for months is
  evidence; a beautiful ad from yesterday is a hypothesis.

## Stage 3 — Psychology & offer

- **Input:** ICP + phrase bank + teardown gaps; product truth (what it does,
  what it does not do, real capacity, real margins).
- **Skill routing:** `customer-psychology-desire` (desire ladder, deep
  drive) + `offer-architecture` (value equation, entry/core/premium) +
  `sales-closing-legends` (objection map, closing principles).
- **Output:** desire-ladder step we sell at; value-equation worksheet
  (dream outcome × perceived likelihood ÷ time delay × effort); tiered offer
  (entry / core / premium) with bonuses mapped to named objections, guarantee
  we can actually honour, honest scarcity only (real capacity/deadline);
  objection map with a truthful answer for each.
- **Exit gate:** every lever in the offer is true and deliverable today;
  guarantee terms written plainly; scarcity is real or removed; positioning
  fits one sentence: "For [audience], [brand] is the [category] that
  [one difference], unlike [leader]."
- **Time box:** 0.5–1 d. This is the highest-leverage stage — a weak offer
  cannot be rescued by creative.

## Stage 4 — Angle & hook

- **Input:** positioning, offer, objection map, phrase bank, gap angles.
- **Skill routing:** `hook-and-copywriting`.
- **Output:** 6 angles (e.g. enemy, identity, proof, mechanism, story,
  curiosity) × 3 hooks each = 18 hooks, each with the visual first frame it
  implies and the proof it will show; shortlist of hooks to produce.
- **Exit gate:** each shortlisted hook passes the 1-second test — a cold
  viewer gets the tension/promise in ≤1 s, muted; no hook promises what the
  offer/proof cannot deliver; hooks use the audience's own words where possible.
- **Time box:** 2–4 h. Quantity first, then cut ruthlessly against the gate.

## Stage 5 — Prompt

- **Input:** shortlisted angle/hook pairs; brand assets (logo, product shots,
  colours, fonts); format list (9:16 / 4:5 / 1:1, durations).
- **Skill routing:** `ad-prompt-engineering`.
- **Output:** production-ready prompts for image/video/copy — subject, action,
  setting, lighting, composition, safe space for captions/CTA, negative
  prompts, seed/variation plan, and the exact on-screen text per frame.
- **Exit gate:** every prompt carries negatives + caption safe space; text to
  be rendered is spelled out verbatim (no AI-invented copy in the image);
  dialect/Arabic text handled as words, checked for ligature breaks.
- **Time box:** 1–3 h. A prompt that needs luck is not finished — lock the
  variables that matter, vary one at a time.

## Stage 6 — Production

- **Input:** locked prompts, hooks, brand assets, proof assets (real,
  consented), voice/casting decision.
- **Skill routing:** `ad-directing-production` (shoot/generate + edit) +
  `visual-direction` (look, hierarchy, brand consistency) +
  `shortform-clipping` (cutdowns, captions, hooks-first edits).
- **Output:** creative set per angle in 9:16 / 4:5 / 1:1, captioned, muted-
  first, frame 0 = the hook moment (no logo intro), CTA end-card, source
  files + export log.
- **Exit gate:** each creative reads muted, at 168 px thumbnail size, and in
  the first 2 seconds; captions ≤6 words per line and error-free; proof shown
  is real and consented; nothing in frame contradicts the offer terms.
- **Time box:** 0.5–3 d depending on shoot vs generated vs UGC. UGC speed is
  a feature — don't polish the authenticity out of it.

## Stage 7 — QC

- **Input:** full creative set, offer terms, claim/proof file, landing URL.
- **Skill routing:** `ad-qc-gates`.
- **Output:** scored QC sheet per creative (8/8 required), fix list for
  failures, compliance check (platform policy + category rules, e.g.
  supplement/health claim limits and required disclaimers).
- **Exit gate:** 8/8 pass on every creative that will spend; no fake proof,
  no invented numbers, no before/after or cure claims where prohibited;
  disclaimer present where required. A fail sends the creative back to
  Stage 5/6 — never "launch and see".
- **Time box:** 1–2 h. QC is cheap; a banned account or a refund wave is not.

## Stage 8 — SEO & landing

- **Input:** offer + angles; keyword demand data; landing page or
  WhatsApp/lead destination.
- **Skill routing:** `ads-seo` (intent clusters, ad groups) +
  `cro-ab-testing` (landing structure, message match, test design).
- **Output:** keyword clusters by intent (problem / category / product+price /
  brand), ad-group map, landing page whose H1 matches the ad promise word
  for word in meaning, FAQ from the objection map, tracking verified
  (pixel/events/UTM, test conversion fired and seen).
- **Exit gate:** message match ad → landing → offer with no bait-switch;
  tracking test conversion recorded end-to-end; page loads fast on a mid-range
  phone on mobile data.
- **Time box:** 0.5–1 d. Search captures demand the ads create — skipping this
  stage donates that demand to competitors.

## Stage 9 — Publish

- **Input:** QC-passed creatives, landing + tracking, budget, test matrix.
- **Skill routing:** `publishing-distribution` (channel plan, scheduling,
  organic + paid sequencing) + `paid-media-ops` (campaign structure, budgets,
  audiences) + **one platform algorithm skill per destination platform**
  (see "Platform algorithm wiring" at the end of this file):
  `youtube-algorithm-viral` / `tiktok-algorithm-viral` /
  `facebook-algorithm-viral`. The same creative is re-packaged per platform;
  never cross-post a file with another platform's watermark. TikTok cells:
  creator-volume variants + Spark-on-proven-organic budget line + search
  phrase (spoken/on-screen/caption) + FYF originality/AI-label check
  (Gate 10); Smart+/Symphony automation set module-by-module, human rejects.
- **Output:** live test matrix (angle × hook × audience cells), daily budget
  per cell, pre-written kill/scale thresholds (spend cap, minimum sample,
  target CAC/CVR range labelled assumption until measured), launch checklist
  signed.
- **Exit gate:** tracking verified on the live ads (not just in preview);
  thresholds written before spend starts; one variable differs per cell so
  results are interpretable; naming convention applied.
- **Time box:** 2–4 h to launch. The test then runs to its pre-set sample —
  no peeking-and-killing before the minimum sample unless a hard stop
  (compliance, broken link, wrong price) fires.

## Stage 10 — Measure

- **Input:** live campaign data; sales/CRM/WhatsApp outcomes; spend ledger.
- **Skill routing:** `paid-media-ops` (in-flight optimisation) +
  `campaign-analysis` (funnel diagnosis).
- **Output:** daily funnel read — thumbstop → hold → CTR → CVR → CAC →
  payback — per cell, with the bottleneck named (creative? landing? offer?
  audience?) and cash triangulated against actual orders/revenue, not
  platform-reported conversions alone.
- **Exit gate (per review):** every cell is classified scale / hold / kill
  against the Stage 9 thresholds; discrepancies between platform numbers and
  cash are explained or flagged, never averaged away.
- **Time box:** 30 min daily during a test; one deeper read at test end.

## Stage 11 — Iterate

- **Input:** measured funnel, objection log from real replies/calls, winner
  and loser creatives.
- **Skill routing:** `cro-ab-testing` (next test design) + `outreach-gtm`
  (follow-up, partnerships, next segment/channel).
- **Output:** winner scaled in controlled steps; objection ads answering the
  top real objections; follow-up sequence updated (WhatsApp/email day
  0/1/3/7); learning log entry — hypothesis, result, decision, next test;
  prompt + result pairs archived as reusable assets.
- **Exit gate:** learning logged in writing (not just in someone's head);
  exactly one next hypothesis queued; scaled budget still inside payback
  limits measured in Stage 10.
- **Time box:** 0.5 d weekly. Iteration is where compounding happens — protect
  this slot.

---

## The weekly loop

```
teardown (Stage 2) → hypothesis (Stage 4) → test (Stages 6–10)
        ↑                                          ↓
learning log (Stage 11) ← scale / kill ← measured result
```

- One loop per week minimum while a campaign is live.
- Winners become the new control; losers become objection/FAQ material.
- Archive every prompt with its result: prompt + spend + funnel numbers.
  That archive is the asset that makes the next campaign faster.

## Non-negotiables (all stages)

1. **Truth gate:** no fake proof, invented numbers, fake scarcity, or claims
   the product cannot support. Soft/illustrative claims are labelled as such.
2. **Order gate:** offer + positioning before creative; QC + thresholds
   before spend; tracking verified before launch.
3. **Dialect gate:** audience language verbatim where possible; Arabic text
   split by words only, never characters; captions checked by a native reader.
4. **Cash gate:** platform metrics guide, cash decides. CAC and payback are
   computed from real orders.
5. **Learning gate:** a test without a written learning did not happen.

## Why this beats the source repos

Integration: research + psychology + offer + creative + media + SEO + sales
closing in one system instead of disconnected tactics, Egypt/dialect aware,
with ethics/QC gates built in rather than bolted on. See `SOURCES.md` for
what was adapted from where, and `examples/` for a full worked plan.

## Wiring update 2026-12-14
- Production stage: load skills/ai-video-ad-directing (camera/continuity/voice emotion/editing rhythm) + ad-prompt-engineering surgical-edit formula.
- Every stage exit: PDCA.md Check gate; weekly Act review with quality-monitoring dashboard + experiment log.
- Research stage sources: research/experts-top20-videos.md, ai-video-top10.md, best-ads-top10-analysis.md, books-*-top10.md.

## Wiring update 2026-12-14 — Engagement + Visual Neuroscience
- Stage 4 (Angle & hook): load skills/engagement-share-comment-secrets —
  declare ≥2 share triggers (STEPPS), ≥1 comment trigger (~50/50 contest,
  answerable ≤5 words), save reason, loop map with open/close times.
  Exit gate adds: triggers declared in writing before production.
- Stage 5 (Prompt): load skills/visual-neuroscience-framing — every
  prompt states grid position (1080×1920 px/%), angle, shot size, gaze,
  negative-space side, palette 60/30/10, one saturated accent.
- Stage 6 (Production): pacing log — state change every 2–5 s; angle log
  per cut (30°/180° rules); colour judged on final ground (Albers).
- Stage 7 (QC) measurable gates: frame-0 muted 168px 1s test; centring
  ±30px of declared grid point; safe zones (top 220 / bottom 420 / right
  rail clear); hook contrast ≥7:1 target, ≥4.5:1 floor, grayscale pass;
  one focal point squint test; comment/share trigger present on screen.
- Stage 10 (Measure): shares/comments/saves per 1,000 views vs baseline;
  retention dip >5 pts in 1 s = fix that second next iteration.
- Research: research/books-visual-engagement-top10.md (10 books, essence
  format), research/ESSENCE-INDEX.md (no name-only entries rule).

## Expansion 5 — Ahmed Ibrahim channel (13/13) + Trend launch (2026-12-14)
- Stage 4: hook button declared, ethical only (curiosity/laughter) — `brain-first-content-kitchen`.
- Stage 5/6: centre-by-cm, colour harmony, frame-QC zero dead frames, standalone cold-viewer title.
- Stage 3: format+fingerprint + character 3-circles test — `character-and-format-fingerprint`.
- Stage 0/11: signal-vs-noise audit of hooks and inputs — `signal-vs-noise-attention`.
- Research: `research/ahmed-ibrahim-channel-analysis.md` (claims audited; goldfish myth flagged).
- Launch: `MARKETING.md` + `TREND-PLAN.md` (legitimate trend plan, scenario estimates labelled).

## Platform algorithm wiring — YouTube / TikTok / Facebook (2026-12-14)
Distribution is not one stage with three uploads; each platform ranks by a
different objective, so Stage 4 declares the platform gates, Stage 9
publishes per platform, Stage 10 reads per platform. Evidence grades inside
each skill: (a) official · (b) corroborated/leak reporting, labelled ·
(c) heuristic. No platform publishes weights or test-pool thresholds —
any gate below is an internal target vs your own format median.

| | YouTube | TikTok | Facebook |
|---|---|---|---|
| Skill | `skills/youtube-algorithm-viral` | `skills/tiktok-algorithm-viral` | `skills/facebook-algorithm-viral` |
| Objective (essence) | Viewer **satisfaction** ("valued watchtime", surveys) — automated word of mouth | **Retention + time spent** per viewer (official predictions; 2021 leak, labelled) | Predicted **value/conversation** per person, connected + recommended inventory |
| Choice metric | CTR (long-form) / % chose to view vs swiped (Shorts) | Skip-stop in first ~2 s | Stop-scroll (Feed) / skip-stop (Reels) |
| Satisfaction metric | AVD + average % viewed, likes/shares, surveys | Completion, rewatch/loop, share/save | Comments/back-and-forth, shares, watch/completion |
| Cold start | Topic/channel affinity match → widening waves | Classification (topic/sound/language) → exploration → widening | Followers/Group test → recommended (unconnected) distribution |
| Fatal trap | Reused/inauthentic content (channel-level monetisation), borderline demotion | FYF-ineligibility (unoriginal, bait, watermarks) | Unoriginal content (monetisation + all-post distribution cut), engagement bait |

- **Stage 4 (Angle & hook):** declare destination platform(s) and that
  platform's choice + satisfaction metrics before production. Packaging
  differs per platform: YouTube title/thumbnail or Shorts frame 0; TikTok
  frame 0 + spoken/on-screen/caption topic agreement; Facebook first line +
  conversation/share trigger with a named receiver.
- **Stage 7 (QC) additions:** originality check per platform (clearly your
  creation/transformation, no other-platform watermark, synthetic/AI and ad
  disclosure where required); no engagement-bait wording on any platform.
- **Stage 9 (Publish):** publish natively per platform with platform-native
  caption/keywords; log the pre-written kill/scale thresholds in that
  platform's metrics (choice × satisfaction vs format median), not views.
- **Stage 10 (Measure):** read in platform order — YouTube: CTR/chose-to-view
  → AVD/% viewed → shares/comments per 1k; TikTok: completion → rewatch →
  shares/saves per 1k; Facebook: comments+shares per 1k reach →
  non-follower reach share → negative feedback. Check eligibility flags
  (YouTube Studio / TikTok analytics / Meta Professional Dashboard) before
  theorising about suppression; low reach is usually audience response.
- **Stage 11 (Iterate):** scale a winner inside the same platform first
  (same format, new variable, within 48 h–7 days); port to another platform
  only after re-packaging to its objective and re-testing — a TikTok loop
  ending is not automatically a YouTube-satisfying ending.

## Champ Mack wiring (2026-12-14, full channel 39/40 transcripts)
- Stage 0: facts file + voice file + reverse-prompt interview (AI interviews owner on gaps after ingesting last 30 days) before any creative — kills invented claims.
- Stage 1: exact-words mining (pain/dream/objection quotes) + competitor offer census + unhappy-reviewer/engager sources (public only).
- Stage 2: steal-first ranked list as exit artifact.
- Stage 9/11: comment-gate lead magnet where allowed; monthly kill/double review of skills/channels; human keeps send/spend buttons at every stage.

## Hourly evolve wiring 2026-12-14 15:11 EET
- Stage 3: character = fluent device + sonic sting + lore engine
  (character-and-format-fingerprint, measured: Effie×System1, Ipsos,
  Aldi Kevin, Duolingo Duo); 3-year commitment, Fame×Uniqueness ≥50/50.
- Stage 6/7: upscale via TOOLS.md registry (Real-ESRGAN/Video2X/
  SeedVR2/ComfyUI, licenses noted); Gate 9 character+sonic+upscale QC.
- Measure: research/hourly-2026-12-14-1511-20-ads.md (Egypt Ramadan vs
  global Christmas; SHR 20/20, Egypt FPR 2/10 = owned-character gap).
- Next in rotation: tiktok-algorithm-viral (6/100, thinnest topic).

## Hourly evolve wiring 2026-12-14 17:11 EET (YouTube)
- Stage 4: packaging workflow (100→10→1 ideas, ≥10 titles, ≥3 thumbnails
  pre-shoot); unpackageable = scrap. Stage 7: Gate 11 YouTube ABCD +
  engaged-views metric plan. Stage 9: A/B test long-form (watch-time
  share), creator cut + Shopping pairing for commerce, sale variants
  launched 2–4 weeks pre-peak. Stage 10: retention key moments
  (intro-30s/spikes/dips) after 1–2 days vs typical retention.
- Measure: research/hourly-2026-12-14-1711-20-ads.md (FPR Egypt 1/5 vs
  Christmas 6/10; SAV = commerce lever on 2nd platform; seen ≠ loved).
- Next in rotation: facebook-algorithm-viral (7/100, tied thinnest).

## Hourly evolve wiring 2026-12-14 18:11 EET (Facebook)
- Stage 4: declare private-share receiver + single topic (Your
  Algorithm); standalone-for-strangers packaging. Stage 7: Gate 12
  Facebook native + Advantage+ audit. Stage 9: native cuts per
  placement or audited touch-ups; Groups as channel. Stage 10:
  comments+shares/1k, non-follower share, negative feedback;
  Widely Viewed mix as context (US), never Egypt truth.
- Measure: research/hourly-2026-12-14-1811-20-ads.md (SHR/COM 20/20,
  SAV 1/20 utility-only 3rd platform; B.Laban owned format > rented
  celebrity; backlash sentiment gate).
- Next in rotation: competitor-ad-analysis / visual-science-framing
  (11/100 each).

## Hourly evolve wiring 2026-12-14 19:11 EET (Competitor)
- Stage 1: census coverage truth (Meta API/TikTok library = no Egypt
  commercial data; web libraries + OOH log), variant clustering,
  demand-side pairing, ESOV estimate, asset-ledger audit.
- Stage 7: Gate 13 competitor census honesty. Stage 2 output: ranked
  steal-first + 6 gap angles + test plan, enemy-angle legal/sentiment.
- Measure: research/hourly-2026-12-14-1911-20-ads.md (competitor lens:
  Egypt rented-fame stack vs owned format; enemy play works global,
  backfires vs loved local incumbent).
- Next in rotation: visual-science-framing (11/100, thinnest).

## Hourly evolve wiring 2026-12-14 20:11 EET (Visual science)
- Stage 5/6: gaze-as-pointer (direct=hook only, then gaze at product),
  complexity budget (one idea/shot, richness across cuts), 2s brand
  asset rule, Meta 14/35/6 safe zone overriding caption zone
  (captions end y≤1248), saliency heatmap pretest.
- Stage 7: Gate 14 visual science. Measure:
  research/hourly-2026-12-14-2011-20-ads.md (visual lens; Egypt OOH
  Dec 2026 Gemini/Nescafe = simple scene + top branding; anthem films
  = feature complexity, brand late).
- Next in rotation: pdca-quality (15/100) / ad-prompting (15/100).

## Hourly evolve wiring 2026-12-14 22:11 EET (Ad prompting)
- Stage 6: prompt by input type (still=scene, i2v=motion only,
  reference=asset roles+timed beats); negatives only where architecture
  supports them; word order = priority; asset-lock + real product photo,
  AI surroundings only; Arabic type as separate designed layer.
- Stage 4/6 copy: few-shot exemplars + constraints at prompt top/bottom
  (primacy/recency); reasoning exemplars before copy.
- Stage 7: Gate 15 prompt eval (Promptfoo assertions: CTA, no cure
  claim, exact price/length) + label/letter frame audit + disclosure
  by design + human-proof/making-of pairing.
- Measure: research/hourly-2026-12-14-2211-20-ads.md (prompting lens:
  asset-lock wins, realistic AI faces backlash, Egypt Arabic type 8/10
  vs global 0/10, AI declared 6/20).
- Next in rotation: ai-video-directing (18/100) / tiktok-algorithm (18/100).

## Hourly evolve wiring 2026-12-14 23:11 EET (AI video directing)
- Stage 6: AI owns world/volume, humans own identity/voice; previs camera/
  timing/lensing before generation; continuity toolkit per model (Veo
  Ingredients/Scene Extension, Runway last-frame+timestamps, Luma
  frame0/frame1+Modify, Kling Motion/Static Brush); versioning matrix
  (lengths x ratios) planned pre-generation; dialect VO locked before
  picture, dubbing paired with lip-sync pass.
- Stage 7: Gate 16 directing QC — VBench dimensions scored per clip
  (subject/background consistency, flicker, motion smoothness, dynamic
  degree, prompt consistency) + disclosure position declared (open AI or
  no-GenAI craft, never vague) + Frame-0 poster test + credit/take budget
  per shot. Named AI Supervisor on hybrid jobs; automated drift review
  where possible (Ford pattern).
- Measure: research/hourly-2026-12-14-2311-20-ads.md (directing lens:
  Egypt avg 5.0/10 vs global 6.1/10; identity lock + one beat 17/20,
  camera/previs control + named QC only 4/20; Egypt song/anthem views
  huge but AI-directing evidence thin — BYD/inDrive are the pattern).
- Next in rotation: tiktok-algorithm (18/100) / character-persona (20/100).

## Hourly evolve wiring 2026-12-15 00:11 EET (TikTok algorithm)
- Stage 1/4: Egypt availability gate first — Shop/Rewards/Search Ads/
  Pulse/TikTok One unverified for Egypt in official sources; evidenced
  Egypt routes = creator/open-brief, Spark on proven organic, Smart+
  catalog/retargeting, brand deals. Brief one re-performable sound
  (CML rights-checked) + participation job + cultural grammar re-shoot.
- Stage 7: Gate 17 TikTok QC — paid-partnership + AI labels on
  (disclosure protects For You distribution), Spark creator 18+ with
  authorization, search phrase spoken+on-screen+caption, no watermark.
- Stage 9/10: Spark only organic winners; attribution first+last touch
  (pixel/GA4) not last-click alone; creative analytics tool only when
  spend justifies (Motion/Foreplay thresholds in TOOLS.md).
- Measure: research/hourly-2026-12-15-0011-20-ads.md (TikTok lens:
  Egypt avg 5.5/10 = global 5.5/10; face 19/20, participation 13/20,
  sound 11/20, search only 2/20, disclosure mentioned 5/20).
- Next in rotation: character-persona (20/100) / youtube-algorithm (20/100).

## Hourly evolve wiring 2026-12-15 01:11 EET (Character/persona)
- Stage 3: character bible must name role (partner vs servant),
  positioning fit (popular=warm mascot OK; premium=restrained product
  personification), self-congruence trait + flaw/routine, sonic sting.
- Stage 5/6: master asset first (SVG/3D/rig or LoRA on commercial
  base); Face-ID tools (PuLID/InstantID/FaceID) = prototype only,
  InsightFace weights research-only; voice/face written consent filed.
- Stage 7: Gate 18 character QC — owned not borrowed, silhouette+sonic
  0-3s, Fame x Uniqueness unprompted + recognition speed, IP layers
  (trademark/copyright/design) before scaling, no health claim on
  character, flagship never omits hero character (rival-recruit risk).
- Measure: research/hourly-2026-12-15-0111-20-ads.md (character lens:
  Egypt/Arab 4.6/10 vs global 7.5/10; owned 3/10 vs 9/10; credible
  metric 1/10 Egypt — views are not effectiveness).
- Next in rotation: youtube-algorithm (20/100) / facebook-algorithm (20/100).


## Hourly evolve wiring 2026-12-15 02:11 EET (YouTube algorithm)
- Stage 4: packaging contract — title searchable by brand+topic (not
  only singer name), <=3 hashtags, chapters as promises, thumbnail
  idea before polish; inventory plan (teaser + Shorts cuts + extended
  + playlist) approved before production, not after.
- Stage 7/9: Gate 19 YouTube QC — CTR read within traffic source,
  end-screen space + next-video path, paid cut clears engaged-view
  threshold (5s Shorts / 10s in-stream), co-release so brand channel
  captures search (Khatfoony 80.7M artist vs 6.76M brand lesson).
- Stage 10: judge engaged views/completion/shares vs own median;
  counters labelled paid+organic; Brand Lift only at qualifying
  budget, Reach Planner as range.
- Measure: research/hourly-2026-12-15-0211-20-ads.md (YouTube lens:
  Egypt/Arab 5.2/10 vs global 7.2/10; credible metric 1/10 vs 4/10;
  commerce path 0/10 Egypt).
- Next in rotation: facebook-algorithm (20/100) / engagement-share-comment (23/100).


## Hourly evolve wiring 2026-12-15 03:11 EET (Facebook algorithm)
- Stage 4/6: distinct-concept count declared (GEM/Andromeda: creative
  is targeting); caption relevant <=5 hashtags no bait; save-version +
  Group/community path planned with hero asset, not after.
- Stage 7/9: Gate 20 Facebook QC — exit-prevention first 2s, named
  private-share receiver, brand early in joke/product/price, CAPI
  dedupe (event_name+event_id) checked, ads created PAUSED + placement
  preview QA, propose/apply for any agent write (official Ads MCP first).
- Stage 10: judge shares+comments+saves/1k reach + completion vs own
  median; publish Facebook split, not cross-platform counter; learning
  discipline ~50 events/week or consolidate, batch edits only.
- Measure: research/hourly-2026-12-15-0311-20-ads.md (Facebook lens:
  Egypt/Arab 4.8/10 vs global 7.7/10; save 0/10, group 0/10 Egypt).
- Next in rotation: engagement-share-comment (23/100) / competitor-analysis (23/100).

## Hourly evolve wiring 2026-12-15 04:11 EET (Engagement/share/comment)
- Stage 4: two-relevance brief (identity broadcast + named DM receiver),
  self-disclosure comment prompt, reply-engine plan (pin/reply/video-
  reply/duet) declared before production.
- Stage 7: Gate 21 engagement QC — no bait caption/comment/audio,
  brand load-bearing (remove brand -> collapse?), save utility or
  ritual reuse named, UGC rights/disclosure, reply rota first 2h.
- Stage 10: sends/reach + shares/comments/saves per 1k + comment
  stance mix vs own median; impressions banned as headline; no split
  = label "reach only". Broadcast seed x share-rate forecast (Goel).
- Measure: research/hourly-2026-12-15-0411-20-ads.md (engagement lens:
  Egypt/Arab 5.6/10 vs global 8.8/10; reply engine Egypt 1/10).
- Next in rotation: competitor-analysis (23/100) / visual-science (23/100).

## Hourly evolve 2026-12-15 05:11 EET — competitor wiring
Stage 1 census adds: share-of-search (same-window Trends set) +
CEP linkage audit (you vs rivals) + asset fame/uniqueness vs
benchmarks (26%/54% avg). Comparative/enemy creative must pass
Gate 22: proof asset + legal check + separate defensibility score +
commerce step. Library blanks outside EU never read as rival absence.

Gate 23: Shorts stuck diagnosis — any Short stalling ~1K runs `skills/shorts-stuck-diagnosis` (shown-in-feed/VVSA/engaged/APV/curve) before rework or re-upload; one variable fixed per next upload.

## Gate 24: Viral probability + persona (2026-12-15, user order)
Before ANY upload or ad spend: (1) persona sheet per video
(`skills/audience-persona-per-video`) written before the script — who,
generation, dialect/words that work and to avoid, pain/desire/objections,
named share recipient; (2) `skills/viral-probability-gate` rubric scored
with evidence lines + `measure_video.py` on the rendered file (cuts, shot
median/P90/CV, visual-change interval, longest static stretch, loudness,
plan-vs-actual ±0.25s); (3) honest probability RANGE calibrated to the
channel base rate (bounded multiplier, 35% pre-publish cap, never fake
certainty); verdict ≥75 publish, 60–74 fix one variable, <60 or any
evidence-(a) failure reject. No paid spend below 75. Prediction logged
every upload; Brier-calibrated after 30–50; post-publish diagnosis via
Gate 23 shorts-stuck-diagnosis. Precise timing spec: proposition ≤3s,
first state change ≤1.0s story/≤0.8s ad, pattern interrupt every 2–4s,
static stretch ≤3s, caption ≤17 CPS — state/meaning change beats cutting;
"cut every 1.4s" is folklore, rejected. v2 (2026-12-15): word power
scored explicitly (hook sentence/specificity/emotion/right-size
curiosity/identity/clarity/rhythm, 15pts) + complete variable map audit
(words, story, persona, packaging, production, predicted platform
signals, engagement quality, distribution/context, luck residual) before
scoring; revised weights in skill §6; probability always a calibrated
range, never 100%, Brier-validated against real outcomes.

## Hourly evolve wiring 2026-12-15 06:11 EET (Visual science)
- Stage 5: frame-0 still + one motion onset on hero; saturation matched
  to promise; brand colour always paired with shape/silhouette.
- Stage 7: Gate 25 visual hero asset (silent unbranded 4/5 test,
  per-shot 1 focal/1 motion/<=3 words, visual score >=8.0, APCA floors).
- Measure: research/hourly-2026-12-15-0611-20-ads.md (visual lens;
  Egypt/Arab 7.30 vs global 8.78, analyst-coded).
- Next in rotation: pdca-quality (29/100, thinnest). Gate 26 offer honesty wired 2026-12-15 07:11.

## Hourly evolve wiring 2026-12-15 11:11 EET (Customer psychology 37->61)
- Stage 2/4: COM-B/Fogg bottleneck diagnosis before creative; provincial
  norms + identity congruence; if-then close + present-bias reward.
- Stage 7: Gate 30 psychology QC — defaults/sludge/dark-pattern audit,
  action-is-the-product, vampire test, verifiable social proof.
- Measure: research/hourly-2026-12-15-1111-20-ads.md (psychology lens:
  Egypt identity/fluency strong, purchase bridge missing; global winners
  make customer do the product inside the ad).
- Next in rotation: ai-video-directing (37/100, thinnest).

## Hourly evolve wiring 2026-12-15 12:11 EET (AI video directing 37->61)
- Stage 3/5: AI seat declared in brief (previs-only / volume / world /
  chaos / refusal); performance captured (Act-Two) or real footage
  fix-passed (Aleph) before any generated face; multi-shot native
  (Kling Elements, Seedance cut list, Pikaframes) with drift test.
- Stage 7: Gate 31 AI-directing QC — beloved-icon remake banned by
  default (continuity audit + sentiment pre-test to override); identity
  governance filed (consent/ownership/pay/withdrawal/label; deceased-
  icon heir rights for Egypt); 3s brand-lock test separate from
  character-lock; price-of-product rule (>$100 real human front);
  output metrics only (continuity/brand match/sentiment), cost claims
  name exclusions; C2PA credentials + product-truth (size/color/features
  unaltered) on export.
- Measure: research/hourly-2026-12-15-1211-20-ads.md (directing lens:
  Egypt/Arab avg 6.7/10 vs global 5.8/10 analyst-coded; winners put AI
  in exactly one seat; Egypt gap = no published performance metrics,
  icon-resurrection rights undocumented).
- Next in rotation: marketing-plan-strategy (39/100, thinnest).

## Hourly evolve wiring 2026-12-15 14:11 EET (Visual science 40->67)
- Stage 5: area budget (brand+words, not bigger hero image); original
  gag + familiar asset; one-feature pop-out on homogeneous ground;
  onset on hero away from copy; saturation/red matched to mechanism.
- Stage 7: Gate 25 extended — de-branded still 1s >=~40% recognition,
  asset frame 0, <=3 elements, owned colour largest mass, gaze vector,
  onset <0.4s or deliberate stillness, hero-vs-sponsor test, Arabic
  caption size/accuracy + TikTok RTL safe box.
- Measure: research/hourly-2026-12-15-1411-20-ads.md (visual lens;
  Egypt/Arab ~6.7 vs global ~8.6 analyst-coded; Egypt rents celebrity
  attention, global owns asset).
- Next in rotation: character-persona / youtube-algorithm /
  facebook-algorithm (40/100 each).

## Hourly evolve wiring 2026-12-15 15:11 EET (Character/persona 40->70)
- Stage 3: character bible adds ownership-after-contract, deletion
  test, supporter-vs-controller role, persona evidence level
  (proto/qualitative/statistical), buyer-vs-user casting.
- Stage 5/6: character lock stack licence-checked (IP-Adapter
  Plus-Face/Apache LoRA/paid Flow-Kling; InsightFace + FLUX dev banned
  for paid ads without licence); voice ID locked in character sheet.
- Stage 7: Gate 31 character ownership + attribution leak + number
  audit (source/platform/date/type; never sum platforms).
- Measure: research/hourly-2026-12-15-1511-20-ads.md (character lens;
  Egypt/Arab 6.34 vs global 8.13 analyst-coded; Egypt wins views,
  global owns character).
- Next in rotation: youtube-algorithm / facebook-algorithm (40/100).


## Hourly evolve wiring 2026-12-15 16:11 EET (YouTube algorithm 40->64)
- Stage 4/9: title carries brand+topic for Search ranker (relevance +
  query watch time + channel quality); Shorts exits via related video
  + profile links only (description/comment URLs non-clickable).
- Stage 7: Gate 32 YouTube system QC — counter tagging/no merging,
  inventory (Shorts cuts/series/playlist/end screen) at brief,
  advanced-features eligibility, edited captions + reviewed auto-dub,
  AI disclosure + likeness consent.
- Measure: research/hourly-2026-12-15-1611-20-ads.md (YouTube lens:
  Egypt/Arab 6.43 vs global 7.86 analyst-coded; Egypt wins counters,
  global wins series/search/commerce system design).
- Next in rotation: facebook-algorithm (40/100, thinnest).

## Hourly evolve wiring 2026-12-15 17:11 EET (Facebook algorithm 40->68)
- Stage 5/6: FB hero cut 120-180s native (engagement peak reported),
  cutdowns for TikTok/Shorts; caption relevant, <=5 hashtags, no bait;
  originality standing (Support home) checked pre-season.
- Stage 7: Gate 33 Facebook system QC — FB-only split + shares/
  comments/saves per 1k views, paid labelled; save reason + Group
  path + named private-share receiver; CTWA reply SLA <=24h (free
  7d window reported); sentiment gate on conversation scaling.
- Measure: research/hourly-2026-12-15-1711-20-ads.md (FB lens:
  Egypt/Arab 5.6 vs global 7.4 analyst-coded; Egypt wins counters
  NBE 710M+ FB reported, loses split/save/group/CTWA design).
- Next in rotation: competitor-analysis / engagement-share-comment
  (43/100 each, thinnest).

## Hourly evolve wiring 2026-12-15 18:11 EET (Competitor 43->69)
- Stage 2/3: teardown adds logo-swap test (one unswappable asset/
  policy/CEP), vendor-mortality export (MagicBrief closed reported),
  plan-gating/Egypt-coverage check before buying spy tools.
- Stage 7: Gate 34 competitor QC — proof file (like-for-like basis,
  terms, consent/opt-out, dramatisation label) before any named-
  rival/comparative claim; commerce step enemy->action->data with
  redemption metric; spend/traffic estimates labelled modelled.
- Measure: research/hourly-2026-12-15-1811-20-ads.md (competitor
  lens: Egypt/Arab 6.2 vs global 7.1 analyst-coded; Egypt wins SOV
  250-334M views, loses contrast/commerce).
- Next in rotation: engagement-share-comment (43/100, thinnest).

## Hourly evolve wiring 2026-12-15 19:11 EET (Engagement 43->69)
- Stage 4: brief names share object (sound/template/phrase/game) +
  audience's move; send-to-named-person line; format by signal
  (reel=comment/send, carousel=save).
- Stage 7/10: Gate 35 engagement QC — per-1k-reach split, unique-
  reply rota, controversy playbook, UGC consent, counter labels,
  no share-weight folklore.
- Measure: research/hourly-2026-12-15-1911-20-ads.md (engagement
  lens: Egypt/Arab 5.4 vs global 7.6 analyst-coded; Egypt buys views,
  global designs participation; song/UGC beats film).
- Next in rotation: offers-sales-closing (48/100, thinnest).

## Hourly evolve wiring 2026-12-15 20:11 EET (Offers 48->77)
- Stage 3/4: fixed number before %, stack layers each numbered,
  final price readable 1s; pricing (tiers/value metric) split from
  offers (stack/guarantee/payment plan); trial length tested,
  post-trial price same screen.
- Stage 7/9: Gate 36 offer QC — no up-to-% alone, prior-price
  >=30d basis, all-in total, Triple-Zero terms beside number,
  gamification conditions pre-play, guarantee dimension + Egypt
  14d law, COD WhatsApp confirmation + RTO margin, BNPL total.
- Stage 9 closing: <=5min first reply, same-day recap/next step,
  group content for buying group, LAER + pilot close.
- Measure: research/hourly-2026-12-15-2011-20-ads.md (offer lens:
  Egypt/Arab 7.8 vs global 8.2 excl Temu 2/10; fixed number and
  risk reversal win, up-to-90% loses).
- Next in rotation: pdca-quality (51/100, thinnest).

## Hourly evolve wiring 2026-12-15 21:11 EET (PDCA/quality 51->79)
- Stage 7/10: Gate 37 PDCA/quality QC — OEC + ≥3 guardrails pre-
  registered (trust/complaints, legal claims, safety/privacy);
  paid/organic/dedup ledger (never sum platforms); claim+provenance
  ledger (superlative/craft/AI/health/finance, evidence+approver+
  expiry); adversarial worst-interpretation pretest; automated-
  variant human gate + version log + kill-switch; correction SLA +
  refund remedy; readout vs prediction, control limits not targets,
  one Act decision, blameless postmortem on escapes.
- Measure: research/hourly-2026-12-15-2111-20-ads.md (quality-system
  lens: Egypt/Arab 4.1 vs global 4.4 analyst-coded; Egypt buys views,
  neither side publishes incrementality; guardrail beats liking).
- Next in rotation: ad-prompting (54/100, thinnest).

## Hourly evolve wiring 2026-12-15 23:11 EET (TikTok 57->78)
- Stage 1/4: listening log before brief — officialise existing
  behaviour/hack/phrase (KFC Om Bdr); search intent phrase + search
  rank as KPI (Chipsy/Gap), not feed views only.
- Stage 6/9: creator waves first, Spark/Smart+ budget follows
  organic winners; Messaging Ads/DM/WhatsApp conversion with <3 min
  reply rota in staffed hours; LIVE-as-proof where claim allows.
- Stage 7/10: Gate 39 TikTok QC — Egypt availability verified
  (Shop/GMV Max/Creative Challenge/Search Ads/Rewards) or evidenced
  routes only; disclosure/AI labels; figure-grade labels, scale on
  decision-grade metrics only.
- Measure: research/hourly-2026-12-15-2311-20-ads.md (TikTok lens:
  Egypt/Arab 7.3 vs global 8.4; behaviour-first vs system-first,
  measurement gap is the real gap).
- Next in rotation: customer-psychology / ai-video-directing (61/100).

## Hourly evolve wiring 2026-12-16 00:11 EET (marketing-plan 63->83)
- Stage 0/1: diagnosis->STP->tactics order; two-speed targeting (broad
  brand, segmented activation); where-to-play exclusions written.
- Stage 2/10: future-buyer (95-5) budget line + Demand vs Pricing Power
  declared; creative-quality (emotion+early branding) pre-check before
  media scale; attention-priced placements validated by lift.
- Stage 7: Gate 40 strategy QC — no tactics-first, no performance-only
  plan, no engagement-as-brand-KPI.
- Measure: research/hourly-2026-12-16-0011-20-ads.md (strategy lens:
  Egypt/Arab 7.0 vs global 8.6 analyst-coded; Egypt wins memory/culture,
  global wins funnel-closure + sales proof).
- Next in rotation: ai-video-directing / customer-psychology (61/100).

## Creator teardown wiring 2026-12-16 (Loa Vert @artgrowthclub, 49 videos inspected + 155-reel audit)
- Stage 1: search-question mining (10-15 niche keywords -> viewer questions) + platform-change log verified official/date.
- Stage 4: retention-by-action brief field (unresolved task + resolution beat) beside hook; contrast-proof Frame 0.
- Stage 7: Gate 41 retention-by-action + contrast-proof QC (see ad-qc-gates). One keyword/choice only.
- Stage 10: median/hit-rate portfolio review; sequel winners one-variable, reuse winning format not caption.
- Research: research/artgrowthclub-loa-vert-teardown.md (honest coverage: 49 inspected of 1,170 total).

## Retention-by-Action wiring (Loa Vert @artgrowthclub, 2026-12-16)
Mandatory skill: `skills/retention-by-action/SKILL.md`. Stage 2 exit: side-by-side identical-hook proof artifact when replicating a proven hook. Stage 4/plan: declare action loop (start<=1s, unresolved past midpoint, resolves at payoff), idea loop, one keyword CTA, faceless fingerprint, niche promise per video. Stage 1: platform-change urgency check with official source + expiry. Stage 9/11: cadence floor 6/week class, bank/batch, missed-day rule. Gate 24 scores unresolved-task, keyword CTA, faceless fingerprint, niche match. Keyword-for-asset allowed; empty YES bait banned.

## Hourly evolve wiring 2026-12-16 01:11 EET (AI video directing 61->81)
- Stage 4/6: seamless-or-declared directing; brand inside emotional
  peak beat; mascot reference-sheet + anatomy check per take; Egypt
  cultural-mediator sign-off before generation.
- Stage 7: Gate 42 AI-directing QC — unprompted tell test, vendor-exit
  archive (Sora shutdown rule), consent file, licence chain
  (code/weights/detector/indemnity), camera-control test (WorldScore).
- Tools: FramePack endpoint-first, VACE composed edit, LivePortrait
  (detector licence trap), EchoMimicV2, SkyReels-V2, Gemini Omni Flash.
- Measure: research/hourly-2026-12-16-0111-20-ads.md (AI-directing
  lens: Egypt/Arab 7.1 vs global 6.9 analyst-coded; Egypt heritage/
  mascot seat works, global AI-as-headline fails; consent+sales proof
  unpublished both sides).
- Next in rotation: customer-psychology (61/100, thinnest).

## Hourly evolve wiring 2026-12-16 02:11 EET (customer-psychology 61->81)
- Stage 1/2: declare ELM route (central proof vs peripheral cues),
  category entry point (Sharp), sharer benefit + frequent trigger
  (Berger STEPPS) before creative.
- Stage 7: Gate 43 customer-psychology QC — proof-size honesty
  (social proof d~0.14, e-com +2.3% RPV), blended narrative->analytical
  order, purchase bridge present or awareness labelled.
- Tools: System1 Test Your Ad, Kantar LINK, commons-os pattern
  (CC-BY-SA), Skillopedia evidence table.
- Measure: research/hourly-2026-12-16-0211-20-ads.md (psych lens:
  Egypt 7.3 vs global 7.8 analyst-coded; Egypt song/identity wins
  views, global participation/fluency wins action; bridge unpublished).
- Next in rotation: youtube-algorithm (64/100, thinnest).

## Hourly evolve wiring 2026-12-16 03:11 EET (youtube-algorithm 64->84)
- Stage 4/7: originality delta declared vs source (2026-10-01 demotion);
  host-channel decision (brand/artist/creator) in brief.
- Stage 7: Gate 44 YouTube originality/launch QC — first-frame counter
  honesty, Hype/Shopping eligibility verified in Studio, A/B metric declared.
- Tools: vidIQ research vs TubeBuddy library/CTR A/B vs Studio free
  watch-time test; faborsky CLI + local analytics snapshots (licence check).
- Measure: research/hourly-2026-12-16-0311-20-ads.md (YouTube-system
  lens: Egypt 6.4 vs global 7.6 analyst-coded; Egypt counters
  rented, global sequel/craft system wins; engaged disclosure missing).
- Next in rotation: visual-science-framing (67/100, thinnest).

## Hourly evolve wiring 2026-12-16 04:11 EET (visual-science 67->87)
- Stage 4: upfront gist declared for glance placements; feature vs
  design complexity budget; gaze/motion vector to product.
- Stage 7: Gate 45 visual glance/fluency QC — contrast floors,
  de-branded recognition + message playback, heatmap as flag only.
- Tools: MediaAttention/UNISAL (Apache-2.0) pretest, LiteRT on-device
  saliency; DeepGaze accurate but no licence — do not redistribute.
- Measure: research/hourly-2026-12-16-0411-20-ads.md (visual lens:
  Egypt 6.3 vs global 7.5; Egypt OOH cleaner than films,
  global owned shape/negative space wins; technique != effectiveness).
- Next in rotation: facebook-algorithm (68/100, thinnest).

## Hourly evolve wiring 2026-12-16 05:11 EET (facebook-algorithm 68->88)
- Stage 5: public searchable Q&A version planned (Groups Search/AI
  Mode corpus); comment-quality seed + reply staffing roster.
- Stage 7: Gate 46 Facebook system QC v2 — FB split, negative-
  feedback match, distribution-state diagnosis, AI-label check.
- Stage 9/10: distinct-concept count + Creative diversity + fatigue
  status (limited/fatigue) before scale; refresh by new concept.
- Tools: Ad Library MCP (MIT, public scrape, ToS caution) / Apify
  actor skill (MIT, paid/result); official ads_archive = political/
  EU-UK only, Egypt commercial via public UI.
- Measure: research/hourly-2026-12-16-0511-20-ads.md (FB lens:
  Egypt 6.2 vs global 6.6; B.Laban owned format Egypt proof).
- Next in rotation: engagement-share-comment (69/100).

- Stage 7: Gate 48 engagement artefact/stance QC (2026-12-16 07:11) —
  artefact + receiver named, sends/reach KPI split, comment-stance
  sample, hypocrisy/process check, UGC rights + commerce placement.


## Presentation Opening Gate (owner 2026-12-18)
Mandatory `presentation-opening-video` skill before script/render: first 2 seconds, muted, stranger knows topic + stakes + open question (دخلة جامدة from legendary-presentations). No title/logo/agenda/definition first. Declaration + Gates G-OPEN-1..6; fail = rework opening.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** ads
- **Stage map:** audience/pain → angle → offer → hook → script → visual/product truth → voice → landing/CTA → final whole → bounded spend/lead test
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

**Stage 0 Viral Front Gate is mandatory before script/render:** seed viewer/persona,
demand evidence, one promise, packaging candidates, presentation/process opening,
hook, retention architecture, share/save/comment triggers, emotion arc, and
calibrated score/gate. No production before pass or logged owner override.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.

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

## Motion-Graphics Style Clone (owner order 2026-12-19)

Reference-video style extraction lives at `skills/motion-graphics-style-clone/SKILL.md` (forensic Phase 1 -> reusable style package Phase 2 -> validation Phase 3). Pipeline rule: when the owner sends a reference video and asks for its style (انسخ الستايل / اعمل زي الفيديو ده), run this skill first — measure HEX palette, type %H, motion ms+easing/stagger/overshoot, scene table, parameterized templates — then produce inside this repo's pipeline. Viral Stage 0, bounded hill-climbing tournaments, proof frame, captions-artistry, Arabic RTL words-only, SFX per transition. Style only; never copyrighted characters/logos/music.

## Abdo Builds Things skills in this pipeline (owner order 2026-12-19)

Extracted by studying the Abdo Builds Things channel; canonical source: https://github.com/moaazroushdy/abdo-builds-things-skills (money figures there are the creator's claims pre-expenses, never profit promises). Invoke each skill at its pipeline stage, not as parked files:

- `skills/abdo-builds-things/ai-ad-sample-outreach/SKILL.md` — offer/outreach stage: 10s sample for a chosen brand before pitching a full paid ad.
- `skills/abdo-builds-things/revision-pricing-credits/SKILL.md` — quote stage before production, and at every client change request (price what a revision regenerates).
- `skills/abdo-builds-things/guides-lead-magnet/SKILL.md` — publish/distribution stage: every video/experiment becomes a tools page + calculator that captures leads.
- `skills/abdo-builds-things/content-money-math/SKILL.md` — Stage 0 greenlight: RPM/break-even after subscription+time before producing content.
- `skills/abdo-builds-things/agent-qc-before-delivery/SKILL.md` — pre-delivery gate: contact sheet, reference comparison, invented-items file before owner sees output.
- `skills/abdo-builds-things/model-benchmark-known-answer/SKILL.md` — model/tool selection before generation spend: known-answer tests + credit measurement.
- `skills/abdo-builds-things/design-system-from-reference/SKILL.md` — style-lock/proof-frame stage: one reference image -> measured design system for every screen/scene.

Hard gates stay: approved start/proof frame before render, agent QC before delivery, break-even math before production spend, no invented numbers.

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

<!-- text-placement-reel-2026-12-21 -->
## Text Placement — أماكن الكتابة (owner order 2026-12-21, reel عبدالرحمن خالد)
Mandatory at plan + QC via `skills/platform-text-safe-zones/SKILL.md` (all video repos EXCEPT explainer;
reel gave positions qualitatively, pixels = measured MASTER 1080x1920):
- TEXT HOOK at TOP: pill/banner x140-760, y300-420; 2-line hook may extend
  to y560 only if pill zone insufficient — declare which; never below eye line.
- EYE-LINE LOCK: eyes y≈640 (band y600-700, face y560-900), eye y within
  ±20px across cuts AND zoom/punch-in; zoom scales around the eye line.
- CAPTIONS lower-middle: x140-760, y990-1240, word-by-word synced.
- GREEN SAFE ZONE: MASTER x120-888, y288-1248 (below y840 x120-780).
- RED ERROR ZONE = HARD VETO / QC hard fail: top y<288, bottom y1248-1920,
  right rail x780-1080 below y840 — no text, no eyes/face-critical, no
  product-critical content there under any circumstances.
Source: https://www.facebook.com/reel/1546305397326050/ (2026-12-14 as shown).
