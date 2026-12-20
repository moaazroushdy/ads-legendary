# Ad QC Gates — 8/8 before spend
Fail any gate → fix that gate only, re-check. Never launch on beauty alone.
How to run: one reviewer who didn't make the ad, phone in hand, muted first. Mark each gate PASS/FAIL with the evidence line; 8/8 PASS is the only launch state.

## Gate 1 — Scroll-stop
- [ ] Frame 0 / line 1 readable in <1s at 168px thumbnail size
- [ ] Hook text ≤7 words, high contrast, no critical content in bottom-third/right-rail UI zones
- [ ] Face/tension/contrast present — a stranger knows who it's for instantly
- PASS: readable + intriguing at 168px muted. FAIL: needs zoom, sound, or context to understand.

## Gate 2 — One idea
- [ ] A stranger can repeat the promise in 5 words after one viewing
- [ ] One audience, one problem, one mechanism — no second idea competing
- [ ] Headline, visual, and CTA all point at the same idea
- PASS: 5-word repeat matches intent. FAIL: "it's about several things" or repeat ≠ promise.

## Gate 3 — Proof honesty
- [ ] Every claim sourced, flagged as assumption, or removed — no exceptions
- [ ] No fake testimonials, invented numbers, borrowed results, or AI people posing as customers
- [ ] Before/after, stats, and credentials are real, current, and attributable
- [ ] Health/finance claims carry required disclaimers and stay inside platform policy
- PASS: claim-by-claim source list exists. FAIL: any claim nobody can document.

## Gate 4 — Offer clarity
- [ ] Price or entry step visible, or honestly one click away — no bait pricing
- [ ] Guarantee/terms stated plainly where claimed; scarcity only if real
- [ ] Buyer knows exactly what happens after the click (call, checkout, WhatsApp, form)
- PASS: stranger can state cost + next step. FAIL: "DM for price" hiding a known price, vague offer.

## Gate 5 — Visual integrity
- [ ] Safe zones respected on 9:16 / 4:5 / 1:1 crops; captions burned and accurate
- [ ] No AI tells: warped hands/text, uncanny faces, gibberish labels; AI media labelled where required
- [ ] Brand recognisable without the logo (colour, type, character, layout)
- [ ] Grayscale pass: hierarchy and hook survive with colour removed
- [ ] Arabic/RTL checked: ligatures intact, word order correct, dialect intentional
- PASS: clean at phone size, muted, grayscale. FAIL: any artifact a viewer would screenshot to mock.

## Gate 6 — Message match
- [ ] Ad headline = landing headline (same promise, near-same words)
- [ ] Single CTA, one verb + one destination, identical in ad and page
- [ ] Landing proof answers the exact claim the ad made (cro-ab-testing)
- PASS: click feels like turning a page. FAIL: new headline, new offer, or CTA maze after click.

## Gate 7 — Test readiness
- [ ] Angle named, single variable isolated, hypothesis written (cro-ab-testing format)
- [ ] Kill/scale thresholds written BEFORE spend (paid-media-ops budget rules)
- [ ] Tracking verified end-to-end (pixel/CAPI/UTM test event received)
- [ ] Prompt + asset + settings logged so the winner is reproducible
- PASS: test can produce a decision. FAIL: launching to "see what happens" with no thresholds.

## Verdict template
`Ad: [name/angle] | G1 ☐ G2 ☐ G3 ☐ G4 ☐ G5 ☐ G6 ☐ G7 ☐ G8 ☐ | Verdict: LAUNCH (8/8) / FIX gate [n]: [specific fix] | Reviewer: [ ] Date: [ ]`
Re-check only the failed gate after fixing — but if the fix touches hook/offer, re-run gates 1, 2, 4, 6.

## Gate 8 — Engagement + Visual (2026-12-14)
- [ ] Share triggers ≥2 (STEPPS) + named receiver; comment trigger ~50/50, ≤5-word answer
- [ ] Frame 0 muted 168px 1s test; centring ±30px of declared grid point (1080×1920)
- [ ] Safe zones clear; hook contrast ≥7:1 target / ≥4.5:1 floor; grayscale pass
- [ ] Pacing log: state change every 2–5s; angle log respects 30°/180° rules
Launch state is 8/8 (Gate 8 added 2026-12-14; all docs aligned in audit pass).


