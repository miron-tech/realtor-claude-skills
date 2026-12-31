---
name: neighborhood-dominator
description: "Build a complete neighborhood domination strategy — area guide lead magnet, 12-month content calendar, SEO content package, Google Business Profile strategy, and social media kit. Use when an agent wants to own a specific ZIP code or neighborhood and become THE local expert. Pulls live data via Perplexity and Firecrawl."
---

# Neighborhood Dominator Skill

> **Purpose:** Transform an agent from "I sell houses" to "I AM the [Neighborhood] expert." This is the long-term positioning play that makes sellers come to the agent instead of the agent chasing them. When someone in this ZIP thinks about real estate, they think of you.

---

## TOOLS (all optional)
- **Perplexity MCP** — neighborhood data, school ratings, market stats, local businesses, commute times
- **Firecrawl MCP** — scraping local business directories, school data, development news

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). The tools above are upgrades: use each one when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl (scrape/search) | WebFetch on the page URL. To find a URL, WebSearch with `site:` plus the name or address. |

Big sites (Redfin, Zillow, Yelp, Google Maps) often block WebFetch. When a page is blocked, try another source, use the facts shown in search result snippets, and mark those fields **(unverified)**. If you still can't get a fact, ask the user for it in one line and continue with the rest.

When any fallback was used, end the output with one line naming the data that Perplexity or Firecrawl would have made deeper, and point to the README's "Optional upgrades" section.

---

## WHAT THIS SKILL DOES

Takes one ZIP code or neighborhood name and builds the complete
local expert package — content, SEO, social, and lead generation
materials that position the agent as the go-to authority.

### 1. Neighborhood Guide (Lead Magnet)
Gated download that gives relocators and buyers real insider
knowledge — not the generic "near great schools and shopping"
that every agent writes.

### 2. 12-Month Content Calendar
Week-by-week content plan covering market updates, local business
spotlights, seasonal events, and community coverage.

### 3. SEO Content Package (6 Pages)
Search-optimized pages targeting the exact queries buyers type
when researching an area.

### 4. Google Business Profile Strategy
8 weeks of GBP posts + Q&A content + photo and review strategy.

### 5. Social Domination Kit
Reel scripts, carousel outlines, weekly post series, and
graphic prompts — all neighborhood-branded.

## WHAT THIS SKILL DOES NOT DO

