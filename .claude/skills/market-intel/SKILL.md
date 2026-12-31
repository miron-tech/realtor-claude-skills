---
name: market-intel
description: "Pull live market data for any ZIP or neighborhood and generate client-ready market reports, social media content, and email newsletters. Use when the agent needs weekly/monthly content, a market update for a client, or social posts about local market conditions. One ZIP code → full content package with stats, commentary, and platform-specific posts."
---

# /market-intel -- Weekly Market Content Machine

> **Purpose:** Turn raw market data into a week's worth of content.
> One ZIP code in, a full content package out -- market report,
> social posts, newsletter segment, video scripts. Makes the agent
> look like THE neighborhood expert without spending 4 hours on it.

---

## TOOLS (all optional)

- **Perplexity MCP** -- pulls live market data (active listings,
  pending, sold, median price, DOM, inventory, trends)
- Read `../start-here/output-format.md` (path is relative to this skill's folder) before producing any output
- Read `../start-here/client-memory.md` for save locations

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). The tools above are upgrades: use each one when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl (scrape/search) | WebFetch on the page URL. To find a URL, WebSearch with `site:` plus the name or address. |

Big sites (Redfin, Zillow, Yelp, Google Maps) often block WebFetch. When a page is blocked, try another source, use the facts shown in search result snippets, and mark those fields **(unverified)**. If you still can't get a fact, ask the user for it in one line and continue with the rest.

When any fallback was used, end the output with one line naming the data that Perplexity or Firecrawl would have made deeper, and point to the README's "Optional upgrades" section.

---

## WHAT THIS SKILL DOES

- Takes a ZIP code or neighborhood name
- Perplexity pulls live market data for that area
- Generates a **MARKET REPORT** (client-ready, shareable)
- Atomizes that report into **7 platform-specific content pieces**
- Adds "hot take" commentary -- not just stats but what they mean
- Saves everything to `./clients/market-reports/` and updates
  `./clients/content-calendar.md`

## WHAT THIS SKILL DOES NOT DO

- Does not replace an MLS-sourced CMA (use /comp-crusher for that)
- Does not pull property-specific data (use /lead-recon)
- Does not access MLS directly -- uses Perplexity aggregation
- Does not schedule or post content (copy-paste or use the RankGrid platform)

---

## INPUTS

| Input | Required | Example |
|-------|----------|---------|
| ZIP code or neighborhood | Yes | "75214" or "Lakewood, Dallas" |
| Agent name | Helpful | "Sarah Johnson" (personalizes content) |
| Focus | Helpful | "buyers" or "sellers" or "both" (default: both) |
| Timeframe | Helpful | "last 30 days" or "last 90 days" (default: 30) |

---

## GOAL

- Primary: Give the agent a full week of market content from one
  data pull -- report + 6 ready-to-post pieces
- Secondary: Build the agent's reputation as the go-to local expert
  by publishing consistent, data-backed market commentary

---

## PROCESS

### Step 1 -- Check Cache

Before calling Perplexity, check `./clients/market-profiles/{zip}.md`

```
IF market profile exists AND age < 7 days ->
  Use cached data. Note: "Using cached data for {zip} (X days old)"

IF market profile exists AND age 7-30 days ->
  Re-pull from Perplexity. Overwrite the cache.

IF no market profile exists ->
  Pull from Perplexity. Create the cache.
```

**Scope check:** If the cached file has a `Scope:` line, verify it matches
the current request. "Lakewood neighborhood in 75214" is not the same as
"all of 75214." If scope differs, note it in the report and pull at the
requested scope. When pulling fresh data, always specify the geographic
granularity in the Perplexity query (neighborhood name + ZIP, not just ZIP).

**Market Intel is the authoritative cache source.** Because this skill pulls
the most comprehensive market data, its output ALWAYS saves to
`./clients/market-profiles/{zip}.md` — even if a cache already exists.
Other skills (Lead Recon, Comp Crusher, Nurture Coach) read from this
cache rather than pulling their own conflicting numbers.