## Validation note (2026-12-14, research/validation-20-viral-videos.md)
20 winners >1M views split the rubric into hard gates vs declared
levers. Hard gates (fail = fix before launch): frame-0 hook
(short-form), share trigger + named receiver, ownable fingerprint,
one focal point. Declared levers (choose per niche at brief stage,
absence is not a QC failure): curiosity gap ~50% (12/20), comment
trigger (15/20), save trigger (7/20, utility niches only), loop
ending (short-form only; ads may end on CTA/tagline), But/Therefore
(13/20; escalation chain substitutes in procedural/gag formats).
Tag paid/promoted distribution separately — paid views never
validate organic rules.

## Gate 9 — Character + sonic + upscale integrity (2026-12-14 hourly)
- [ ] Ownable character/format present frame 0–3s; borrowed celebrity ≠ pass
- [ ] Sonic sting/catchphrase present and logged as an asset file
- [ ] Fame × Uniqueness pre-test ≥50/50 before scaling spend (Romaniuk)
- [ ] Upscale tool/model/settings logged (TOOLS.md); before/after 100%
      compare: no invented text/face/label detail; Arabic ligatures intact
- [ ] No diffusion upscale on proof/claim/product-label frames

## Gate 10 — TikTok native + eligibility (2026-12-14 16:11 hourly)
- [ ] Proposition ≤3s, hook ≤6s, captions 5–10 words/sec, safe zones (a)
- [ ] Creator-volume variants planned; Spark only on organic-proven posts
- [ ] Search phrase said + shown + written; 2–3 hashtags, no stuffing
- [ ] Originality: no foreign watermark, creative edits on any reuse (FYF)
- [ ] AI/AIGC label or clear disclaimer; participation job declared/absent

## Gate 11 — YouTube native + packaging (2026-12-14 17:11 hourly)
- [ ] ABCD: face + brand shown/spoken ≤5s, tight framing, single CTA (a)
- [ ] Packaging before production: ≥10 titles, ≥3 distinct thumbnails;
      A/B test (watch-time share winner) for long-form, frame-0 test Shorts
- [ ] Metrics plan uses engaged views/chose-to-view/AVD vs own median —
      raw public views (start-counted, paid-inclusive) never the verdict
- [ ] Creator cut paired beside brand ad + Shopping/product-tag path when
      commerce is the goal; save trigger declared only with utility
- [ ] Not interchangeable/mass-produced vs last 10; synthetic disclosed;
      credibility check: emotion amplifies prior brand belief (Walmart)

## Gate 12 — Facebook native + Advantage+ audit (2026-12-14 18:11 hourly)
- [ ] Privately sendable: named receiver + WhatsApp/Messenger reason;
      legible muted in a chat (captions burned/checked)
- [ ] Standalone for strangers (36.6% recommended slot) + one clear
      topic (Your Algorithm classification); no link-first post
- [ ] Original per Mar 2026 definition: no watch-along/stitch/border/
      caption-only reuse; sentiment check — conversation you'd defend
- [ ] Paid: Advantage+ enhancements audited in Enhancements +
      Advanced preview + account test-features; AI text/image/voice
      changes preview-approved, health claims re-verified after AI edit
- [ ] Metrics: comments+shares/1k, non-follower share, hides/reports —
      cross-platform brand-reported views never the verdict

## Gate 13 — Competitor census honesty (2026-12-14 19:11 hourly)
- [ ] Census source coverage stated (Meta web=active-only Egypt, API=
      political/EU only, TikTok library=EU only); no "API data" claim
      for Egypt commercial ads; scraper use ToS/pricing labelled
- [ ] Variants clustered by hook×offer×format; longevity = inference
      labelled, never profit/spend proof; first-seen dates recorded
- [ ] Demand side paired: gap angle quoted in customer language
      (comment/search/review), not invented from rival creative alone
- [ ] ESOV/SOV figures labelled estimates with method; asset ledger
      fame×uniqueness checked before calling anything "owned"
- [ ] Enemy/comparative angle legal + sentiment checked (loved-incumbent
      mockery = fail); no copied creative/assets/trademarks

## Gate 14 — Visual science: gaze, complexity, safe zone (2026-12-14 20:11)
- [ ] Gaze target declared: direct gaze only as hook beat; selling
      frames gaze/point at product, counter or CTA (eye-tracking a)
- [ ] Complexity budget: one idea/shot, ≤3 competing elements, short
      simple scenes; richness across cuts not inside frame (a)
