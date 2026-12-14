# Top 10 Advertising Experts — Research File

> Expanded from `experts-and-ad-books.md` (compressed version). Practitioner frameworks, not laws of nature.
> How to use: diagnose market / offer / awareness first, pick ONE primary lens per ad, generate variants
> against a control, and let tracked results — not taste — promote the winner. All principles below are
> paraphrased in our own words; no copyrighted text is reproduced.

**Routing cheat-sheet**

| Symptom | First lens |
|---|---|
| Offer weak / price resistance | Hormozi, Kennedy, Halbert |
| Claim generic, me-too | Reeves, Ogilvy |
| People start but drop off | Sugarman |
| Brand forgettable / no personality | Bernbach, Ogilvy, Sutherland |
| No social attention | Gary Vee |
| No proof / no tracking | Hopkins, Kennedy |
| Rational fix too expensive | Sutherland |

---

## 1. David Ogilvy (1911–1999)

**Who:** British-born founder of Ogilvy & Mather (1948); started in audience research at Gallup's institute.
Author of *Confessions of an Advertising Man* (1963) and *Ogilvy on Advertising* (1983). Built brands such
as Hathaway shirts, Schweppes and Rolls-Royce advertising on research plus a consistent brand personality.

**Core principles**
- Positioning first: decide what the product is, who it is for, and the single promise before writing anything.
- Do the homework: study the product, competitors and buyers until you find the one fact only you can say.
- The headline carries most of the ad's weight; most readers never go past it, so it must contain the promise.
- Specific facts beat adjectives: a checkable detail persuades where "best quality" rolls off.
- Long copy is fine when interest is high; people read what interests them, and length follows interest.
- Brand image is a long-term asset: every ad should add to a consistent personality, not chase novelty.
- Respect the buyer's intelligence: plain language, honest claims, no condescension.
- Test relentlessly and keep what wins; direct-response discipline should inform brand work.

**Actionable rules today (AI era)**
- Feed the model a research brief (product facts, reviews, competitor claims) before asking for copy; AI without facts produces adjectives.
- Generate 20–30 headline variants from one promise, then test the top few — volume is cheap, judgment is the bottleneck.
- Keep a brand-voice file (tone, forbidden words, signature devices) so AI output stays one personality across formats.
- Use AI to mine reviews/support tickets for the specific, pictureable fact that becomes the headline.
- Never let AI invent a fact: every specific claim needs a source a human verified.

**Concrete example:** The Rolls-Royce work is the textbook case — instead of luxury adjectives, the ad led with a concrete, sensory detail about how quiet the car was at speed, found through product research. One fact did the positioning, the proof and the memorability at once.

**Used in repo skill:** `hook-and-copywriting` (headline + promise), `visual-direction` (brand personality), `ad-qc-gates` (fact-check gate).

**Sources**
- https://y10.ai/blog/greatest-copywriters/
- https://love.marketing/school/what-is-marketing/psychology-and-pioneers
- https://www.tbs-education.com/news/madison-avenue-the-advertising-revolution/

---

## 2. Bill Bernbach (1911–1982)

**Who:** Co-founder of Doyle Dane Bernbach (DDB, 1949) and leader of the 1960s "creative revolution."
Famous for Volkswagen and Avis work that treated the audience as intelligent and the product's weakness as material.

**Core principles**
- Creativity is not decoration; how you say it is part of what you say, and form can be the strategy.
- Copywriter and art director work as equals from the start, not in sequence.
- Start from a human truth about the buyer, not from a product feature list.
- Admit the obvious weakness and reframe it — honesty about a flaw can become the reason to buy.
- Be different in form when everyone else sounds the same; sameness is invisibility.
- Principles endure, executions expire: copy the thinking, not the old ad.
- Originality must still sell; a clever ad that moves nobody is a failure, however awarded.
- Advertising cannot rescue a bad product for long — it only accelerates the verdict.