- Does not create individual listing marketing (that's /listing-arsenal)
- Does not pull comps for a specific property (that's /comp-crusher)
- Does not replace a full lead magnet funnel (that's the lead-magnet skill)
- Does not post content to platforms
- Does not build the actual PDF (chain to the pdf skill for that)
- Does not guarantee SEO rankings — it provides the content foundation

---

## INPUTS NEEDED

| Input | Required | Example |
|-------|----------|---------|
| ZIP code or neighborhood | Yes | "75214" or "Lakewood, Dallas" |
| Agent name | Helpful | "Sarah Johnson" |
| Agent website | Helpful | "sarahjohnsonrealty.com" |
| Target buyer profile | Helpful | "Young families" or "Professionals" |
| Agent specialties | Helpful | "Luxury" or "First-time buyers" or "Investment" |
| Specific neighborhoods within ZIP | Helpful | "Focus on Lakewood proper, not Lower Greenville" |

> **Minimum viable input:** Just the ZIP code or neighborhood name. Everything else sharpens the output.

---

## GOAL

- Primary: Position the agent as THE recognized expert in this neighborhood
- Secondary: Generate a steady stream of inbound seller and buyer leads from the area
- Tertiary: Build a content library that compounds over time and ranks in search

---

## 1. NEIGHBORHOOD GUIDE (Lead Magnet)

This is the centerpiece. A downloadable guide that answers every
question a buyer, relocator, or curious homeowner has about the area.

**Output:** Structured content ready for PDF creation via the pdf skill.

### Guide Structure

**Cover page:**
- "The [Neighborhood] Guide — Everything You Need to Know About Living in [Area]"
- Agent name, photo placeholder, contact info
- Year + "Edition"

**Section 1: Area Overview + Vibe**
Not generic. Capture the actual character of the place.
- Who lives here (young families, professionals, retirees, mix)
- The feel when you drive through (tree-lined, walkable, suburban, urban)
- What makes it different from the next neighborhood over
- The one thing residents say they love most
- The honest trade-off (every neighborhood has one)

**Section 2: Schools**
- Elementary schools with ratings (GreatSchools or Niche)
- Middle schools with ratings
- High schools with ratings
- Private/charter options in the area
- What parents actually say (not just the numbers)

**Section 3: Restaurants, Shopping, Entertainment**
Specific places. Names, not categories.
- Top 10 restaurants locals go to (not tourist spots)
- Grocery options and distances
- Coffee shops and workspaces
- Bars and nightlife (if applicable to the demographic)
- Shopping — where people actually shop
- Entertainment — theaters, venues, activities

**Section 4: Parks and Outdoor**
- Major parks with features (trails, playgrounds, dog parks, sports)
- Trails and walking paths
- Lakes, pools, recreation centers
- Weekend activities locals actually do

**Section 5: Commute Times**
Specific employers and specific drive times.
- Downtown: [X] min
- Major employer district 1: [X] min
- Major employer district 2: [X] min
- Airport: [X] min
- Public transit options (if any)

**Section 6: Market Snapshot**
- Median home price
- Price range (low end to high end)
- Average days on market
- Year-over-year price trend
- Inventory level (months of supply)
- Typical home types (ranch, two-story, townhome, condo)

**Section 7: Best Streets + Micro-Neighborhoods**
The insider knowledge that shows the agent actually knows the area.
- Named pockets within the ZIP (e.g., "the streets east of the lake" vs "west of Greenville Ave")
- What's different about each micro-area
- Price variations by pocket
- Which streets are most desirable and why

**Section 8: New Development + What's Coming**
- Construction projects in progress
- Zoning changes or proposals
- Planned retail or commercial development
- Infrastructure projects (roads, transit, utilities)
- How these changes affect home values

**Section 9: Cost of Living Comparison**
- Property tax rates vs neighboring areas
- Utility costs (average monthly)
- Insurance estimates
- HOA prevalence and typical costs
- Comparison to 2-3 nearby neighborhoods/ZIP codes

**Section 10: Agent CTA**
- "Thinking about [Neighborhood]? Let's talk."
- Agent contact info
- CMA offer: "Already own here? Find out what your home is worth."
- Link to agent website with UTM tracking

### MCP Usage for Neighborhood Guide

**Perplexity calls (fire in parallel):**

```
Call 1 — Area Profile:
"Detailed neighborhood profile for [neighborhood/ZIP] in [city, state].
Include: who lives there (demographics), neighborhood character and feel,
what makes it unique vs surrounding areas, walkability, typical home styles,
price range, and any notable history."
search_context_size: "high"

Call 2 — Schools:
"All public and notable private schools serving [ZIP/neighborhood] in
[city, state]. Include school name, type (elementary/middle/high),
GreatSchools or Niche rating, enrollment size, and any notable programs
or distinctions."
search_context_size: "high"

Call 3 — Local Businesses + Dining:
"Top restaurants, coffee shops, grocery stores, and local businesses
in [neighborhood/ZIP] [city, state]. Focus on places locals actually
frequent, not tourist spots. Include names, cuisine type, and any
standout details."
search_context_size: "high"

Call 4 — Market Data:
"Current real estate market data for [ZIP] [city, state]:
median home price, average days on market, year-over-year price change,
months of supply, sale-to-list ratio, price per square foot, and
number of homes sold in the last 90 days."
search_context_size: "high"

Call 5 — Commute + Development:
"Commute times from [neighborhood/ZIP] to downtown [city], major
employment centers, and the airport. Also: any new construction,
planned developments, zoning changes, or infrastructure projects
in or near [neighborhood/ZIP]."
search_context_size: "high"
```

**Firecrawl (if needed for specific data):**

```
firecrawl_search:
  query: "[neighborhood] [city] new development construction 2026"
  limit: 5

firecrawl_scrape:
  url: "[local news or development site URL]"
  formats: ["markdown"]
  proxy: "stealth"
  waitFor: 5000
```

---

## 2. 12-MONTH CONTENT CALENDAR

Each month gets 4-5 content pieces planned. The calendar runs on
a weekly cadence with rotating content types.

### Monthly Content Types

**Week 1 — Market Update**
Monthly stats for the neighborhood. Median price, sales volume,
DOM, inventory, and one insight or trend.

**Week 2 — Local Business Spotlight**
Feature a specific restaurant, shop, or business. Interview-style
if possible. Always tag the business.

**Week 3 — Seasonal / Community Content**
Content tied to what's happening that month — events, weather,
holidays, school calendar, outdoor activities.

**Week 4 — "Best Of" or Educational**
Listicle or guide content. "Best brunch spots," "Best dog parks,"
"What to know about property taxes in [ZIP]."

**Week 5 (months with 5 weeks) — Wildcard**
New restaurant opening, historical fact, "then vs now" comparison,
resident spotlight, or market prediction.

### Seasonal Content Anchors

```
  MONTHLY CONTENT ANCHORS

  Jan    New Year market predictions, "What's ahead for [area]"
  Feb    Valentine's date night guide (local restaurants)
  Mar    Spring market kickoff, yard/garden prep local tips
  Apr    School enrollment deadlines, spring events calendar
  May    Memorial Day events, summer activity preview
  Jun    Summer market update, pool/outdoor living content
  Jul    4th of July events, mid-year market check-in
  Aug    Back-to-school guide, fall market preview
  Sep    Fall market push, neighborhood festivals/events
  Oct    Halloween events, "best streets for trick-or-treating"
  Nov    Thanksgiving local dining, year-end market outlook
  Dec    Holiday events, annual market recap + year-ahead preview
```

### Perplexity Calls for Calendar Content

For each month, pull upcoming local events and seasonal context:

```
perplexity_ask: "What local events, festivals, community activities,
and seasonal happenings are planned for [neighborhood/ZIP] [city]
in [month] [year]? Include dates, locations, and any recurring
annual events."
search_context_size: "medium"
```

---

## 3. SEO CONTENT PACKAGE (6 Pages)

Six search-optimized pages targeting the queries buyers actually type
when researching a neighborhood.

### Page 1: "[Neighborhood] Real Estate Guide" (Pillar Page)

```
Target keyword:   [neighborhood] real estate
Secondary:        [neighborhood] homes, [neighborhood] real estate
                  market, living in [neighborhood]
Meta title:       [Neighborhood] Real Estate Guide | [Agent Name]
                  (under 70 chars)
Meta description: Everything you need to know about [neighborhood]
                  real estate — market data, schools, and local
                  insights from a [neighborhood] specialist.
                  (under 155 chars)
Word count:       2,000+
Schema:           LocalBusiness + FAQPage

Structure:
  H1: [Neighborhood] Real Estate — Your Complete Guide
  H2: [Neighborhood] Market Overview
  H2: What Makes [Neighborhood] Different
  H2: Schools in [Neighborhood]
  H2: Things to Do in [Neighborhood]
  H2: [Neighborhood] Home Prices and Trends
  H2: Best Streets and Micro-Neighborhoods
  H2: Is [Neighborhood] Right for You?
  H2: FAQ
  CTA: Talk to a [Neighborhood] Specialist

Internal links:
  → Schools Guide (Page 2)
  → Homes for Sale (Page 3)
  → Moving Guide (Page 4)
  → Is It a Good Place to Live (Page 5)
  → Market Report (Page 6)
```

### Page 2: "[Neighborhood] Schools Guide"

```
Target keyword:   [neighborhood] schools
Secondary:        best schools in [neighborhood], [neighborhood]
                  school ratings, [neighborhood] school district
Meta title:       [Neighborhood] Schools Guide | Ratings + Info
                  (under 70 chars)
Meta description: School ratings, programs, and parent insights
                  for [neighborhood]. Elementary through high
                  school — everything families need to know.
                  (under 155 chars)
Word count:       1,200+
Schema:           FAQPage

Structure:
  H1: [Neighborhood] Schools — Ratings, Programs, and What
      Parents Say
  H2: Elementary Schools
    H3: [School Name] — [Rating]
    (repeat for each school)
  H2: Middle Schools
  H2: High Schools
  H2: Private and Charter Options
  H2: What Parents Love About [Neighborhood] Schools
  H2: FAQ
  CTA: Looking for a Home Near [School Name]?
```

### Page 3: "[Neighborhood] Homes for Sale"

```
Target keyword:   [neighborhood] homes for sale
Secondary:        houses for sale in [neighborhood], [neighborhood]
                  real estate listings, buy a home in [neighborhood]
Meta title:       [Neighborhood] Homes for Sale | [Agent Name]
                  (under 70 chars)
Meta description: Browse [neighborhood] homes for sale. Get
                  market data, new listings, and local expertise
                  from a [neighborhood] real estate specialist.
                  (under 155 chars)
Word count:       800+ (plus dynamic listing content)
Schema:           RealEstateAgent + ItemList

Structure:
  H1: [Neighborhood] Homes for Sale
  H2: Current Market Snapshot
  H2: What You Can Get at Different Price Points
  H2: New Listings This Week (agent updates manually)
  H2: [Neighborhood] Buyer Tips
  H2: Why Work with a [Neighborhood] Specialist
  CTA: Get New [Neighborhood] Listings Before They Hit Zillow
```

### Page 4: "Moving to [Neighborhood]"

```
Target keyword:   moving to [neighborhood]
Secondary:        relocating to [neighborhood], [neighborhood]
                  relocation guide, [city] relocation
Meta title:       Moving to [Neighborhood] | Relocation Guide
                  (under 70 chars)
Meta description: Relocating to [neighborhood]? Local commute
                  times, cost of living, schools, and neighborhood
                  tips from a [neighborhood] real estate agent.
                  (under 155 chars)
Word count:       1,500+
Schema:           FAQPage

Structure:
  H1: Moving to [Neighborhood] — What You Need to Know
  H2: What [Neighborhood] Is Like
  H2: Cost of Living
  H2: Commute Times from [Neighborhood]
  H2: Schools
  H2: Where to Eat, Shop, and Play
  H2: Home Prices and What to Expect
  H2: Pro Tips from a Local
  H2: FAQ
  CTA: Planning a Move to [Neighborhood]? Start Here
```

### Page 5: "Is [Neighborhood] a Good Place to Live?"

```
Target keyword:   is [neighborhood] a good place to live
Secondary:        [neighborhood] pros and cons, living in
                  [neighborhood] review, [neighborhood] neighborhood
                  guide
Meta title:       Is [Neighborhood] a Good Place to Live? | Honest Take
                  (under 70 chars)
Meta description: Honest pros and cons of living in [neighborhood].
                  Schools, commute, costs, and what residents
                  actually think — from a local agent.
                  (under 155 chars)
Word count:       1,200+
Schema:           FAQPage

Structure:
  H1: Is [Neighborhood] a Good Place to Live? An Honest Look
  H2: The Pros
  H2: The Cons (Every Neighborhood Has Them)
  H2: Who [Neighborhood] Is Best For
  H2: Who Should Look Elsewhere
  H2: What Residents Say
  H2: The Bottom Line
  H2: FAQ
  CTA: Want to See [Neighborhood] for Yourself?
```

### Page 6: "[Neighborhood] Market Report [Year]"

```
Target keyword:   [neighborhood] market report [year]
Secondary:        [neighborhood] home prices [year], [neighborhood]
                  real estate market [year], [ZIP] housing market
Meta title:       [Neighborhood] Market Report [Year] | [Agent Name]
                  (under 70 chars)
Meta description: [Neighborhood] real estate market data for [year].
                  Median prices, inventory, days on market, and
                  trends — updated monthly by a local specialist.
                  (under 155 chars)
Word count:       1,000+
Schema:           Article + FAQPage

Structure:
  H1: [Neighborhood] Real Estate Market Report — [Year]
  H2: Market Snapshot
  H2: Price Trends (with data table)
  H2: Inventory and Days on Market
  H2: What This Means for Buyers
  H2: What This Means for Sellers
  H2: Forecast
  H2: FAQ
  CTA: Get Monthly [Neighborhood] Market Updates

Internal links:
  → Real Estate Guide (Page 1)
  → Homes for Sale (Page 3)
```

### Internal Linking Strategy

Every page links to at least 2 other pages in the package:
```
  Page 1 (Pillar) ←→ Pages 2, 3, 4, 5, 6
  Page 2 (Schools) → Pages 1, 4
  Page 3 (Homes) → Pages 1, 6
  Page 4 (Moving) → Pages 1, 2, 5
  Page 5 (Good Place) → Pages 1, 2, 4
  Page 6 (Market) → Pages 1, 3
```

---

## 4. GOOGLE BUSINESS PROFILE STRATEGY

### 8 Weeks of GBP Posts (Pre-Written)

```
  GBP POST CALENDAR

  Week 1:  Market update for [neighborhood]
  Week 2:  Local restaurant spotlight
  Week 3:  Just listed / just sold in [neighborhood]
  Week 4:  Neighborhood photo + "Why I love [area]"
  Week 5:  School info or family activity
  Week 6:  Local business spotlight
  Week 7:  Market stat of the month
  Week 8:  Event or seasonal content
```

Each post: 150-300 words, includes a CTA, ends with
"[Agent Name] — [Neighborhood] Real Estate Specialist"

### Q&A Content (Pre-Seed These)

Common questions buyers ask about the area. Seed these on the
GBP listing as Q&A:

```
  Q: What are the best schools in [neighborhood]?
  A: [Specific schools + ratings]

  Q: How much do homes cost in [neighborhood]?
  A: [Current median + range]

  Q: Is [neighborhood] a good area for families?
  A: [Honest answer with specifics]

  Q: What's the commute from [neighborhood] to downtown?
  A: [Specific time + route]

  Q: Are there parks near [neighborhood]?
  A: [Named parks with features]

  Q: What's the crime like in [neighborhood]?
  A: [Honest, data-referenced answer]
```

### Photo Recommendations

```
  GBP PHOTO LIST

  ├── Streetscapes (tree-lined streets, curb appeal)
  ├── Parks and trails (with people if possible)
  ├── Local restaurants and shops (exterior)
  ├── School buildings
  ├── Community events (farmers market, 5K, etc.)
  ├── Seasonal shots (fall foliage, spring blooms)
  ├── Agent at a local landmark
  └── Neighborhood entrance signs or markers
```

### Review Generation Strategy

```
  REVIEW STRATEGY

  1. After every close in [ZIP], ask for a review
     that mentions the neighborhood by name.
     "Would you mind mentioning [neighborhood]
     in your review? It helps other [area] buyers
     find me."

  2. Target: 2-3 reviews per month that mention
     [neighborhood] by name.

  3. Respond to every review within 24 hours.
     Reference the neighborhood in responses.

  4. QR code on all open house materials linking
     directly to the Google review page.
```

---

## 5. SOCIAL DOMINATION KIT

### Reel / TikTok Script

**"5 Things You Didn't Know About [Neighborhood]"**

```
HOOK (first 2 seconds):
  [Standing in recognizable neighborhood location]
  "You think you know [Neighborhood]?"

THING 1 (5 sec):
  [Walking or driving through area]
  "[Surprising historical fact or little-known detail]"

THING 2 (5 sec):
  [At a specific local spot]
  "[Hidden gem — restaurant, park, shortcut, etc.]"

THING 3 (5 sec):
  [Near schools or family area]
  "[School or family fact that surprises people]"

THING 4 (5 sec):
  [At a development site or new business]
  "[What's coming or recently changed]"

THING 5 (5 sec):
  [Back to opening location]
  "[Market fact — price trend, demand, etc.]"

CTA (3 sec):
  "I'm [Agent Name] — I know [Neighborhood] better
  than anyone. DM me if you're thinking about buying
  or selling here."

Total: 30-45 seconds
```

### Instagram Carousel

**"Living in [Neighborhood] — What to Expect"**

```
  SLIDE 1 (Cover):
  "Living in [Neighborhood]"
  "What to Expect"
  [Neighborhood photo background]

  SLIDE 2 — The Vibe:
  "[One sentence describing the feel]"
  "[Who lives here]"
  "[What makes it different]"

  SLIDE 3 — The Numbers:
  "Median home price: [$X]"
  "Average days on market: [X]"
  "Schools rated: [X/10 average]"

  SLIDE 4 — The Lifestyle:
  "[Top 3 things to do]"
  "[Best restaurant]"
  "[Best outdoor activity]"

  SLIDE 5 — The CTA:
  "Thinking about [Neighborhood]?"
  "[Agent Name] | [Phone]"
  "DM me for a free area guide"
```

### Facebook Post Series — "Neighborhood Spotlight"

Weekly format, same structure every time for brand consistency:

```
  NEIGHBORHOOD SPOTLIGHT: [Specific topic]

  "[One paragraph — 3-4 sentences about the topic.
  Reference a specific place, person, or data point.
  Make it feel like a local telling a friend about
  the area.]"

  [One stat or fact to anchor it]

  "I'm [Agent Name] — I live and sell in [Neighborhood].
  Questions about the area? Drop them below."
```

Topics rotate: restaurants, parks, schools, market data,
new businesses, history, events, "best of" picks.

### Graphic Prompts

**Neighborhood-branded visual template:**
```
Neighborhood real estate branded image.
Text overlay:
  "[NEIGHBORHOOD] MARKET UPDATE"
  "Median Price: [$X]"
  "Avg Days on Market: [X]"
  "[Month] [Year]"
  "[Agent Name] | [Neighborhood] Specialist"
Background: Aerial or streetscape of [neighborhood].
Clean layout, modern sans-serif, white text on
semi-transparent dark overlay.
1080x1080 for Instagram.
```

**Local spotlight graphic:**
```
Local business spotlight image.
Text overlay:
  "LOCAL SPOTLIGHT"
  "[Business Name]"
  "[One-line description]"
  "[Neighborhood], [City]"
Background: Storefront or food photo style.
Same brand template as market update.
1080x1080 for Instagram.
```

---

## DECISION LOGIC

```
IF user provides ZIP or neighborhood only →
  Generate full package (all 5 sections)

IF user says "just the guide" →
  Generate Neighborhood Guide only

IF user says "SEO pages" →
  Generate SEO Content Package only

IF user says "content calendar" →
  Generate 12-Month Calendar only

IF user says "social kit" →
  Generate Social Domination Kit only

IF user says "GBP" or "Google Business" →
  Generate Google Business Profile strategy only

IF Perplexity MCP is connected →
  Pull live data for all sections

IF Perplexity MCP is NOT connected →
  Note data gaps, provide framework with
  placeholder brackets, recommend running
  with Perplexity for specific data

IF agent provides target buyer profile →
  Slant all content toward that demographic
```

---

## CONSTRAINTS

- [ ] All content must reference SPECIFIC local details — never "near great restaurants"
- [ ] Restaurant names, park names, school names, business names — always specific
- [ ] Follow `../start-here/output-format.md` (path is relative to this skill's folder) for all output formatting
- [ ] Save to ./clients/neighborhoods/{neighborhood-slug}/ per `../start-here/client-memory.md`
- [ ] No HARD NO words from brand voice
- [ ] SEO limits: page titles under 70 chars, meta descriptions under 155 chars
- [ ] UTM tracking on all links: [agent-website]/[page]?utm_source=[platform]&utm_medium=social&utm_content=neighborhood-[slug]
- [ ] SEO pages include schema markup suggestions
- [ ] Content calendar covers all 12 months with specific content ideas
- [ ] Guide structured for PDF creation (pass to pdf skill)
- [ ] Honest about trade-offs — every neighborhood has downsides, acknowledge them
- [ ] No "hidden gem" or "best-kept secret" — those phrases are overused and vague
- [ ] Market data must be sourced and dated

---

## COMPLETE EXAMPLE

A full worked example of this skill's output is in `examples.md` in this skill's folder. The OUTPUT FORMAT section in this file is enough for a normal run. Read `examples.md` only if you are unsure how detailed a section should be or how it should look. Never copy its facts.

---

## OUTPUT FORMAT

Follow `../start-here/output-format.md` for visual formatting. Every output includes:

1. **Header** — NEIGHBORHOOD DOMINATOR
2. **Data Sources** — what was pulled live vs estimated
3. **Neighborhood Guide** — full guide content structured for PDF
4. **Content Calendar** — 12 months of weekly content ideas
5. **SEO Pages** — 6 page outlines with keywords, meta tags, structure
6. **GBP Strategy** — 8 weeks of posts + Q&A + photo + review strategy
7. **Social Kit** — Reel scripts, carousels, post series, graphic prompts
8. **Files Saved** — all files written to ./clients/neighborhoods/
9. **What's Next** — next skill recommendations

This skill does NOT include a RankGrid callout. It is a strategy and
content skill, not an automation-eligible skill.

---

## CLIENT MEMORY

Save all neighborhood domination materials to
`./clients/neighborhoods/{neighborhood-slug}/`.

**Slug format:** `{neighborhood-name}-{city}-{zip}`
Example: `lakewood-dallas-75214`

**Files created:**
- `neighborhood-guide.md` — full guide content
- `content-calendar-12mo.md` — 12-month content plan
- `seo-pages/` — directory with 6 SEO page outlines
- `gbp-strategy.md` — GBP posts, Q&A, photo list, review strategy
- `social-kit.md` — Reel scripts, carousels, post series, graphic prompts

**Market profile cache** (write to `./clients/market-profiles/{zip}.md`):
All market data pulled for this ZIP gets cached here for other skills
to use. Include `Last Updated: YYYY-MM-DD` header.

**Content calendar** (append to `./clients/content-calendar.md`):
Add all 12 months of planned content to the master calendar.

---

## QUALITY CHECKLIST

Before delivering, verify:
- [ ] Every restaurant, park, school, and business is named specifically?
- [ ] No "near great restaurants" or "close to shopping" — always specific?
- [ ] Neighborhood guide captures the actual character (not generic suburbs copy)?
- [ ] Honest trade-offs included (taxes, school variability, maintenance)?
- [ ] SEO meta titles under 70 characters?
- [ ] SEO meta descriptions under 155 characters?
- [ ] All 6 SEO pages have target keywords, schema, and internal links?
- [ ] Content calendar covers all 12 months with specific topics?
- [ ] GBP posts are pre-written and ready to copy-paste?
- [ ] Social posts reference neighborhood-specific details?
- [ ] Market data is sourced and dated?
- [ ] UTM tracking on all links?
- [ ] No HARD NO words from brand voice?
- [ ] Files saved to ./clients/neighborhoods/{slug}/?
- [ ] Market profile cached to ./clients/market-profiles/{zip}.md?
- [ ] Guide structured for PDF creation (section headers, tables, clear flow)?

---

## KNOWN LIMITATIONS

| Limitation | Workaround |
|-----------|------------|
| Perplexity data may not be current month | Note source date. Market data is directional — within 1-2 months is useful. |
| School ratings change annually | Note source (GreatSchools/Niche) and date. Recommend annual update. |
| Local business info changes (restaurants open/close) | Note as "as of [date]" — recommend quarterly review of guide. |
| Cannot verify micro-neighborhood boundaries exactly | Use known landmarks and streets. Note that boundaries are approximate. |
| SEO pages are outlines, not finished content | Chain to /seo-content to write full pages from these outlines. |
| Guide content is text only — no photos | Agent supplies photos. Any AI image tool can generate neighborhood-style graphics from the prompts. |
| Cannot post to GBP or social platforms directly | All content is copy-paste ready with platform and date noted. |
| 12-month calendar is planned, not scheduled | Agent or CRM handles scheduling. Content ideas are specific enough to execute. |