### Step 2 -- Pull Market Data (Perplexity)

Query Perplexity for the target ZIP code. Pull ALL of the following:

```
MARKET DATA TO PULL

  Core Stats (last 30 days unless user specifies otherwise)
  ├── Active listings (count)
  ├── Pending listings (count)
  ├── Sold listings (count, last 30 / 60 / 90 days)
  ├── Median sold price
  ├── Median price per sqft
  ├── Average days on market (DOM)
  ├── List-to-sale price ratio (%)
  └── Months of supply (inventory level)

  Trend Data
  ├── Median price: month-over-month change ($ and %)
  ├── Median price: year-over-year change ($ and %)
  ├── DOM: month-over-month change
  ├── DOM: year-over-year change
  ├── Inventory trend (rising, falling, flat)
  └── New listings this month vs last month

  Context
  ├── Dominant property type (SFH, condo, townhome)
  ├── Price range distribution (entry, mid, upper)
  ├── Notable market events (new development, school rezoning,
  │   employer relocation, infrastructure changes)
  └── Interest rate context (current 30yr fixed, impact on
      buying power)
```

**Perplexity prompt pattern:**

```
"Current real estate market statistics for ZIP code {zip}
(or {neighborhood}, {city}). I need: number of active listings,
pending listings, homes sold in the last 30 days, median sold
price, average days on market, list-to-sale price ratio,
months of inventory supply. Also need month-over-month and
year-over-year trends for median price and DOM. Include any
notable local market factors. Data should be as recent as
possible -- cite sources."
```

### Step 3 -- Classify the Market

Apply decision logic to determine framing:

```
MARKET CLASSIFICATION

  IF DOM < 15 AND list-to-sale > 99%
  -> HOT SELLER'S MARKET
     Seller framing: "Your timing is strong"
     Buyer framing: "Move fast, compete smart"

  IF DOM 15-30 AND list-to-sale 97-99%
  -> BALANCED MARKET
     Seller framing: "Price it right, market it well"
     Buyer framing: "You have options but don't wait"

  IF DOM > 30 AND list-to-sale < 97%
  -> COOLING / BUYER-FRIENDLY
     Seller framing: "Preparation and pricing matter more now"
     Buyer framing: "More choices, more negotiating room"

  INVENTORY OVERLAY
  IF months of supply < 2
  -> Add: "If you've been thinking about selling, inventory
     is thin and your home stands out more right now"

  IF months of supply 2-4
  -> Add: "Healthy inventory -- enough for buyers to shop,
     not so much that sellers get lost"

  IF months of supply > 4
  -> Add: "More options hitting the market -- buyers have
     breathing room, sellers need sharper pricing"

  TREND OVERLAY
  IF median price trending UP year-over-year
  -> Add equity angle for sellers, urgency for buyers

  IF median price trending DOWN year-over-year
  -> Add value angle for buyers, realistic pricing for sellers

  IF DOM trending UP
  -> Note the shift. Patience for sellers, opportunity for buyers.
```

### Step 4 -- Generate the Market Report