**Actionable rules today (AI era)**
- Use AI for divergent quantity (50 angles), then apply Bernbach judgment to pick the one with a human truth; AI converges on the average, so sameness is the default risk.
- Prompt for the weakness first: "list what buyers mock about this product" — then build the reframe.
- Pair copy and visual generation in one brief so words and image are conceived together, not pasted together.
- Ban category clichés explicitly in the prompt (stock phrases, stock scenes) to force difference.
- Test the brave version against the safe control; keep bravery only when it wins or ties with better recall.

**Concrete example:** Volkswagen's "Think Small" (1959) ran a tiny car image in mostly empty space while Detroit sold size. Smallness — the apparent defect — was reframed as honesty, economy and intelligence, and the empty layout itself broke the category's visual rules.

**Used in repo skill:** `visual-direction`, `ad-directing-production`, `hook-and-copywriting`, `competitor-ad-analysis` (find the sameness to break).

**Sources**
- https://www.tbs-education.com/news/madison-avenue-the-advertising-revolution/
- https://love.marketing/school/what-is-marketing/psychology-and-pioneers
- https://y10.ai/blog/greatest-copywriters/

---

## 3. Claude Hopkins (1866–1932)

**Who:** American direct-response pioneer; author of *Scientific Advertising* (1923). Turned advertising from
guesswork into measured salesmanship using coupons, keyed offers and split runs.

**Core principles**
- An ad is salesmanship multiplied: judge it by sales produced, not by applause.
- Make one specific, falsifiable promise and give the reason why it is true.
- Numbers, demonstrations and samples persuade more than superlatives.
- Speak to the buyer's consequence (what changes for them), not to the maker's pride.
- Key every ad and track every response so winners and losers are known, not debated.
- Reduce risk with sampling and guarantees; let the product prove itself.
- Information beats cleverness: a clownish ad entertains and is forgotten.
- Test small, scale what the test proves, kill what it refutes.

**Actionable rules today (AI era)**
- Every AI-generated variant ships with a tracking key (UTM, unique code, landing variant) or it does not ship.
- Replace each adjective in AI copy with a number, a demo or a named proof — or delete it.
- Use AI to design the test matrix (one variable at a time) and to summarise results; humans decide the kill/scale call.
- Build the guarantee/sample into the offer before writing copy; it is often the strongest line in the ad.
- Treat platform "engagement" as a diagnostic, not the goal; optimise to tracked revenue or qualified leads.

**Concrete example:** Hopkins-style coupon tracking let a mail-order advertiser know exactly which headline and which publication produced profitable orders, so budget moved to proven combinations instead of opinions — the direct ancestor of today's conversion tracking.

**Used in repo skill:** `cro-ab-testing`, `campaign-analysis`, `paid-media-ops`, `ad-qc-gates`.

**Sources**
- https://y10.ai/blog/greatest-copywriters/
- https://love.marketing/school/what-is-marketing/psychology-and-pioneers
- https://www.marketingsociety.com/the-library/anatomy-humbug-paul-feldwick

---

## 4. Rosser Reeves (1910–1984)

**Who:** Head of Ted Bates agency; author of *Reality in Advertising* (1961), where he formalised the
Unique Selling Proposition (USP).

**Core principles**
- Every ad must make a specific proposition: buy this and you get this benefit.
- The proposition must be one competitors either cannot or do not claim.
- It must be strong enough to move new buyers, not just please existing ones.
- One claim, repeated for years: changing the claim resets the memory you paid to build.
- Penetration (being remembered) and usage pull (being chosen) are different jobs; measure both.
- Product truth comes first — a USP invented in the copy department collapses on contact with reality.
- Originality for its own sake is dangerous; clarity and repetition are the craft.

**Actionable rules today (AI era)**
- Run the three USP gates on every AI angle: specific? unclaimed? moving? Fail one, regenerate.
- Audit competitor ads with AI scraping/summaries to find which claims are already owned and which hole is open.
- Lock the winning claim in a brand file; AI variants may change execution, never the proposition, without a test.
- Repeat the claim across formats (hook, caption, landing H1) so memory compounds instead of fragmenting.
- If no true USP exists, fix the offer/product first — do not ask AI to fabricate uniqueness.

**Concrete example:** The long-running M&M's proposition — chocolate that melts in the mouth, not in the hand — was a specific, ownable, demonstrable benefit repeated for decades, exactly the Reeves pattern.

