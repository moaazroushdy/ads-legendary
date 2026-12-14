# Validation Test — 20 Real Videos >1M Views vs the Repo Rubric

## الخلاصة بس — The single most descriptive thing

**A named-recipient share trigger carried by a recognizable fingerprint:
19/20 winners (95%) give the viewer someone specific to send it to, and
18/20 (90%) are instantly recognizable as *theirs* — character, format,
or voice. Hook gets the view; share+fingerprint explain the millions.**
Frame-0 hook (85%, 17/17 native short-form) is the entry ticket, not the
multiplier.

**What was missing in the skills (now fixed):** the rubric treated every
rule as universal. Save (35%), curiosity gap (60%), loop (60%) and pacing
are **per-niche levers, not gates** — kids/utility wins on search+save,
comedy/AI-novelty wins without a gap, ads end on CTA not loop, paid
celebrity distribution (Hilton 1.9B at rubric 1/10) must be excluded from
organic validation. QC now splits hard gates vs declared levers.

**Date checked:** 2026-12-14 · **Sample:** 20 videos, all >1M views, across
YouTube Shorts / YouTube, TikTok, Instagram Reels, Facebook; niches:
stickman/motivation, ads, AI video, kids, comedy, education, sales.
**yt-dlp:** not installed on this machine (`which yt-dlp` → not found), so
view counts/titles/durations come from web sources cited per row; each
count is dated as its source states it (checked 2026-12-14, counts
themselves range from 2010–2026 snapshots — flagged where stale).

## Honest method note (read before trusting any number below)

- **Scoring basis:** title, thumbnail/format description, description,
  transcript excerpts and metadata from the cited sources — **not**
  full frame-by-frame analysis. Where a source describes the opening
  (e.g. Zach King mid-flight, Dollar Shave Club warehouse monologue),
  frame-0/pacing scores rest on that description; elsewhere they are
  inferred from the known format. **Confidence per video** is in the
  table: H = opening/format documented in source, M = title+format
  known, frames not inspected, L = only aggregate/secondary description.
- **No control group.** All 20 are winners (>1M, most ≫10M). A hit rate
  here says "winners usually have X", never "X causes views" and never
  "videos without X fail". Estimating lift needs matched <100K controls
  from the same niches — recommended next test, not done here.
- **Selection bias is real:** several rows are all-time record holders
  and two are paid/promoted or platform-boosted (rows 17, and partly 8).
  Sensitivity analysis below re-computes hit rates without them.
- Scores are binary 0/1 against strict definitions (below). A 0 means
  "not detectably present as a designed trigger", not "bad video" —
  several 0s are deliberate (slow kids pacing, low-fi ad, obvious
  Khaby outcome).

## Rubric (from repo skills)

| Code | Rule | Source skill | 1 = |
|---|---|---|---|
| F0 | Frame-0 hook | hook-and-copywriting, visual-neuroscience-framing | Tension/subject readable <1s, mid-action or contest visible |
| GAP | Curiosity gap ~50% | engagement-share-comment-secrets | Question clear, answer hidden, viewer ~50% confident (binary contest, prediction) |
| VIS | Visual contrast/centering/negative space | visual-neuroscience-framing | One focal point, figure/ground separation, uncluttered hero frame |
| PACE | State change every 2–5s | visual-neuroscience-framing | Cut/zoom/new information at 2–5s cadence |
| SHR | Share trigger | engagement-share-comment-secrets (STEPPS) | Named receiver / social currency / high-arousal emotion |
| COM | Comment trigger | engagement-share-comment-secrets | Built-in binary, prediction, identity tag or tag-a-person |
| SAV | Save trigger | engagement-share-comment-secrets | Practical/reference/replay utility worth saving |
| FPR | Character/format fingerprint | character-and-format-fingerprint | Repeatable ownable character/format (borrowed celebrity ≠ 1) |
| B/T | Story But/Therefore | engagement / legendary arc | Conflict turns: want → but obstacle → therefore action |
| P+L | Payoff + loop | engagement-share-comment-secrets | Payoff is last beat and ending loops/reopens |

## The 20 videos

Scores order: F0 · GAP · VIS · PACE · SHR · COM · SAV · FPR · B/T · P+L

