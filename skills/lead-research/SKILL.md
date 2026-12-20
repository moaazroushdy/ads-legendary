# Lead Research — بحث الليدز
References: gosom/google-maps-scraper (MIT — ToS caution, see Ethics), eracle/OpenOutreach (Apache-2.0). See ../../SOURCES.md.

## When to use
- Building a prospect list for outreach-gtm: doctors/pharmacies, clinics, shops, B2B accounts in a defined geography.
- Expanding into new governorates/regions/villages where no CRM list exists yet.
- Refreshing a stale list: verify numbers, drop dead listings, add newly opened locations.
- NOT for private individuals' personal data — public business listings only.

## Workflow
1. **Define ICP first:** specialty/segment, geography in scope AND explicitly out of scope, size signals, exclusions.
2. **Collect from public sources:** official Places API / public Maps listings, directories, booking platforms, association pages, public social pages.
3. **Verify each record:** phone/WhatsApp only if publicly listed, with the source link stored beside it.
4. **Score:** fit (ICP match) × trigger (new branch, hiring, reviews pain) × reachability (public number/WhatsApp present).
5. **Dedupe:** same business across sources merges into one row; keep the strongest source link.
6. **CRM sheet:** fixed columns (name, segment, area, phone, WhatsApp, source, score, status); status column is human-owned.
7. **Append-only updates:** new batches add rows; never overwrite contact-status or notes a human entered.

## Rules
- Never invent a number, name, or address. Missing = blank + "not publicly listed", never a plausible guess.
- Every contact detail carries its public source link; no source = not a lead, it's a rumour.
- Booking platforms often hide numbers behind login — record the listing, leave phone blank, do not bypass.
- Egypt playbook (from the doctor-leads system): governorates, regions (أقاليم) and villages (قرى) in scope per brief; distant villages count, excluded urban zones stay excluded until the brief changes.
- Sparse regions/specialties are reported as sparse with counts — exhaust public sources before saying "unknown".
- Report concrete progress counts per batch (found / with number / with WhatsApp / by region).

## Templates / prompts
- ICP brief: `Segment: [ ] | Geography in: [ ] | Geography OUT: [ ] | Must-have signals: [ ] | Exclusions: [ ]`
- Score rubric: `Fit 0–3 + Trigger 0–3 + Reachability 0–3 = call-first ≥7, nurture 4–6, park ≤3`
- Sheet columns: `name | segment | governorate | area/village | phone | whatsapp | source_url | score | status | notes`
- Research prompt: "Find publicly listed [segment] in [area]. Return only entries with a public source URL. If a phone is not publicly shown, write 'not listed' — never estimate one."

## QC checklist
- [ ] ICP + in/out geography written before collecting
- [ ] Every phone/WhatsApp has a public source link; zero invented numbers
- [ ] Duplicates merged; status column untouched by automated updates
- [ ] Scores applied; call-first list derived and sized realistically
- [ ] Batch counts reported (total / reachable / by region), gaps named honestly

## Ethics / ToS guardrails
- **google-maps-scraper caution:** scraping Google Maps may violate Google ToS — prefer the official Places API and public listings; respect robots.txt and rate limits.
- Public business data only: never private personal numbers, never data behind logins/paywalls, never bypass access controls.
- Honour removal/opt-out requests; a lead who says stop leaves the list permanently.
- Store the minimum data needed; don't resell or share lists outside the agreed purpose.

## Sources / attribution
- gosom/google-maps-scraper (MIT, 8,778★): adopted WITH ToS caution — Places API/public listings preferred over scraping.
- eracle/OpenOutreach (Apache-2.0, 4,033★): B2B lead-gen ideas → this skill + outreach-gtm.
- Egypt governorates/villages method: Moaaz doctor-leads system (own work). Full audit: ../../SOURCES.md.

## Champ Mack channel upgrade (2026-12-14, 39/40 transcripts)
Source: research/champ-mack-channel-analysis.md (grade c claims, method adopted with ethics filter).
- **Exact-words fields:** every lead row gains `pain_exact | dream_exact | objection_exact` quoted from their public post/review — outreach quotes their words, never paraphrase-invented pain.
- **Three extra public lead sources:** (1) competitor unhappy reviewers (1–3★ public reviews = already shopping for better; record review URL + exact complaint); (2) competitor post engagers (public likes/comments, score buyer-fit before contact); (3) lookalike-language (mine what current customers publicly say, find others saying the same — language matching, NOT any platform's private algorithm; never claim otherwise).
- **Old-lead reactivation queue:** dormant leads re-checked weekly against new public signals (post, review, hiring, expansion); follow-up only on a fresh trigger, capped, opt-out honoured.
- Guardrail unchanged: public business data + source link per record; scraping profiles/emails at scale can breach ToS — prefer official APIs/public listings, human approves contact.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Lead Research — بحث الليدز** — Lead Research — بحث الليدز References: gosom/google-maps-scraper MIT — ToS caution, see Ethics, eracle/OpenOutreach Apache-2.0. See ../../SOURCES.md.
- **Candidates:** generate diverse offer/message candidates differing by audience pain, angle, proof, price framing, guarantee/risk reversal, and CTA; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** qualified response 30, value clarity 25, trust/proof 20, margin/unit economics 15, shareability 10.
- **Hard gates:** truthful claims; product/price accuracy; no unsupported cure/proof claims; economics survive CAC/margin math.
- **Evidence:** offer sheet, unit-economics check, creative contact sheet, bounded lead/spend test where authorised; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** judge creative + landing + follow-up + economics as one funnel; then run the repo final-whole climb before ship/publish.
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