**Used in repo skill:** `offer-architecture`, `competitor-ad-analysis`, `hook-and-copywriting`.

**Sources**
- https://y10.ai/blog/greatest-copywriters/
- https://love.marketing/school/what-is-marketing/psychology-and-pioneers
- https://www.marketingsociety.com/the-library/anatomy-humbug-paul-feldwick

---

## 5. Joe Sugarman (born 1938)

**Who:** American direct-response copywriter and founder of JS&A; author of *The Adweek Copywriting Handbook*
(2007) and *Triggers*. Sold products such as BluBlocker sunglasses through long-form print and TV ads.

**Core principles**
- The slippery slide: every element's job is to get the next element read, until the order form.
- Start very short and easy; a tiny first sentence lowers the cost of beginning.
- Plant curiosity seeds at paragraph ends that are paid off later, keeping momentum.
- People buy on emotion and justify with logic, so sequence feeling first, proof second.
- The buying environment matters: layout, price presentation and flow are part of persuasion.
- Honesty and admitting a flaw raise credibility more than perfection does.
- Use psychological triggers ethically — to help a good decision, not to trap.
- Copy should be as long as needed and as short as possible; edit until friction disappears.

**Actionable rules today (AI era)**
- Structure AI drafts as a slide: hook line, micro-yeses, curiosity seed, payoff, proof, offer, CTA — check each seam.
- In short video, translate the slide into seconds: frame 0 hook, open loop by second 3, payoff before the CTA.
- Ask AI for three openings under eight words; pick the one that makes the second line irresistible.
- Read AI copy aloud (or TTS it): anywhere you stumble is friction to cut.
- Keep a trigger checklist in the prompt, but require a truthful basis for each trigger used.

**Concrete example:** Sugarman's BluBlocker ads opened with a short, curiosity-charged line and stacked demonstrations and story beats so the reader kept sliding toward the order coupon — emotion (seeing the world differently) first, specifications as justification.

**Used in repo skill:** `hook-and-copywriting`, `shortform-clipping` (retention seams), `ad-directing-production`.

**Sources**
- http://fletchermethod.com/Guides/eight-buying-beliefs-guide.html
- https://www.jeremymac.com/blogs/news/10-best-advertising-books-every-marketer-should-read-in-2025
- https://makucopywriter.com/copywriting-books/

---

## 6. Gary Halbert (1938–2007)

**Who:** American direct-mail copywriter; author of *The Boron Letters*, written to his son. Famous for
personal-style sales letters mailed at enormous scale.

**Core principles**
- Market selection beats copy: a starving crowd outsells brilliant copy to the indifferent.
- List and offer come before words; who receives it and what is offered decide most of the result.
- Personal mail gets opened (the "A-pile"); advertising-looking mail gets binned (the "B-pile").
- The first hundred words decide whether the rest exists for the reader.
- Write the way a person talks: specific, story-led, one reader at a time.
- Identification before pitch: prove you understand the reader's pain before naming the product.
- Wallet behaviour is the only vote that counts; compliments are not data.
- Study proven letters by copying them out; craft is absorbed, not just read.

**Actionable rules today (AI era)**
- Before prompting copy, score the audience's hunger (search volume, existing spend, community pain language); if cold, fix targeting/offer first.
- Make AI output look native and personal (plain text, real sender, specific detail) instead of templated marketing.
- Feed AI real customer language from reviews/DMs so the opening mirrors the reader's own words.
- Generate the opening five ways and test; Halbert's first-100-words rule is now the first-3-seconds rule.
- Judge variants by purchases/bookings, never by likes or internal taste.

**Concrete example:** His family coat-of-arms letter was mailed hundreds of millions of times because it read like personal mail about the reader's own name — a hungry identity itch, a personal opening, and an offer matched to both.

**Used in repo skill:** `lead-research`, `outreach-gtm`, `hook-and-copywriting`, `offer-architecture`.