- [ ] Brand asset readable ≤2s, upper-half preferred; asset speed +
      misattribution spot-tested, not opinion (System1 a/c transfer)
- [ ] Meta placements: nothing critical in top 14% / bottom 35%
      (40% disclaimer) / sides 6%; captions end y≤1248 on 1080×1920;
      Safe Zone guardrail overlay checked in Ads Manager
- [ ] Saliency heatmap (or squint/168px proxy) hotspot = message;
      CTA/product not in predicted fog

## Gate 22 — Platform text safe zones (2026-12-15, Moaaz order)
- [ ] Any burned text: layout locked to platform-text-safe-zones MASTER box
      (x120-888, y288-1248; below y840 x<=780) or platform-specific box
- [ ] Captions x140-760 y990-1240 end <=y1240; disclaimer pill y880-970
      36-44px; hook y300-560; nothing in right rail/bottom UI
- [ ] Overlay template checked on frame 0 + caption changes; qc_safe_zones.py pass

## Gate 25 — Visual hero asset + motion onset (2026-12-15 06:11)
- [ ] Silent unbranded test: first 2s muted, logo removed — 4/5 viewers
      name brand/category from moving asset (shape/colour/character)
- [ ] Frame 0 held still; ONE motion onset on existing hero element;
      no everything-animates opening (Smith & Abrams; Lee & Ahn)
- [ ] Per-shot budget: 1 focal + 1 motion + text <=3 words/frame;
      10-criteria visual score >=8.0 before publish/spend
- [ ] Saturation matches promise (gentle/safety = moderate, not max);
      brand colour paired with shape/silhouette, never colour alone
- [ ] Caption system: colour/size follow performance, safe-zone placed,
      APCA Lc>=75 hook / >=60 body, readable at 120px thumbnail

## Gate 26 — Offer honesty + mechanics (2026-12-15 07:11)
- [ ] Price visible in ad/landing (no 'price in DM'); compare-at/former
      price genuine and provable (FTC a; Egypt CPA reported)
- [ ] Anchor absolute (EGP before/after or threshold) preferred over
      'up to X%'; if %, share of range at that discount stated
- [ ] Promo budgeted as trial/retention with margin math — never
      claimed as acquisition engine (Ehrenberg-Bass a)
- [ ] Risk reversal explicit (guarantee/return/trial/trade-in) with
      one-sentence terms and costed return rate; simple > double MBG
- [ ] Scarcity type matches product (demand/supply/time), one type,
      verifiable quantity/date; fake countdown = fail (meta-analysis a)
- [ ] Installment/BNPL shows total cost (interest/fees), not only
      '0 down / X per month'; default tier pre-selected with easy opt-out
- [ ] Offer score >=7/10 (10-criteria rubric in hourly research) or
      reach film labelled brand-only, not a selling ad

## Gate 27 — Metric integrity + anti-tampering (2026-12-15 08:11)
- [ ] Every success figure labelled: platform, paid vs organic,
      brand-reported vs independent, sentiment; no cross-platform sums
- [ ] Named-recipient share trigger stated ("send this to…") or utility
      pain solved (household cost/time) — shareability alone fails
- [ ] 24–48h comment/backlash scan planned (AI-made? exploiting a moment?)
- [ ] No budget/creative change on common-cause noise (Deming funnel);
      changes only on special-cause signal or pre-registered PDSA
- [ ] Test validity: hypothesis+OEC+power/MDE+SRM check; incrementality
      claims only from no-ad holdout, never attribution

## Gate 28 — Prompt provenance + continuity + cutdown-first (2026-12-15 09:11)
- [ ] Prompt record saved: model+version, prompt, seed/settings, reference
      assets with roles, licence per model/node — reproducible or fail
- [ ] Continuity lock verified frame-by-frame: hero/pack/face/truck does
      not morph between shots (Coke/Toys R Us backlash pattern)
- [ ] 20s (and 6s) cutdown understood muted BEFORE hero film approved;
      hero is not the feed ad (Amazon pattern)
- [ ] Recurring asset or local usage occasion named; cold one-off hero
      with no memory asset flagged brand-risk (Aldi/Duo vs Jaguar)
- [ ] Product proof inside first 5s; star/mood without proof = reach
      without engagement risk (Egypt bank pattern)
- [ ] AI disclosure set in-platform (TikTok toggle / Google label),
      not only caption; comment-backlash scan at 24-48h (Gate 27)