| # | Video (creator) | Platform / niche | Views (source, count date) | Scores | Σ | Conf. | Verdict |
|---|---|---|---|---|---|---|---|---|
| 1 | Motivation vs Discipline vs Obsession vs Madness: Who Escapes First? (Varkyn) | YT Shorts / stickman motivation | 30.09M ([vidIQ](https://vidiq.com/youtube-stats/channel/@varkynyt/), 2026-12-12) | 1 1 1 1 1 1 0 1 1 1 | 9 | M | Textbook rubric hit: 4-way contest = GAP+COM in title alone |
| 2 | Motivation vs Discipline vs Obsession: 365 Days on One Bar (MindFrame) | YT Shorts / stickman motivation | 29.54M ([youtuber.wiki](https://youtuber.wiki/wiki/mindframeanim), 2026-12-10) | 1 1 1 1 1 1 0 1 1 1 | 9 | M | Counter (365 days) makes progress visible; identity tag built in |
| 3 | Manicure Professional (micoanimation, 0:09) | YT Shorts / stickman comedy | 49.5M ([shortscrafter](https://shortscrafter.com/blog/how-to-make-viral-stickman-videos), 2026-11-23) | 1 0 1 1 1 0 0 1 0 1 | 6 | M | 9s gag: no gap, no story, no comment design — loop+share carry it |
| 4 | Stickman Lore (Ninye, 0:49) | YT Shorts / stickman story | 44.1M ([shortscrafter](https://shortscrafter.com/blog/how-to-make-viral-stickman-videos), 2026-11-23) | 1 1 1 1 1 1 0 1 1 1 | 9 | M | Narrated identity mystery (why red eyes) + punchline payoff |
| 5 | What If You Dig A Hole Through Earth and jump in? (Angelo Motion) | YT Shorts / education | 171.2M ([hypestudio](https://hypestudio.ai/en/blog/most-watched-short-video-formats), read 2026-11-16) | 1 1 1 1 1 1 1 1 1 1 | 10 | M | Only perfect 10: what-if gap + staged escalation + save-worthy fact chain |
| 6 | How Stitches Work (Zack D. Films) | YT Shorts / education | 255.9M ([youtuber.wiki](https://youtuber.wiki/wiki/zackdfilms), 2026-12-13) | 1 1 1 1 1 0 1 1 0 1 | 8 | M | Procedural, not But/Therefore; no comment design needed at this scale |
| 7 | Why Are 96,000,000 Black Balls on This Reservoir? (Veritasium, ~12min) | YouTube / education | 112.9M ([youtuber.wiki](https://youtuber.wiki/wiki/veritasium), 2026-12-13) | 1 1 1 0 1 1 1 1 1 0 | 8 | H | Long-form: pacing rule (2–5s) and loop simply don't apply; title gap does the work |
| 8 | Giving iPhones Instead Of Candy on Halloween (MrBeast) | YT Shorts / entertainment-giving | 1.993B ([kabo.sh](https://kabo.sh/creators/youtube/mrbeast), snapshot 2026-12-14) | 1 1 1 1 1 1 0 1 1 1 | 9 | M | Premise = hook; each door = state change + mini-payoff |
| 9 | They rejected my application to Hogwarts but I still found a way to be a wizard (Zach King, 18s) | TikTok / comedy-magic | 2.386B ([SocialCrawl](https://www.socialcrawl.dev/data/most-viewed-tiktok), 2026-12-14) | 1 1 1 1 1 1 0 1 1 1 | 9 | H | Opens mid-flight; reveal recontextualises frame 0 → rewatch loop |
| 10 | "Cm on bro 🤲🏾" life-hack reaction (Khaby Lame) | TikTok / comedy | 361.2M ([Virlo](https://virlo.ai/data/most-viewed-tiktoks), 2026-12-14) | 1 0 1 1 1 1 0 1 1 1 | 8 | M | GAP=0 on purpose: outcome is obvious — superiority laugh, not curiosity |
| 11 | Ballerina Cappuccina (Italian Brain Rot, AI character) | TikTok / AI video, kids-comedy | 55M+ ([imaginepro](https://www.imaginepro.ai/blog/2025/9/dont-look-now-but-theres-an-ai-generated-italian-teacup-on-your-childs-phone-3041), 2025) | 1 0 1 1 1 1 0 1 0 1 | 7 | L | Novelty + character + chant; no gap, no story — fingerprint is the whole engine |
| 12 | Chernobyl worker POV (AI historical POV, @timetravellerpov) | TikTok / AI video, education | 21.8M ([argil.ai](https://www.argil.ai/blog/ai-videos-that-went-viral-58d69), checked 2026-12-14) | 1 1 1 1 1 1 1 1 1 0 | 9 | L | Title is the hook; dread escalation; ending is a stop, not a loop |
| 13 | Baby Shark Dance (Pinkfong) | YouTube / kids | 17.62B ([scienceofapps](https://scienceofapps.com/blog/youtube-views/), counter read 2026-12-01) | 1 0 1 1 1 0 1 1 0 1 | 7 | H | Repetition/chant loop for toddlers; GAP/COM/B-T absent and irrelevant |
| 14 | Baby Learning With Ms Rachel — First Words, Songs and Nursery Rhymes | YouTube / kids-education | 2.44B ([vidIQ](https://vidiq.com/youtube-stats/channel/@msrachel/), 2026-12-13) | 0 0 1 0 1 0 1 1 0 0 | 4 | H | Anti-rubric winner: slow pace, no tension — parent search intent + replay/save utility |
| 15 | Our Blades Are F***ing Great (Dollar Shave Club, ~90s) | YouTube / ad, sales | 27M+ ([Wikipedia](https://en.wikipedia.org/wiki/Dollar_Shave_Club), count as of Nov 2020) | 1 0 0 1 1 1 0 1 1 0 | 6 | H | Verbal contrast vs cluttered warehouse; title gives answer away; CTA ending, no loop — still 12k orders/48h |
| 16 | The Man Your Man Could Smell Like (Old Spice, 30s) | YouTube / ad | 25M ([YouTube Official Blog](https://youtube.googleblog.com/search?updated-max=2011-01-07T15%3A16%3A00-08%3A00&max-results=7&start=49&by-date=false&hl=ms), 2010 count) | 1 1 1 1 1 1 0 1 1 0 | 8 | H | Scene-change every line = PACE; character fingerprint; payoff is a tagline, not a loop |
| 17 | Hilton — It Matters Where You Stay (Deepika Padukone) | IG Reels / ad | 1.9B ([Wikipedia](https://en.wikipedia.org/wiki/List_of_most-viewed_Instagram_reels), as of 2026-12-13) | 0 0 1 0 0 0 0 0 0 0 | 1 | M | Paid/promoted celebrity distribution: rubric score 1/10, views 1.9B — views ≠ organic pull |
| 18 | Has anyone seen the ball? (Muhammed Riswan) | IG Reels / sport-comedy | 558M+ ([Lifestyle Asia](https://www.lifestyleasia.com/ind/whats-on/news-whats-on/most-viewed-instagram-reels-of-all-time/), Oct 2025) | 1 1 1 1 1 1 0 1 1 1 | 9 | M | Question title + impossible control = gap, comment and share in one move |
| 19 | It's the simple joys in life… / Chewbacca Mom (Candace Payne, ~4min) | Facebook Live / comedy | 159M+ ([documentarytube](https://www.documentarytube.com/blog/viral-sensations-the-most-viewed-video-on-facebook-explained/) citing Guinness, by 2016-07-19) | 0 0 0 0 1 1 0 0 0 0 | 2 | H | Unscripted contagious laughter; no hook design, no pacing, no fingerprint at publish — emotion+share only |
| 20 | "Why Do My Employees Leave?" (Alex Hormozi) | YouTube / sales-business | 6.27M ([youtuber.wiki](https://youtuber.wiki/wiki/alexhormozi), 2026-12-13) | 1 1 0 0 1 1 1 1 1 0 | 7 | M | Owner's own question on screen = F0+GAP; talking-head visual/pacing score 0 and it still wins its niche |

Mean score: **7.25/10**. Platform mix: YouTube/Shorts 13, TikTok 4,
Reels 2, Facebook 1.

## Hit rates per rule (share of 20 winners scoring 1)

| Rule | Hit rate | Sensitivity: excl. paid #17 | Excl. #17 + unscripted Live #19 + long kids #14 (n=17 native short-form-ish) |
|---|---|---|---|
| Share trigger | **19/20 = 95%** | 19/19 = 100% | 17/17 = 100% |
| Fingerprint | **18/20 = 90%** | 18/19 = 95% | 17/17 = 100% |
| Frame-0 hook | **17/20 = 85%** | 17/19 = 89% | 17/17 = 100% |
| Visual contrast/centering/neg. space | **17/20 = 85%** | 16/19 = 84% | 15/17 = 88% |
| Pacing 2–5s | **15/20 = 75%** | 15/19 = 79% | 15/17 = 88% |
| Comment trigger | **15/20 = 75%** | 14/19 = 74% | 14/17 = 82% |
| But/Therefore story | **13/20 = 65%** | 13/19 = 68% | 13/17 = 76% |
| Curiosity gap ~50% | **12/20 = 60%** | 12/19 = 63% | 12/17 = 71% |
| Payoff + loop | **12/20 = 60%** | 12/19 = 63% | 12/17 = 71% |
| Save trigger | **7/20 = 35%** | 7/19 = 37% | 6/17 = 35% |

## Which rules describe success, which fail

**Describe winners (keep as gates):**
- **Share trigger (95%) and fingerprint (90%)** are the closest to
  universal. Every organic winner gives a named receiver or social
  currency, and a repeatable character/format a stranger can describe.
- **Frame-0 hook (85%)** — the three 0s are exactly the non-native
  formats (long kids compilation, paid Reel, unscripted Live). In
  native short-form it is 17/17. Keep as hard gate for Shorts/Reels/TikTok.
- **Visual (85%)** — exceptions are deliberate anti-polish (Dollar
  Shave warehouse, Hormozi talking head, car-selfie Live): verbal/
  identity contrast substitutes for visual contrast. Rule survives if
  reworded "one focal point + one contrast channel (visual OR verbal)".

**Conditional, not universal (demote from gate to niche lever):**
- **Save trigger (35%)** fails as a general rule. It appears only
  where utility/replay exists: education (rows 5,6,7,12), kids replay
  (13,14), business (20). Entertainment/motivation/comedy winners
  almost never have it — demanding a save trigger on a stickman
  contest or a gag is wasted design. Declare save only for
  utility niches; measure saves/1k there, ignore elsewhere.
- **Curiosity gap ~50% (60%)** — absent in obvious-outcome comedy
  (Khaby), novelty AI (Ballerina), chant kids (Baby Shark), answer-first
  ads (Dollar Shave). Those win on superiority laugh, novelty,
  repetition or identity instead. Gap is the strongest lever for
  contest/education/sales, not a requirement for comedy/kids/AI-novelty.
- **Payoff+loop (60%)** — loop half fails outside short-form: ads end
  on CTA/tagline (15,16), long education/kids end on completion (7,14),
  dread POV ends on a stop (12). Split the rule: *payoff-last* is
  near-universal in scripted winners; *loop* is short-form-only.
- **But/Therefore (65%)** — procedural (Zack D), chant (Baby Shark),
  gag (Manicure), novelty (Ballerina) win without conflict turns.
  Escalation chain ("and then bigger") substitutes in education/gag.
- **Pacing 2–5s (75%)** — fails exactly where the audience wants slow:
  toddlers (14), long-form (7), talking-head authority (20). It is a
  short-form retention rule, not a video rule.
- **Comment trigger (75%)** — kids (comments off/irrelevant) and pure
  spectacle (Zack D) win without it. Where present it is almost always
  the same mechanism as the gap (contest/prediction/identity).

**Hard exceptions that must not be copied:**
- **Row 17 (Hilton/Deepika, 1.9B, score 1/10):** paid celebrity
  distribution manufactures views the rubric cannot explain. Any
  "most-viewed" list mixing paid and organic poisons validation —
  always tag paid/promoted and exclude from organic hit rates.
- **Row 19 (Chewbacca Mom, 159M+, score 2/10):** unscripted
  high-arousal emotion + Facebook Live novelty in 2016. Real, but not
  a repeatable production recipe; emotion/share was the whole engine.
- **Row 14 (Ms Rachel, 2.44B, score 4/10):** search-intent + parent
  save/replay utility beats every retention rule. Kids-education is a
  different game: fingerprint + utility + catalogue, not hooks.

## Lessons → skill updates applied (2026-12-14)

1. **hook-and-copywriting:** frame-0 stays a hard gate for native
   short-form (17/17); curiosity gap demoted to niche lever with the
   four named substitutes (superiority laugh, novelty, chant/repetition,
   identity/answer-first).
2. **engagement-share-comment-secrets:** share+fingerprint are the
   near-universal pair; save trigger only for utility niches;
   payoff-last split from loop (short-form only); paid views excluded
   from validation.
3. **visual-neuroscience-framing:** contrast may be verbal/identity
   when visual is deliberately low-fi; pacing 2–5s scoped to
   short-form, explicitly off for toddlers/long-form/authority talking head.
4. **character-and-format-fingerprint:** fingerprint 90% — but borrowed
   celebrity fame does not count; AI-novelty characters (Ballerina)
   prove fingerprint alone can carry a video with no gap/story.
5. **ad-qc-gates:** QC split into hard gates (F0, share, fingerprint,
   one focal point) vs declared levers (gap, comment, save, loop)
   chosen per niche before production; a creative is not failed for
   missing a lever its niche doesn't use.

## Next test (not done here)

Matched controls: 20 videos <100K views, same niches/platforms/era,
scored blind with the same rubric. Only the winner-vs-control gap
estimates whether each rule actually discriminates. Until then every
hit rate above is descriptive, not causal.