**Sources**
- https://www.dropdeadcopy.com/the-boron-letters/
- http://fletchermethod.com/Guides/eight-buying-beliefs-guide.html
- https://www.jeremymac.com/blogs/news/10-best-advertising-books-every-marketer-should-read-in-2025

---

## 7. Dan Kennedy (born 1954)

**Who:** American direct-response consultant and author; *The Ultimate Sales Letter* (1990) and the *No B.S.*
book series; creator of the Magnetic Marketing system for small businesses.

**Core principles**
- Message–market–media match: the right words, to the right people, through the right channel — all three or it fails.
- Every piece of marketing makes an offer, gives a reason to respond now, and gives clear instructions.
- Track everything to profit; kill losers quickly and without sentimentality.
- Follow-up is where the money is: most buyers need multiple contacts, so build the sequence.
- Niches beat broad markets: a specific group with a specific pain pays premium prices.
- Damaging admissions build credibility: concede a real flaw before the prospect finds it.
- Do not copy big-brand image advertising on a small-business budget; copy direct marketers instead.
- Results rule: if it cannot be measured, it is a hobby, not marketing.

**Actionable rules today (AI era)**
- Brief AI with the triangle first (exact market, exact message angle, exact media) — vague briefs produce vague ads.
- Every AI variant must contain offer + deadline/reason-now + one clear next step; reject drafts missing any leg.
- Automate follow-up sequences (email/WhatsApp/retargeting) with AI drafting, humans approving claims.
- Compute allowable acquisition cost before spending; let the math set the bid and the kill threshold.
- Use AI to localise one proven message per niche instead of one generic message for everyone.

**Concrete example:** A local professional firm replacing a generic brand ad with a niche-specific offer, a deadline, a tracked phone number and a three-step follow-up sequence is the Kennedy pattern: same budget, measurable appointments instead of vague awareness.

**Used in repo skill:** `paid-media-ops`, `campaign-analysis`, `outreach-gtm`, `sales-closing-legends`, `marketing-plan`.

**Sources**
- https://marketing.mba/resources/dan-kennedy
- https://willnapolini.com/posts/the-ultimate-sales-letter-by-dan-s-kennedy/
- https://www.jeremymac.com/blogs/news/10-best-advertising-books-every-marketer-should-read-in-2025

---

## 8. Alex Hormozi (born 1989)

**Who:** American entrepreneur and author of *$100M Offers* (2021) and *$100M Leads*; founder of
Acquisition.com. Known for offer construction and value-based pricing.

**Core principles**
- Market first, offer second, persuasion third: a great offer to a starving market needs little convincing.
- Value equation: value rises with dream outcome and perceived likelihood, and falls with time delay and effort/sacrifice.
- Build the offer by listing every obstacle between buyer and outcome, then turning each into a solution component.
- Make the offer incomparable: a stacked, named bundle cannot be price-compared with a commodity.
- Enhancers (scarcity, urgency, bonuses, guarantees) multiply a strong core; they cannot save a weak one.
- Charge premium prices: higher price can raise perceived value, commitment and margin to serve well.
- Name the offer for the avatar and outcome so the right buyer self-identifies instantly.
- Give value publicly at a high give-to-ask ratio; goodwill compounds into inbound demand.

**Actionable rules today (AI era)**
- Use AI to brainstorm the obstacle list (50+ frictions), then design solutions; this is where AI breadth genuinely helps.
- Score each offer component against the four value variables before writing any ad copy.
- Let AI draft the stack presentation, but verify every promised component is deliverable at the price.
- Test price up, not only down: AI-generated variants should include a premium anchor version.
- Turn free content into the top of funnel and reserve the ask for warm audiences; measure give-to-ask ratio.

**Concrete example:** A gym offer reframed from "membership" to a named outcome programme with coaching, meal plan, accountability and a results guarantee is incomparable to a cheap monthly pass — same building, different value equation.

**Used in repo skill:** `offer-architecture`, `sales-closing-legends`, `marketing-plan`, `lead-research`.

**Sources**
- https://www.acquisition.com/training/offers4
- https://www.acquisition.com/training/leads6
- https://www.someintern.com/guides/offer

---

## 9. Gary Vaynerchuk / Gary Vee (born 1975)

