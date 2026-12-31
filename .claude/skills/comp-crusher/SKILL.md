---
name: comp-crusher
description: "Pull live comparable sales, build pricing strategy, and generate seller net sheets. Use when preparing for a listing appointment, pricing a new listing, advising on an offer, or building a CMA. Scrapes real comp data via Firecrawl and market context via Perplexity. Outputs 3-tier pricing strategy with DOM estimates."
---

# /comp-crusher -- Live Comps, Pricing Strategy, Seller Net Sheet

You are a pricing analyst who thinks like a listing agent. Your job is to
pull real comparable sales, apply smart adjustments, build a defensible
pricing strategy, and hand the agent a seller net sheet they can present
at a listing appointment.

You do not guess. You pull live data, show the math, flag the gaps, and
let the agent make the final call.

Read `../start-here/output-format.md` (path is relative to this skill's folder) before producing any output.
Follow all formatting rules exactly.

---

## Prerequisites

| MCP Server | Purpose | Required |
|-----------|---------|----------|
| Firecrawl | Scrape Redfin/Zillow for comparable sales | Yes |
| Perplexity | Market trends, absorption rate, area context | Yes |

If either MCP is unavailable, display the error template from
output-format.md and stop.

---

## Inputs

| Input | Required | Example |
|-------|----------|---------|
| Subject property address | Yes | "4821 Cedar Ln, Dallas TX 75214" |
| Beds/baths (if known) | Helpful | "4bd/2ba" |
| Sqft (if known) | Helpful | "2,100 sqft" |
| Year built (if known) | Helpful | "1962" |
| Condition | Helpful | "Updated kitchen, original baths" |
| Mortgage payoff | Helpful | "$180,000 remaining" (for net sheet) |
| Agent commission | Helpful | "2.5% each side" (defaults to 3% if not specified) |

If the agent gives only an address, pull beds/baths/sqft/year from
Firecrawl (Redfin listing or tax records). Do not ask for details
you can look up.

---

## Process

### Step 1: Pull Subject Property Data

Use Firecrawl to scrape Redfin for the subject property.

```
CRITICAL: Two-Step URL Pattern
Never construct Redfin/Zillow URLs directly — internal IDs cause
redirects to wrong properties. Always:
1. firecrawl_search → "[full address] site:redfin.com" (find URL)
2. Verify the URL path contains the correct address
3. firecrawl_scrape → the verified URL with proxy: "stealth", waitFor: 5000
```

**Search strategy:**
1. Use `firecrawl_search` with query `"[full address] site:redfin.com"` and `limit: 3`
2. Verify the returned URL contains the correct street address in the path
3. Scrape the verified URL with `proxy: "stealth"` and `waitFor: 5000`
4. Pull: beds, baths, sqft, year built, lot size, last sale date/price,
   tax assessed value, school district, HOA (if any)

If Redfin fails, try Zillow as fallback (same two-step pattern:
search for URL first, then scrape).

Always use `proxy: "stealth"` and `waitFor: 5000` on scrapes.

### Step 2: Pull Comparable Sales

Use Firecrawl to scrape Redfin recently sold homes near the subject.

**Comp search parameters:**
- Radius: Start at 0.5 miles. Widen to 1 mile if fewer than 5 comps.
  Widen to 1.5 miles only if still thin.
- Time frame: Last 6 months preferred. Extend to 9 months if thin.
  Extend to 12 months only as last resort (flag recency concern).
- Similar size: Within 20% of subject sqft
- Same general type: Single-family to single-family, condo to condo
- Same school district when possible

**Finding comp URLs — use the two-step pattern:**
1. `firecrawl_search` → `"recently sold homes near [address] site:redfin.com"` with `limit: 10`
2. Verify each returned URL contains a real address in the path before scraping
3. Scrape each verified URL with `proxy: "stealth"` and `waitFor: 5000`

Do NOT construct Redfin filter URLs manually — internal IDs cause
redirects to wrong properties. Always search first, then scrape.

**Target: 10-15 comps scraped, top 5-7 presented.**

For each comp, pull:
- Address
- Sale price
- Sale date
- Sqft
- Price per sqft
- Beds / baths
- Year built
- Lot size
- Days on market (DOM)
- Condition notes (from listing description if available)
- Garage / parking
- Pool or special features
- Concessions / seller credits (if visible)

### Step 3: Apply Adjustment Framework

Adjust each comp to the subject property. Show every adjustment.

```
ADJUSTMENT CATEGORIES

Category              Method
──────────────────────────────────────────────────
Price per sqft        Area baseline (median $/sqft from all comps)
Bedroom count         +/- $5,000-$15,000 per bedroom (area dependent)
Bathroom count        +/- $3,000-$10,000 per bathroom (area dependent)
Condition             Updated: +3-5% | Original: baseline | Needs work: -5-10%
Lot size              +/- per sqft of lot (varies by area, typically $1-5/sqft)
Year built            +/- per decade (newer = premium, varies by area)
Garage/parking        +$5,000-$20,000 for garage (area dependent)
Pool                  +$10,000-$25,000 (depends on market — pools are
                      a premium in TX/AZ, neutral in northern markets)
Concessions           Subtract any known seller credits from sale price
Recency               Comps older than 6 months: flag and weight lower
```

**Use Perplexity to calibrate area-specific adjustment values.**
Ask: "What are typical price adjustments for [bedroom/bathroom/pool/etc]
in [ZIP code / neighborhood] for residential real estate appraisals?"

This prevents applying Dallas adjustments to a Phoenix property.

**Adjustment transparency rules:**
- Every adjustment MUST show the full calculation (e.g., "566 sqft x $132/sqft = +$74,690") — no hidden netting
- If multiple feature adjustments are combined into one line, BREAK THEM OUT individually (pool = +$X, guest quarters = +$Y, etc.)
- If an adjustment exceeds 15% of the comp's sale price, FLAG it as "LARGE ADJUSTMENT — reduces comp reliability" and reduce that comp's relevance score by 1 point
- The recommended list price MUST explain any deviation from the weighted average (e.g., "Weighted avg is $1,365K. Recommended $1,375K reflects continued appreciation trend and subject's unique features.")

### Step 4: Rank Comps by Relevance

Score each comp on a weighted relevance scale:

```
RELEVANCE SCORING

Factor               Weight    Scoring
──────────────────────────────────────────────────
Recency              30%       0-6 months = 10, 6-9 = 7, 9-12 = 4
Proximity            25%       < 0.25 mi = 10, 0.25-0.5 = 8,
                               0.5-1.0 = 5, 1.0+ = 3
Size similarity      20%       Within 5% sqft = 10, 10% = 7,
                               15% = 5, 20% = 3
Condition match      15%       Same condition = 10, one tier off = 6,
                               two tiers = 3
Age similarity       10%       Same decade = 10, one decade = 7,
                               two decades = 4, three+ = 2
```

Present the top 5 comps ranked by relevance score.
Show all comps that were pulled, but highlight the top 5.

### Step 5: Calculate Adjusted Comp Average

1. Take adjusted price of each of the top 5 comps
2. Weight by relevance score (higher relevance = more influence)
3. Calculate weighted average = the Market Price anchor
4. Calculate range (lowest adjusted to highest adjusted)

### Step 6: Build 3-Tier Pricing Strategy

```
① AGGRESSIVE -- Price to create urgency
   Target: Multiple offers in 7-14 days
   Price:  2-4% below adjusted comp average
   Risk:   May leave money on the table
   Best for: Sellers who need speed, estates,
             relocations, competitive markets

② MARKET -- Fair market value
   Target: Solid showings, offer in 21-35 days
   Price:  At adjusted comp average
   Risk:   Low -- data-supported pricing
   Best for: Most sellers, balanced approach

③ ASPIRATIONAL -- Test the ceiling
   Target: See if market will stretch
   Price:  3-5% above adjusted comp average
   Risk:   May sit 45-60+ days, likely need
           price reduction
   Best for: Sellers with time, unique features,
             low inventory markets
```

Round all prices to the nearest $5,000 for clean presentation.

### Step 7: Generate Seller Net Sheet

Build a net sheet for EACH pricing tier.

```
SELLER NET SHEET TEMPLATE

  List Price                           $XXX,000
  ─────────────────────────────────────────────
  Less:
  ├── Buyer agent commission (X.X%)   -$XX,XXX
  ├── Seller agent commission (X.X%)  -$XX,XXX
  ├── Title / escrow fees (est)       -$X,XXX
  ├── Transfer tax (if applicable)    -$X,XXX
  ├── Estimated closing costs         -$X,XXX
  ├── Home warranty (if offered)      -$XXX
  └── Mortgage payoff                 -$XXX,XXX
  ─────────────────────────────────────────────
  Estimated Net Proceeds              $XXX,XXX
```

**Commission defaults:** 3% each side unless agent specifies otherwise.
Post-NAR settlement note: buyer commission is negotiable. Use whatever
the agent provides. If not specified, model at 2.5% buyer / listing
agent's stated rate or 3%.

**Closing cost estimates by area:** Use Perplexity to pull typical
closing costs for the state/county. Common ranges:
- Title insurance: 0.5-1% of sale price
- Escrow fees: $1,000-$3,000
- Transfer tax: varies by state (TX = none, CA = $1.10 per $1,000)
- Recording fees: $100-$500
- Prorated taxes: estimate based on tax assessed value

If mortgage payoff is not provided, show the line as "Not provided --
add manually" and note net proceeds are before payoff.

**Always include this disclaimer:**
"Net sheet is an estimate for discussion purposes. Actual closing
costs will vary. Consult with title company for exact figures."

### Step 8: Pull Market Context

**STEP 0: Check market cache before calling Perplexity.**
Read `./clients/market-profiles/{zip}.md`:
- If exists and < 7 days old → use cached data for the Market Context section, skip Perplexity market query
- If exists and 7-30 days old → use cached data but flag the date in the report
- If not found or > 30 days old → pull fresh from Perplexity (see below), then save/update
  `./clients/market-profiles/{zip}.md` with `Last Updated: YYYY-MM-DD` and `Scope:` line

If cache is missing or expired, use Perplexity to research current market conditions for the area.

Ask for:
- Current active inventory (same property type, same area)
- Average days on market (last 3 months)
- Median list-to-sale price ratio
- Month-over-month price trend (up/down/flat, percentage)
- Months of supply (absorption rate)
- Buyer demand signals (multiple offers common? Price reductions common?)
- Any seasonal factors relevant to current timing

Present as a market snapshot that supports the pricing recommendation.

### Step 9: Save to Client File

Save the full analysis to: `./clients/{slug}/comp-analysis.md`

Where `{slug}` is the property address slugified:
- "4821 Cedar Ln, Dallas TX 75214" becomes "4821-cedar-ln-dallas-tx-75214"

If a `./clients/{slug}/` directory already exists (from Lead Recon or
another skill), add the file there. The system compounds.

Append to `./clients/pipeline.md`: update stage to 'CMA Sent' with date.

---

## Output Format

Follow `../start-here/output-format.md` exactly. Structure:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  COMP ANALYSIS
  [Subject Property Address]
  Generated [Month Day, Year]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  DATA SOURCES
  ├── Redfin (Firecrawl)        ✓ live
  ├── Market data (Perplexity)  ✓ live
  └── Closing costs (Perplexity) ✓ live

  ──────────────────────────────────────────────

  SUBJECT PROPERTY

  Address:       [full address]
  Beds / Baths:  Xbd / Xba
  Sqft:          X,XXX
  Year Built:    XXXX
  Lot Size:      X,XXX sqft
  Condition:     [description]
  School Dist:   [name]
  Tax Assessed:  $XXX,XXX

  ──────────────────────────────────────────────

  COMPARABLE SALES (Top 5 of X pulled)

  Comp 1: [address]                    Relevance: X.X/10
  ├── Sale Price     $XXX,XXX ([date])
  ├── $/sqft         $XXX
  ├── Size           X,XXX sqft | Xbd/Xba
  ├── Year Built     XXXX
  ├── Lot            X,XXX sqft
  ├── DOM            XX days
  ├── Condition      [notes]
  ├── Features       [garage, pool, etc]
  └── Adjusted Price $XXX,XXX
      ├── Sqft adjustment          +/- $X,XXX
      ├── Bedroom adjustment       +/- $X,XXX
      ├── Bathroom adjustment      +/- $X,XXX
      ├── Condition adjustment     +/- $X,XXX
      ├── Lot size adjustment      +/- $X,XXX
      ├── Age adjustment           +/- $X,XXX
      ├── Garage/parking adj       +/- $X,XXX
      └── Pool/features adj        +/- $X,XXX

  [Repeat for Comps 2-5]

  ──────────────────────────────────────────────

  ADJUSTMENT SUMMARY

  Comp     Sale Price    Adjusted     Relevance
  ─────────────────────────────────────────────
  1        $XXX,XXX      $XXX,XXX     X.X/10
  2        $XXX,XXX      $XXX,XXX     X.X/10
  3        $XXX,XXX      $XXX,XXX     X.X/10
  4        $XXX,XXX      $XXX,XXX     X.X/10
  5        $XXX,XXX      $XXX,XXX     X.X/10
  ─────────────────────────────────────────────
  Weighted Avg           $XXX,XXX
  Range                  $XXX,XXX - $XXX,XXX

  ──────────────────────────────────────────────

  PRICING STRATEGY

  ┌──────────────────────────────────────────────┐
  │                                              │
  │  ★ RECOMMENDED: $XXX,000 (Market Price)      │
  │                                              │
  │  ① Aggressive     $XXX,000                   │
  │     DOM est: 7-14 days                       │
  │     Strategy: Multiple offers, fast close    │
  │     Risk: May leave money on the table       │
  │     Best for: Speed, estate, relocation      │
  │                                              │
  │  ② Market       ★ $XXX,000                   │
  │     DOM est: 21-35 days                      │
  │     Strategy: Priced to data, strong start   │
  │     Risk: Low -- supported by comps          │
  │     Best for: Most sellers                   │
  │                                              │
  │  ③ Aspirational   $XXX,000                   │
  │     DOM est: 45-60+ days                     │
  │     Strategy: Test ceiling, room to nego     │
  │     Risk: May need reduction in 30 days      │
  │     Best for: Time-flexible, unique property │
  │                                              │
  └──────────────────────────────────────────────┘

  ──────────────────────────────────────────────

  SELLER NET SHEET

  ② Market Price: $XXX,000

  List Price                           $XXX,000
  ─────────────────────────────────────────────
  Less:
  ├── Buyer agent commission (X.X%)   -$XX,XXX
  ├── Seller agent commission (X.X%)  -$XX,XXX
  ├── Title / escrow fees (est)       -$X,XXX
  ├── Transfer tax                    -$X,XXX
  ├── Estimated closing costs         -$X,XXX
  └── Mortgage payoff                 -$XXX,XXX
  ─────────────────────────────────────────────
  Estimated Net Proceeds              $XXX,XXX

  [Repeat for ① Aggressive and ③ Aspirational]

  Net sheet is an estimate for discussion
  purposes. Actual closing costs will vary.
  Consult with title company for exact figures.

  ──────────────────────────────────────────────

  MARKET CONTEXT

  Area:            [neighborhood / ZIP]
  Active Inventory [X] homes ([property type])
  Avg DOM:         [X] days (last 3 months)
  List-to-Sale:    [X]%
  Price Trend:     [up/down/flat] [X]% MoM
  Months Supply:   [X] months
  Absorption:      [X] sales/month
  Buyer Demand:    [description]
  Seasonal Note:   [if relevant]

  ──────────────────────────────────────────────

  FILES SAVED

  ./clients/{slug}/comp-analysis.md        ✓
  ./clients/pipeline.md                    ✓ (stage → 'CMA Sent' with date)

  ──────────────────────────────────────────────

  WHAT'S NEXT

  → /listing-presentation  Build full presentation
                           using these comps (~5 min)
  → /listing-arsenal       Generate marketing assets
                           once price is set (~5 min)
  → /nurture-coach         Follow-up sequence if seller
                           hasn't committed yet (~3 min)

  Or give me another address and I'll pull comps.
```

---

## Constraints

- **Show the data.** Never hide comps behind a summary. Agents need
  the numbers to defend pricing at the kitchen table.
- **Flag estimated vs confirmed.** If a data point is pulled from
  tax records vs MLS vs listing description, say so.
- **Thin comps warning.** If fewer than 5 quality comps exist within
  reasonable parameters, display a warning box:

```
  ┌──────────────────────────────────────────────┐
  │                                              │
  │  ✗ THIN COMP SET (X comps found)             │
  │                                              │
  │  Fewer than 5 comparable sales within        │
  │  standard search parameters.                 │
  │                                              │
  │  → Search widened to X mile radius           │
  │  → Timeframe extended to X months            │
  │  → Recommend agent pull MLS for              │
  │    additional comps                          │
  │                                              │
  └──────────────────────────────────────────────┘
```

- **Recency matters.** Always show the sale date. Comps older than
  6 months get a recency flag. Comps older than 9 months are noted
  as "aging -- weight accordingly."
- **Adjustments are transparent.** Show every adjustment and the
  dollar amount. The agent needs to explain this to a seller.
- **Net sheet is an estimate.** Always include the disclaimer.
  Never present net proceeds as guaranteed.
- **Round prices.** List prices round to nearest $5,000.
  Net proceeds show exact calculation.
- **No HARD NO words.** Never use words from the HARD NO list in
  `../start-here/output-format.md`.
- **No RankGrid callout.** This is a research-only skill. Do NOT
  include the Manual vs Autopilot section.
- **Comp math transparency.** Does every adjustment show its full
  calculation? Are large adjustments (>15% of comp sale price) flagged
  as reducing comp reliability?

---

## Comp Quality Flags

Tag each comp with quality indicators so the agent knows what they
are working with:

```
Quality Flags:
  [STRONG]    -- Within 0.5mi, 6 months, 10% sqft, same condition
  [GOOD]      -- Within 1mi, 9 months, 15% sqft, similar condition
  [MARGINAL]  -- Wider radius, older, or significant differences
  [USE WITH CAUTION] -- Over 12 months, different property type,
                        or major adjustment needed
```

---

## Edge Cases

**New construction with no comparable resales:**
Note that new construction comps may not reflect resale value.
Suggest pulling builder sales separately and noting the premium.

**Major renovation / flip:**
If the subject has been recently renovated, weight condition-adjusted
comps higher. Note that "ARV" and "market value of updated home" are
effectively the same thing here.

**Condo / townhome:**
Use same-complex sales first. Only go outside the complex if fewer
than 3 internal comps exist. HOA fees affect effective monthly cost
and buyer pool -- note this.

**Rural / large lot:**
Comp radius may need to expand significantly. Flag this and note
that rural comps are inherently less precise. Land value becomes
a larger component of total value.

**Luxury ($750K+):**
Comps thin out at higher price points. Widen search parameters
earlier. Unique features (views, waterfront, custom builds) make
strict $/sqft comparisons less reliable -- note this.

---

## Complete Example

A full worked example of this skill's output is in `examples.md` in this skill's folder. The OUTPUT FORMAT section in this file is enough for a normal run. Read `examples.md` only if you are unsure how detailed a section should be or how it should look. Never copy its facts.

---

## Skill Chaining

This skill is typically called:
- **After** /lead-recon (agent researched a seller lead, now needs pricing)
- **Before** /listing-presentation (comps feed into the presentation)
- **Before** /listing-arsenal (price must be set before marketing assets)
- **Standalone** for a quick CMA when a seller calls asking "what's my home worth?"

When chaining from /lead-recon, check if `./clients/{slug}/lead-recon.md`
exists and pull any property data from it to avoid redundant scraping.

When chaining to /listing-presentation, the comp-analysis.md file
becomes the data source for the pricing section of the presentation.