## Gate 29 — TikTok early branding + claim expiry (2026-12-15 10:11)
- [ ] Brand in-scene within 2s (sonic asset / fluent character /
      product in use); logo overlay alone = fail (System1 a)
- [ ] Frame-0 on-screen text carries the hook (text-first fixation b);
      platform-native grammar, not polished TV cutdown
- [ ] Search intent declared (inspiration..purchase, WARC a) and
      proof/price presence matches it
- [ ] Every algorithm threshold cited is dated and re-tested on own
      account; folklore completion % never gates spend (SIGIR a)
- [ ] Secondary metrics that conflict (Trident 2.4% vs 2,377%) are
      reconciled to a primary source or removed from the deck
- [ ] Account judged by median views + likes/video, not followers
      or single outlier (Scrub Daddy vs Ryanair pattern)

## Gate 30 — Psychology diagnosis + defaults/sludge + vampire (2026-12-15 11:11)
- [ ] Bottleneck named (COM-B / Fogg B=MAP); fix matches it — no
      motivation ad for a friction/opportunity problem
- [ ] Default = honest best option pre-selected; sludge audit passed on
      every funnel step; no dark pattern (FTC 2022 / deceptive.design list:
      fake scarcity, fake social proof, confirmshaming, hidden costs)
- [ ] Social proof provincial + verifiable (local, situation-matched,
      selection rule shown); generic counts alone = weak, flagged
- [ ] Action-is-the-product: one 10-second action named (use/buy/check/
      share/install) or ad labelled awareness-only; intent/purchase
      measured separately from views
- [ ] Vampire test: unbranded recognition beats nearest rival/star;
      identity exclusion ("against me" segment) named and decided
- [ ] Close = if-then step + immediate reward/commitment; peak + end
      designed; folk constants banned (loss 2.25x, choice-overload law)

## Gate 31 — Character ownership + attribution (2026-12-15 15:11)
- [ ] Who owns the character after the contract ends? Star/creator ad
      plants >=1 owned asset (voice/move/phrase/sidekick/mascot)
- [ ] Deletion test: remove character, story collapses = driver;
      unchanged = sticker, rework
- [ ] Attribution leak: same star not fronting 2 brands same
      season/category without hard visual/sonic differentiation;
      correct-attribution measured, not views alone
- [ ] Rented attention reported separately from accumulating asset;
      every figure tagged source/platform/date/type, platforms never summed
- [ ] Synthetic persona: stylized not near-human (uncanny), supporter
      not controller, FTC/TikTok AI + endorsement disclosure in-content;
      weights/free-tier licence checked (InsightFace, FLUX dev traps)
- Next in rotation: youtube-algorithm / facebook-algorithm (40/100).

## Gate 38 — Model-dialect + reference-budget + plate-first (2026-12-15 22:11)
- [ ] Prompt record names model+version+date; negatives/dialogue-quote
      syntax verified for THIS model, not copied from another guide
- [ ] Reference count inside stable range (start 1 hero + 1 style + 1
      motion); every asset role re-mentioned at its beat; no burned-in
      role labels; character slots all filled or invention accepted
- [ ] Geometry plate verified before motion spend: pack/face/logo locked
      in keyframe, video model only moves it; plates archived as statics
- [ ] One detail that cannot be lost named pre-generation; CTA/price/
      claims composited by editor, never generated text
- [ ] Prompt optimizer (if used) has held-out eval + version log;
      exemplar set curated before instruction rewriting
- Next in rotation: tiktok-algorithm (57/100).

## Gate 39 — TikTok behaviour-first + waves + search-as-media (2026-12-15 23:11)
- [ ] Listening log: existing TikTok behaviour/hack/phrase/sound the
      brief officialises (KFC Om Bdr pattern); invention-only brief
      labelled risk, not presented as trend
- [ ] Creator waves before paid hero: multiple cheap native cells,
      Spark/Smart+ budget follows organic winners (Puy du Fou CPA
      -79%, Eternal $2-5 CPM Spark); creative variety refreshed
      (stale creative = CPA decay, TikTok -29% variety figure)