**Who:** Belarusian-American entrepreneur; built Wine Library's online business, founded VaynerMedia;
author of *Jab, Jab, Jab, Right Hook* (2013) and *Crush It!* (2009).

**Core principles**
- Give repeatedly before asking: jabs (useful/entertaining content) earn the right hook (the ask).
- Context over content: the same idea must be remade natively for each platform's language and format.
- Attention is the asset; find where it is underpriced and move before the crowd bids it up.
- Be the entertainment or the utility in the feed, or be ignored — there is no neutral.
- Volume plus feedback: publish a lot, read the market's response, double down on what works.
- Document rather than create: real process content beats polished fakery for trust.
- Culture-jacking only works when authentic and fast; forced trend-chasing damages the brand.
- Patience at the macro level, speed at the micro level: years for the brand, hours for the post.

**Actionable rules today (AI era)**
- Use AI to repurpose one core idea into native variants per platform (hook, length, captions, format), never cross-post identical files.
- Mine comments and search queries with AI to find the questions your jabs should answer this week.
- Ship many small tests cheaply with AI production, but keep a human face/voice where trust is the product.
- Track which jab formats earn saves/shares (intent signals), not just views, and feed winners back as templates.
- Protect the give-to-ask ratio in the content calendar; AI makes asking cheap, which makes restraint valuable.

**Concrete example:** Wine Library TV — daily, unpolished wine-education videos — built an audience that later bought wine at scale: years of jabs, native to early YouTube, before the right hooks.

**Used in repo skill:** `media-and-attention`, `publishing-distribution`, `shortform-clipping`, `social-listening`.

**Sources**
- https://www.acquisition.com/training/leads6
- https://brandingdeepdive.com/blog/what-is-value
- https://www.someintern.com/guides/offer

---

## 10. Rory Sutherland (born 1965)

**Who:** British advertising executive, vice-chairman of Ogilvy UK and founder of its behavioural-science
practice (2012); author of *Alchemy* (2019).

**Core principles**
- Psycho-logic: people decide by psychological logic, not spreadsheet logic; solve for behaviour, not just truth.
- Reframe before you rebuild: changing perception is often cheaper and faster than changing the product.
- Costly signals create trust: effort, expense or inconvenience can prove commitment better than claims.
- Ritual, context and presentation are part of the product, not wrapping around it.
- The opposite of a good idea can also be a good idea; in psychology, contradictory solutions can both work.
- Reduce anxiety and uncertainty; much of what buyers pay for is reassurance.
- Beware the doorman fallacy: defining a role or feature by its narrow function misses its real value.
- Test counterintuitive, low-cost changes that rational planning would never approve.

**Actionable rules today (AI era)**
- Ask AI for ten reframes of the same offer (status, safety, identity, ritual, scarcity of attention) and test the strangest plausible ones.
- Add reassurance elements AI copy usually omits: named human, response-time promise, what-happens-next steps.
- Use AI to simulate objections and anxieties per segment, then design signals that answer them.
- Prefer cheap perception tests (name, framing, order, default) before expensive product changes.
- Keep one deliberately irrational variant in every test batch; the data, not the meeting, decides.

**Concrete example:** The famous transport illustration: making a journey feel shorter with information, comfort and certainty can beat spending vastly more to make it actually faster — perceived time and anxiety are the real product.

**Used in repo skill:** `customer-psychology-desire`, `offer-architecture`, `cro-ab-testing`, `visual-direction`.

**Sources**
- https://www.someintern.com/guides/offer
- https://www.acquisition.com/training/offers4
- https://brandingdeepdive.com/blog/what-is-value

---

## How the ten combine (one pipeline)

1. **Halbert / Hormozi** — pick a hungry market and build an incomparable offer.
2. **Reeves / Ogilvy** — reduce it to one ownable promise backed by a researched fact.
3. **Bernbach / Sutherland** — express it differently, with a human truth and a reframe.
4. **Sugarman** — sequence it as a slide with no friction.
5. **Gary Vee** — distribute natively, jabs before hooks.
6. **Hopkins / Kennedy** — track every response, follow up, kill losers, scale winners.
