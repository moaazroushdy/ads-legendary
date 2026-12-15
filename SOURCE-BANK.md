# SOURCE-BANK — Ads Legendary

Deduplicated registry of strong, effective, successful sources per topic.
Goal: **100 sources per topic**, accumulated over time by an hourly cron.
Seeded 2026-12-14 from repo research files first, then web search.
**No padding: only URLs that appeared verbatim in repo files or search
results. No invented, guessed, or dead links.**

## Counts (2026-12-15, hourly evolve 22:11 EET: ad-prompting 54->86 incl. renumbered rows)

| # | Topic | Count | Remaining to 100 | File | Related skill |
|---|-------|------:|-----------------:|------|---------------|
| 1 | Ad prompting | 86 | 14 | [research/source-bank/ad-prompting.md](research/source-bank/ad-prompting.md) | skills/ad-prompt-engineering |
| 2 | Engagement / share / comment | 69 | 31 | [research/source-bank/engagement-share-comment.md](research/source-bank/engagement-share-comment.md) | skills/engagement-share-comment-secrets |
| 3 | Visual science / framing | 67 | 33 | [research/source-bank/visual-science-framing.md](research/source-bank/visual-science-framing.md) | skills/visual-neuroscience-framing |
| 4 | Character / persona | 70 | 30 | [research/source-bank/character-persona.md](research/source-bank/character-persona.md) | skills/character-and-format-fingerprint |
| 5 | Offers / sales closing | 77 | 23 | [research/source-bank/offers-sales-closing.md](research/source-bank/offers-sales-closing.md) | skills/offer-architecture + skills/sales-closing-legends |
| 6 | Customer psychology | 61 | 39 | [research/source-bank/customer-psychology.md](research/source-bank/customer-psychology.md) | skills/customer-psychology-desire |
| 7 | AI video directing | 61 | 39 | [research/source-bank/ai-video-directing.md](research/source-bank/ai-video-directing.md) | skills/ai-video-ad-directing |
| 8 | YouTube algorithm | 64 | 36 | [research/source-bank/youtube-algorithm.md](research/source-bank/youtube-algorithm.md) | skills/youtube-algorithm-viral |
| 9 | TikTok algorithm | 57 | 43 | [research/source-bank/tiktok-algorithm.md](research/source-bank/tiktok-algorithm.md) | skills/tiktok-algorithm-viral |
| 10 | Facebook algorithm | 68 | 32 | [research/source-bank/facebook-algorithm.md](research/source-bank/facebook-algorithm.md) | skills/facebook-algorithm-viral |
| 11 | Competitor analysis | 69 | 31 | [research/source-bank/competitor-analysis.md](research/source-bank/competitor-analysis.md) | skills/competitor-ad-analysis |
| 12 | PDCA / quality | 79 | 21 | [research/source-bank/pdca-quality.md](research/source-bank/pdca-quality.md) | skills/quality-monitoring |
| 13 | Marketing plan / strategy | 63 | 37 | [research/source-bank/marketing-plan-strategy.md](research/source-bank/marketing-plan-strategy.md) | skills/marketing-plan |
| | **TOTAL** | **891** | **409** | | |

Entry format (every row, no exceptions):
`name | type (official doc/book/expert/video/paper/tool/repo) | essence 1–2 lines | grade a/b/c | URL`

## Evidence grades

- **a** — official platform/vendor doc, peer-reviewed paper, or measured data.
- **b** — established practitioner book/expert consensus, primary talks.
- **c** — heuristic, single-creator claim, leaked/reported material, or
  secondary synthesis. Grade-c algorithm claims are always overridden by the
  grade-a official doc in the same file.

## Accumulation rules (hourly cron — follow exactly)

1. **Quality bar over quota.** Never add a source just to move the count.
   Reject SEO listicles, AI-spam summaries, content farms, unverifiable
   claims, and anything you cannot attribute to a named author/org.
2. **URL provenance.** Only URLs returned verbatim by a search result or
   already present in a repo file. Never construct/guess a URL from a domain
   or a title. If the exact URL is not in hand, the source does not enter.
3. **Dedupe key (global, across all 13 files).** One URL lives in exactly
   ONE primary topic file.
   - YouTube: key = video ID (watch/embed/youtu.be forms are the same key).
   - Everything else: strip scheme, `www.`, query, fragment, trailing slash;
     lowercase host+path.
   - Before adding, grep all `research/source-bank/*.md` for the key.
4. **Essence required.** No name-only entries. Every row carries a 1–2 line
   essence (الزتونة): the usable lesson, not a description of the source.
   If you cannot state the lesson, you have not read enough to add it.
5. **Grade honestly.** Official/peer-reviewed/measured = a; practitioner
   consensus = b; single voice/reported/leaked = c. Label reported figures
   as reported; never upgrade a claim's grade because it is popular.
6. **Ethics filter.** No fake testimonials, manufactured scarcity, pressure
   tactics, engagement bait, or harmful targeting. Historically effective
   but harmful sources (e.g. Marlboro Man, pressure-closing) may be listed
   only with an explicit critical/ethics note in the essence.
7. **Topic assignment.** File under the topic where the lesson is USED, not
   where the author is famous. Cross-topic value goes in the essence text,
   not in a duplicate row.
8. **After each run:** recount rows per file, update the counts table above
   (count + remaining + total), and append any genuinely NEW strongest
   lesson to the related `SKILL.md` under a dated
   `## Source-bank additions (YYYY-MM-DD, see ../../SOURCE-BANK.md)` header.
   Do not duplicate lessons already in the skill.
9. **Priority order for thin topics:** character/persona, TikTok, YouTube,
   Facebook, competitor analysis, visual science — official docs and
   peer-reviewed work first, then named experts, then tools/repos.
10. **Stop condition per topic:** 100 verified rows. Past 100, replace the
    weakest grade-c row only with a strictly stronger source (note the swap).

## Provenance of the seed run (2026-12-14)

- Repo research reused first: `research/experts-top20-videos.md` (expert
  talks routed to topics), `research/books-visual-engagement-top10.md`,
  `research/experts-and-ad-books.md`, `research/marketing-books-and-campaigns.md`,
  `research/sales-books-and-tools.md`, `research/ai-video-top10.md`,
  `research/creator-analysis.md`, `SOURCES.md` (audited GitHub repos).
- Web search added official docs (YouTube/TikTok/Meta/Google Veo/OpenAI),
  peer-reviewed work (Berger & Milkman 2012), NN/g, WCAG, ASQ/Deming,
  Cialdini Institute, HBR, and publisher pages.
- ~298 unique URLs existed across repo Markdown; most were weak
  SEO/listicle/aggregator pages and were deliberately excluded.
- A few book entries point to the best verified page found for that book
  (publisher, Google Books, or a reading list that names it) rather than a
  guessed encyclopedia URL.