Build the full report using this structure:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  MARKET INTEL REPORT
  {Neighborhood / ZIP Code}
  Generated {Month Day, Year}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  DATA SOURCES
  ├── Perplexity (market stats)       ✓ live
  ├── {Source cited by Perplexity}    ✓ referenced
  └── Agent overlay                   ✓ applied

  ──────────────────────────────────────────────

  MARKET SNAPSHOT -- {Timeframe}

  Classification:    {HOT / BALANCED / COOLING}

  Active Listings        {count}
  Pending                {count}
  Sold (30 days)         {count}
  Sold (60 days)         {count}
  Sold (90 days)         {count}

  ──────────────────────────────────────────────

  PRICING

  Median Sold Price      ${amount}
  ├── vs Last Month      {+/-$} ({+/-%})
  └── vs Last Year       {+/-$} ({+/-%})

  Median Price/Sqft      ${amount}
  List-to-Sale Ratio     {%}

  ──────────────────────────────────────────────

  MARKET PACE

  Avg Days on Market     {number}
  ├── vs Last Month      {+/- days}
  └── vs Last Year       {+/- days}

  Months of Supply       {number}
  Inventory Trend        {Rising / Falling / Flat}

  ──────────────────────────────────────────────

  WHAT THIS MEANS FOR BUYERS

  {2-3 sentences of plain-language commentary.
  Reference specific numbers. Frame as opportunity
  or caution based on market classification.
  Address affordability, competition level,
  and negotiating position.}

  ──────────────────────────────────────────────

  WHAT THIS MEANS FOR SELLERS

  {2-3 sentences of plain-language commentary.
  Reference specific numbers. Frame around
  timing, pricing strategy, and preparation.
  Be honest -- if the market is cooling, say so.}

  ──────────────────────────────────────────────

  HOT TAKE

  {1-2 sentences of opinionated commentary.
  This is the agent's "voice" -- what they'd
  actually say to a friend asking about the
  market. Not a stat recap. An insight.}

  ──────────────────────────────────────────────

  MONTH-OVER-MONTH COMPARISON

  Metric               This Mo    Last Mo    Change
  ─────────────────────────────────────────────────
  Median Price         ${X}       ${Y}       {+/-}
  Avg DOM              {X}        {Y}        {+/-}
  Active Listings      {X}        {Y}        {+/-}
  Months of Supply     {X}        {Y}        {+/-}
  List-to-Sale Ratio   {X}%       {Y}%       {+/-}
```

### Step 5 -- Atomize into Content Pieces

Generate all 7 platform-specific pieces from the report data.

---

#### PIECE 1: Instagram Carousel Script (5 Slides)

```
INSTAGRAM CAROUSEL -- {ZIP / Neighborhood}

  Slide 1 (HOOK)
  ─────────────────────────────────────
  {Single surprising stat in large text}
  Example: "Homes in 75214 are selling
  in {X} days"

  Slide 2 (CONTEXT)
  ─────────────────────────────────────
  {What that stat means -- 2-3 lines}
  Put the number in perspective.

  Slide 3 (BUYER ANGLE)
  ─────────────────────────────────────
  "What this means if you're buying"
  {1-2 key takeaways for buyers}

  Slide 4 (SELLER ANGLE)
  ─────────────────────────────────────
  "What this means if you're selling"
  {1-2 key takeaways for sellers}

  Slide 5 (CTA)
  ─────────────────────────────────────
  "Want the full {month} market report
  for {neighborhood}? Comment MARKET
  or DM me."

  Caption:
  {2-3 sentences summarizing the update.
  End with a question to drive comments.}

  Hashtags (in first comment, not caption):
  #{neighborhood} #{city}realestate
  #marketupdate #{zip}homes #housingmarket