- [ ] Search treated as media: intent phrase spoken+on-screen+
      caption, search rank/intent in KPI set (Chipsy Brand Lift,
      Gap #1 search); feed views alone never the KPI
- [ ] Conversion surface staffed: Messaging Ads/DM/WhatsApp reply
      rota <3 min in ad hours, welcome/FAQ prompts ready; LIVE
      claim demonstrated live if LIVE format used (du pattern)
- [ ] Egypt availability verified in-account for Shop/GMV Max/
      Creative Challenge/Search Ads/Rewards, or plan uses evidenced
      routes (Spark, Smart+ catalog, messaging, brand deals)
- [ ] Disclosure + AI labels on; undisclosed creator content =
      fail (DSA blind-spot audit); pre-publish moderation check +
      appeal owner named (automation-first enforcement)
- [ ] Figure labels: platform/agency/founder/tracker/Brand-Lift/
      sales; scale needs decision-grade metric, not views/award
- Next in rotation: customer-psychology / ai-video-directing (61/100).

## Gate 40 — Strategy-before-tactics + future-buyer QC (2026-12-16 00:11)
- Diagnosis/STP written before channel/format choice; where-to-play names
  excluded segments; where/how pair passes what-would-have-to-be-true.
- Brand:activation split + in-market share estimate (95-5 logic) declared;
  brand work judged on memory/CEP/asset metrics, activation on cash CPA.
- Plan states Demand Power vs Pricing Power; difference claim evidenced,
  not asserted; distinctive assets registered fame x uniqueness.
- Hero creative emotion + early-branding pre-check passed before scale;
  engagement rate banned as brand KPI; attention metric validated by lift.
- FAIL: tactics-first plan, celebrity-owned asset with no transfer plan,
  performance-only budget with no future-buyer line.

## Gate 41 — Retention-by-action + contrast-proof QC (Loa Vert @artgrowthclub teardown 2026-12-16)
- [ ] Unresolved physical/visual task runs parallel to narration and resolves only at payoff (retention by action); task is story-true, not destruction bait
- [ ] Frame 0 contrast/proof legible muted <1s; every counter ours/sourced/labelled, screenshots never causal proof
- [ ] Platform-change claim verified official source + date; no unverified "secret/hack"
- [ ] Idea traced to search/viewer question or proven-format log; fingerprint asset recognisable without channel name
- [ ] Exactly one next step (one keyword OR one choice question) matched to bio/pinned comment
- [ ] Portfolio rule: median + hit-rate tracked, winner gets sequel with one variable changed, loser premise killed/reworked

## Gate 42 — AI-directing QC (2026-12-16 01:11, Kantar/System1 + 20-ad measure)
- Seamless-or-declared: unprompted viewer test — if the AI tell is
  noticed AND distracts from brand/product, reshoot or declare the
  style deliberately (animation/chaos). Almost-real fails.
- Brand at emotional peak: pack/mascot/sonic present inside the peak
  beat, not only opening/end card (Kantar Liquid Death rule).
- Vendor-exit archive: reference sheets, ingredients, per-shot prompts,
  settings, VO masters, edit project stored model-agnostic (Sora
  shutdown rule); re-shootable on another model in one day.
- Consent file: likeness attestation, who may use it, revoke path,
  heir rights for deceased icons — signed before generation.
- Licence chain logged per tool: code + weights + detector/dependency
  + partner-model indemnity status; non-commercial parts swapped out.
- Mascot/character sheet check per take (anatomy, proportions,
  material, colours) against official reference.
- Egypt cultural-mediator sign-off: landmarks, food, dress, dialect,
  seasonal/religious cues reviewed by named human.

## Gate 44 — YouTube originality/launch QC (2026-12-16 03:11)
- [ ] Originality delta visible vs any source; aggregator/re-upload reach risk cleared (2026-10-01 rule)
- [ ] Public views labelled first-frame definition; decisions on engaged views/completion/shares
- [ ] Hype + Shopping affiliate eligibility verified in Studio for the actual Egypt channel (not assumed)
- [ ] Host channel chosen deliberately (brand/artist/creator) with brand+topic search capture plan
- [ ] Repeatable format + one remembered line; sequel/next-video inventory exists
- [ ] A/B test winner metric (watch-time Studio vs CTR TubeBuddy) declared pre-test
- FAIL: near-copy upload, counter growth claimed across definition change, paid hype presented as organic

## Gate 45 — Visual glance/fluency QC (2026-12-16 04:11)
- [ ] Upfront gist at 100ms-1s (product+brand+message); no mystery/false-front in feed/OOH/Frame 0
- [ ] Feature complexity low at hero, design complexity structured (Pieters/Wedel/Batra)
- [ ] First fixation = goal element; brand AOI not in fog (predicted heatmap = flag, not proof)
- [ ] Face gaze/hand/motion onset-or-stop vector to product/price/CTA
- [ ] WCAG contrast floors on final frame: text 4.5:1, large/graphics 3:1, unrounded
- [ ] De-branded recognition AND one-line message playback both pass (fluency != emotion)
- FAIL: cluttered hero field, brand <~5% attention unaddressed, universal colour-meaning claim

## Gate 46 — Facebook system QC v2 (2026-12-16 05:11)
- [ ] FB split published; shares+comments+saves/1k views vs own median, paid labelled
- [ ] Public Q&A/searchable version exists (Groups Search + AI Mode corpus; private != retrievable)
- [ ] Comment-quality seed: substantive first comments, pin best, staffed replies (no fake engagement)
- [ ] Negative-feedback match: promise fits audience shown (Show less/hide trains exclusion)
- [ ] Distribution state diagnosed: removed vs reduced vs not-recommended; Support home clean
- [ ] Paid: distinct concepts counted (first frames), Creative diversity checked, fatigue status read
- FAIL: counter-only reporting, outrage/angry bait, unlabelled realistic AI, duplicate-creative pile

## Gate 48 — Engagement artefact + stance QC (2026-12-16 07:11)
Fail = fix that item only. (1) One postable artefact named (card/
phrase/sound/template/game) + named receiver + sender-identity line.
(2) KPI split declared: sends/reach or shares/1k for reach, saves
for utility, comments for stance — denominators labelled, no
'share = Nx like'. (3) Comment-stance sample plan (n, platform,
exact quotes, self-selected caveat) + hypocrisy check vs brand
record + process/BTS object if craft/AI is the story. (4) UGC
rights/consent + commerce-page placement. (5) No bait wording.
Verdict: `Film | G48.1..5 | LAUNCH / FIX Gn`.

## Gate 49 — Symptom→Cause→Fix diagnostics (2026-12-16)
Mandatory skill: `skills/symptom-cause-fix-diagnostics/SKILL.md`.
- [ ] Primary intended response declared; seven rows scored 0/1/2 before spend/upload; primary row = 2; every 0 justified or fixed; total >=9/14 unless narrower format contract declared
- [ ] Promise/tension/relevance/teach/feel-seen/identity/proof evidence visible in the film, not only in the brief
- [ ] Prediction recorded pre-publish: primary metric, denominator, baseline median, decision window
- [ ] Post-publish: earliest broken funnel stage first; rival causes listed; one-variable sequel/rework/kill/inconclusive decision
- FAIL: diagnosis from raw views, no denominator, paid/organic summed, fake proof/testimonials, changing every variable at once

## Gate 50 — Egyptian golden announcer QC (2026-12-17)
- [ ] Voice auditioned on hardest line (name/numbers/brand/slogan), clarity beats raw depth
- [ ] Cairo dialect as spoken; selective tashkeel only; numbers separated as spoken words
- [ ] One emphasis word per sentence; pause before verdict/brand; final pitch falls
- [ ] Pace contrast: setup moves, explanation clean, brand lands slow; no shouting/pitch-shift
- [ ] Transcribe-back zero meaning-changing errors; phone-speaker listen first/peak/final
- FAIL: forced bass, fusha bulletin drift, flat pace, swallowed endings, rising slogan tail

## Adoption phase C merges (2026-12-17)
- Review notes are frame pins per `../frame-pinned-review-desk/SKILL.md` (builder != judge, veto pins block publish, honest score).
- Pre-render compliance/cost per `../ad-compliance-cost-gates/SKILL.md` (fact-source validator, supplement-claims validator, cost-before-render, priced tiers).

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Ad QC Gates — 8/8 before spend** — Ad QC Gates — 8/8 before spend Fail any gate → fix that gate only, re-check. Never launch on beauty alone. How to run: one reviewer who didn't make the ad, phone in hand, muted first. Mark each gate PASS/FAIL with the ev
- **Candidates:** generate diverse production/QC candidates differing by workflow, check order, evidence capture, threshold, and repair lever; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** defect detection 35, false-alarm control 20, speed/cost 15, evidence quality 15, learning value 15.
- **Hard gates:** hard gates cannot be averaged away; no fake scores; calibrated probability only; final artifact verified in real environment.
- **Evidence:** frame/evidence strip, gate ledger, before/after metrics, calibration log; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the shipped/published whole and feed measured outcomes into the next climb; then run the repo final-whole climb before ship/publish.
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