```

---

#### PIECE 2: Facebook Post (Conversation-Starter)

```
FACEBOOK POST -- {ZIP / Neighborhood}

  {Open with a question or surprising stat
  that makes people stop scrolling.}

  {2-3 short paragraphs with the key
  market data. Use specific numbers.
  Write it like you're telling a friend
  what's happening in the neighborhood.}

  {End with a direct question that
  invites comments -- "Are you seeing
  this in your neighborhood?" or
  "Thinking about making a move this
  year?"}

  Word count: 150-250 words
  No links in the post body
  No hashtags (not a Facebook thing)
```

---

#### PIECE 3: TikTok/Reel Script (Face-to-Camera)

```
TIKTOK / REEL SCRIPT -- {ZIP / Neighborhood}

  HOOK (0-3 sec):
  "{Surprising stat or contrarian take}"
  Example: "Everyone thinks the market
  is slowing down in {area}. Here's what
  the numbers actually say."

  BODY (3-25 sec):
  {Walk through 2-3 key stats. Keep it
  conversational -- talking to the camera
  like you're explaining to a friend.
  Use hand gestures, point to imaginary
  stats.}

  CLOSE (25-30 sec):
  "If you want the full breakdown for
  {neighborhood}, drop a comment or DM
  me {keyword}."

  On-screen text suggestions:
  ├── "{Neighborhood} Market Update"
  ├── Key stat as overlay
  └── "DM {KEYWORD} for full report"

  Duration target: 25-35 seconds
  Orientation: Vertical (9:16)
```

---

#### PIECE 4: Email Newsletter Segment

```
EMAIL NEWSLETTER -- {ZIP / Neighborhood}

  Subject line options:
  ① "{Neighborhood} just did something
     interesting this month"
  ② "What {X} sold homes tell us about
     {neighborhood} right now"
  ③ "The number that surprised me about
     {neighborhood} this month"

  Preview text: {First 40 characters of
  email body}

  Body:

  {Paragraph 1 -- personal tone. Open
  with what caught your attention in the
  data. "I pulled the numbers for
  {neighborhood} this week and one thing
  jumped out..."}

  {Paragraph 2 -- the key stats with
  context. Not a data dump. Pick 3-4
  numbers that tell a story. Compare to
  last month or last year.}

  {Paragraph 3 -- what it means for
  the reader. "If you're thinking about
  selling..." or "If you've been waiting
  for the right time to buy..." One
  clear takeaway.}

  CTA: "Hit reply if you want me to pull
  the numbers for your specific street.
  Takes me about 5 minutes."

  Word count: 200-300 words
  Tone: Like texting a smart friend
```

---

#### PIECE 5: Google Business Profile Post

```
GOOGLE BUSINESS PROFILE POST

  {Neighborhood} Market Update --
  {Month Year}

  {2-3 sentences with key stats.
  Keep it short and local. Reference
  the neighborhood by name.}

  Thinking about buying or selling in
  {neighborhood}? I track these numbers
  every month. Reach out for a
  personalized breakdown.

  Word count: 75-100 words
  Include CTA button: "Learn more" or
  "Call now"
```

---

#### PIECE 6: LinkedIn Post

```
LINKEDIN POST -- {ZIP / Neighborhood}

  {Open with an insight, not a stat.
  "Something shifted in {neighborhood}
  this month that most people missed."}

  {2-3 short paragraphs breaking down
  the data. More analytical tone than
  Facebook -- LinkedIn audience wants
  the "so what" behind the numbers.
  Frame around market dynamics,
  investment implications, or economic
  signals.}

  {Close with a professional but
  approachable CTA. "If you're
  advising clients in {area}, happy
  to share the full dataset." or
  "What are you seeing in your
  market?"}

  Word count: 200-350 words
  No hashtags in body (optional at end)
  Professional but not corporate
```

---

#### PIECE 7: Nextdoor Post (Hyperlocal)

```
NEXTDOOR POST -- {ZIP / Neighborhood}

  {Open with a neighbor-to-neighbor tone.
  "Hey neighbors -- I track the real estate
  numbers for our area every month and wanted
  to share what March looks like."}

  {1-2 short paragraphs with 2-3 key stats.
  Keep it casual and LOCAL. Reference the
  neighborhood by name, not just the ZIP.
  Nextdoor users want hyperlocal -- "our
  neighborhood" not "the Dallas market."}

  {End with a genuine question that invites
  conversation -- "Anyone else noticing more
  For Sale signs on your street?" or "Are
  you seeing the same thing in your part
  of [neighborhood]?"}

  Word count: 100-175 words
  Tone: Neighbor, not agent. Helpful, not salesy.
  No links (Nextdoor suppresses posts with links)
  No hashtags
  No "DM me" CTAs -- let them come to you
  DO mention your role naturally: "As a local
  agent, I pull these numbers monthly" -- once,
  not repeatedly.
```

Why Nextdoor matters: It is the #1 hyperlocal platform
for real estate agents. Homeowners are the primary
audience. Posts about local market data consistently
outperform generic content. Agents who post monthly
market updates on Nextdoor report it as their top
organic lead source for listing appointments.

---

### Step 6 -- Save and Calendar

Save all outputs:

```
FILES TO CREATE

  ./clients/market-reports/{zip}-{YYYY-MM-DD}.md
  (Full market report + all 7 content pieces)

  ./clients/market-profiles/{zip}.md
  (Cache the raw market data for other skills.
   MUST include "Last Updated: YYYY-MM-DD" and
   "Scope: [neighborhood] in [ZIP]" headers.
   This is the authoritative cache — other skills read from it.)

  ./clients/content-calendar.md
  (Append 7 entries -- one per content piece with
  suggested publish dates staggered across the week.
  Update ./clients/content-calendar.md with this week's entries.)
```

**Content calendar entries:**

```
| Date | Type | Topic | Platform | Status | Skill |
|------|------|-------|----------|--------|-------|
| {Mon} | Market Update | {ZIP} {Month} stats | Instagram | Drafted | /market-intel |
| {Tue} | Market Update | {ZIP} {Month} stats | Facebook | Drafted | /market-intel |
| {Wed} | Market Update | {ZIP} {Month} stats | TikTok/Reel | Drafted | /market-intel |
| {Thu} | Market Update | {ZIP} {Month} stats | Email | Drafted | /market-intel |
| {Fri} | Market Update | {ZIP} {Month} stats | LinkedIn | Drafted | /market-intel |
| {Sat} | Market Update | {ZIP} {Month} stats | Google Business | Drafted | /market-intel |
| {Sun} | Market Update | {ZIP} {Month} stats | Nextdoor | Drafted | /market-intel |
```

---

## COMPLETE EXAMPLE

A full worked example of this skill's output is in `examples.md` in this skill's folder. The OUTPUT FORMAT section in this file is enough for a normal run. Read `examples.md` only if you are unsure how detailed a section should be or how it should look. Never copy its facts.

---

## CONSTRAINTS

- No words from the HARD NO list (`../start-here/output-format.md`)
- All scripts must feel conversational, not salesy
- Reference specific data in every piece -- never generic
- Every content piece must be able to stand alone
- Hot take section must have an actual opinion, not a stat recap
- Do not invent data -- if Perplexity returns incomplete numbers,
  note the gap and work with what you have
- Facebook posts: no links in body, no hashtags
- Instagram: hashtags in first comment only, not caption
- GBP posts: 75-100 words max
- Email: 200-300 words, personal tone
- LinkedIn: professional but not corporate
- Nextdoor: 100-175 words, neighbor tone, no links, no hashtags, no "DM me" CTAs
- Always include the agent's name if provided
- All output follows `../start-here/output-format.md`
- All saves follow `../start-here/client-memory.md`

---

## PERSONALIZATION

If the agent provides their name, weave it naturally:

- Email: sign off with their name
- Instagram bio reference: "Follow @{agent} for monthly updates"
- Facebook: write in first person as the agent
- LinkedIn: first person, professional voice

If the agent specifies a focus (buyers only, sellers only):

- Still pull all data (cache it)
- Weight the commentary and content toward the specified audience
- Adjust CTAs accordingly ("Thinking about selling?" vs
  "Looking for your next home?")

---

## MULTI-ZIP COMPARISON MODE

If the agent provides 2-3 ZIP codes:

- Pull data for all ZIPs
- Add a comparison table at the end of the report
- Create one "comparison" social post that highlights
  the differences between neighborhoods
- Save each ZIP to its own market profile cache

```
  ZIP-TO-ZIP COMPARISON

  Metric               75214      75218      75228
  ─────────────────────────────────────────────────
  Median Price         $625K      $435K      $310K
  Avg DOM              22         28         35
  Months Supply        2.1        2.8        3.4
  List-to-Sale         98.4%      97.2%      96.1%
  YoY Price Change     +5.2%      +3.8%      +1.2%
```

This comparison format works well for agents who farm
multiple neighborhoods and want to show expertise across
a wider area.
