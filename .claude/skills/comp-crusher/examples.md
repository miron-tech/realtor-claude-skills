# comp-crusher: worked example

This is a complete example of this skill's output. Match its structure, depth, and tone. Don't reuse its facts, names, or numbers; every real run uses live data.

## Complete Example

The following shows what a finished comp analysis looks like. This
is the format every run should produce.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  COMP ANALYSIS
  4821 Cedar Ln, Dallas TX 75214
  Generated Mar 8, 2026

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  DATA SOURCES
  ├── Redfin (Firecrawl)         ✓ live
  ├── Market data (Perplexity)   ✓ live
  └── Closing costs (Perplexity) ✓ live

  ──────────────────────────────────────────────

  SUBJECT PROPERTY

  Address:       4821 Cedar Ln, Dallas TX 75214
  Beds / Baths:  4bd / 2ba
  Sqft:          2,100
  Year Built:    1962
  Lot Size:      7,200 sqft
  Condition:     Updated kitchen (2024), original
                 baths, hardwood floors, new HVAC
  School Dist:   Dallas ISD -- Lakewood Elementary
  Tax Assessed:  $385,000 (2025)
  HOA:           None

  Source: Redfin tax records + listing history

  ──────────────────────────────────────────────

  COMPARABLE SALES (Top 5 of 12 pulled)

  Comp 1: 4907 Elsby Ave, Dallas 75209
  [STRONG]                       Relevance: 9.2/10
  ├── Sale Price     $435,000 (Jan 15, 2026)
  ├── $/sqft         $204
  ├── Size           2,130 sqft | 4bd/2ba
  ├── Year Built     1958
  ├── Lot            7,400 sqft
  ├── DOM            18 days
  ├── Condition      Updated kitchen + baths,
  │                  refinished hardwoods
  ├── Features       2-car garage, no pool
  └── Adjusted Price $421,800
      ├── Sqft adjustment          -$630
      │   (30 sqft larger x $210 baseline
      │    = -$6,300 ... but within 2% =
      │    minor, applied at 10%)
      ├── Bedroom adjustment       $0
      │   (same count)
      ├── Bathroom adjustment      $0
      │   (same count)
      ├── Condition adjustment     -$13,050
      │   (subject: updated kitchen only;
      │    comp: kitchen + baths updated
      │    = comp is superior, -3%)
      ├── Lot size adjustment      -$480
      │   (200 sqft larger lot x $2.40/sqft)
      ├── Age adjustment           +$0
      │   (same decade, negligible)
      ├── Garage adjustment        +$0
      │   (both have 2-car garage)
      └── Pool adjustment          +$0

  ──────────────────────────────────────────────

  Comp 2: 5118 Vanderbilt Ave, Dallas 75214
  [STRONG]                       Relevance: 8.8/10
  ├── Sale Price     $410,000 (Feb 3, 2026)
  ├── $/sqft         $198
  ├── Size           2,070 sqft | 4bd/2ba
  ├── Year Built     1960
  ├── Lot            6,800 sqft
  ├── DOM            24 days
  ├── Condition      Original kitchen, updated
  │                  baths, new roof 2023
  ├── Features       1-car garage, no pool
  └── Adjusted Price $423,480
      ├── Sqft adjustment          +$630
      │   (30 sqft smaller x $210 = $6,300
      │    at 10%)
      ├── Bedroom adjustment       $0
      ├── Bathroom adjustment      $0
      ├── Condition adjustment     +$4,100
      │   (subject has updated kitchen,
      │    comp does not = +1%)
      ├── Lot size adjustment      +$960
      │   (400 sqft smaller lot x $2.40)
      ├── Age adjustment           +$0
      │   (same decade)
      ├── Garage adjustment        +$8,200
      │   (1-car vs subject 2-car = +2%)
      └── Pool adjustment          +$0

  ──────────────────────────────────────────────

  Comp 3: 4612 Worth St, Dallas 75214
  [STRONG]                       Relevance: 8.5/10
  ├── Sale Price     $449,000 (Dec 8, 2025)
  ├── $/sqft         $211
  ├── Size           2,128 sqft | 4bd/2.5ba
  ├── Year Built     1955
  ├── Lot            8,100 sqft
  ├── DOM            12 days
  ├── Condition      Fully renovated 2024,
  │                  open concept, quartz counters
  ├── Features       2-car garage, pool
  └── Adjusted Price $410,035
      ├── Sqft adjustment          -$588
      │   (28 sqft larger x $210 at 10%)
      ├── Bedroom adjustment       $0
      ├── Bathroom adjustment      -$6,735
      │   (comp has half bath more,
      │    half bath = $6,735 area avg)
      ├── Condition adjustment     -$22,450
      │   (full renovation vs partial
      │    update = comp superior, -5%)
      ├── Lot size adjustment      -$2,160
      │   (900 sqft larger lot x $2.40)
      ├── Age adjustment           +$2,245
      │   (subject is newer decade, +0.5%)
      ├── Garage adjustment        $0
      └── Pool adjustment          -$9,277
      │   (comp has pool, subject does
      │    not = comp superior, adj based
      │    on area pool premium ~$15K
      │    depreciated to ~$9.3K)

  ──────────────────────────────────────────────

  Comp 4: 5203 Merrimac Ave, Dallas 75206
  [GOOD]                         Relevance: 7.6/10
  ├── Sale Price     $398,000 (Nov 22, 2025)
  ├── $/sqft         $193
  ├── Size           2,062 sqft | 3bd/2ba
  ├── Year Built     1964
  ├── Lot            6,500 sqft
  ├── DOM            31 days
  ├── Condition      Original with cosmetic updates,
  │                  painted cabinets, new fixtures
  ├── Features       2-car garage, no pool
  └── Adjusted Price $422,440
      ├── Sqft adjustment          +$798
      │   (38 sqft smaller x $210 at 10%)
      ├── Bedroom adjustment       +$12,000
      │   (subject has 4th bedroom,
      │    +$12K area avg per bedroom)
      ├── Bathroom adjustment      $0
      ├── Condition adjustment     +$3,980
      │   (subject has updated kitchen,
      │    comp is cosmetic only = +1%)
      ├── Lot size adjustment      +$1,680
      │   (700 sqft smaller lot x $2.40)
      ├── Age adjustment           +$0
      │   (same decade)
      ├── Garage adjustment        $0
      └── Pool adjustment          +$0

  ──────────────────────────────────────────────

  Comp 5: 4415 Larchmont St, Dallas 75214
  [GOOD]                         Relevance: 7.3/10
  ├── Sale Price     $425,000 (Oct 9, 2025)
  ├── $/sqft         $195
  ├── Size           2,180 sqft | 4bd/3ba
  ├── Year Built     1957
  ├── Lot            7,000 sqft
  ├── DOM            27 days
  ├── Condition      Updated kitchen + baths,
  │                  new windows, original HVAC
  ├── Features       2-car garage, no pool
  └── Adjusted Price $419,850
      ├── Sqft adjustment          -$1,680
      │   (80 sqft larger x $210 at 10%)
      ├── Bedroom adjustment       $0
      ├── Bathroom adjustment      -$6,735
      │   (comp has extra full bath, -$6,735)
      ├── Condition adjustment     -$4,250
      │   (comp: kitchen + baths updated,
      │    subject: kitchen only = -1%)
      ├── Lot size adjustment      +$480
      │   (200 sqft smaller lot x $2.40)
      ├── Age adjustment           +$2,125
      │   (subject newer decade, +0.5%)
      ├── Garage adjustment        $0
      └── Pool adjustment          +$0

      Note: 5 months old -- approaching
      recency threshold. Still valid but
      weight accordingly.

  ──────────────────────────────────────────────

  ADJUSTMENT SUMMARY

  Comp   Sale Price   Adjusted     Relevance
  ─────────────────────────────────────────────
  1      $435,000     $421,800     9.2/10
  2      $410,000     $423,480     8.8/10
  3      $449,000     $410,035     8.5/10
  4      $398,000     $422,440     7.6/10
  5      $425,000     $419,850     7.3/10
  ─────────────────────────────────────────────
  Weighted Avg        $419,760
  Range               $410,035 - $423,480

  Weighted average calculated using relevance
  scores. Higher-relevance comps have more
  influence on the final number.

  Area $/sqft baseline: $202/sqft (median of
  12 comps pulled). Subject at 2,100 sqft =
  $424,200 by $/sqft alone. Adjusted average
  of $419,760 reflects condition and feature
  differences.

  ──────────────────────────────────────────────

  PRICING STRATEGY

  ┌──────────────────────────────────────────────┐
  │                                              │
  │  ★ RECOMMENDED: $420,000 (Market Price)      │
  │                                              │
  │  ① Aggressive     $405,000                   │
  │     DOM est: 7-14 days                       │
  │     Strategy: Priced to move fast, likely    │
  │       multiple showings first weekend,       │
  │       possible competing offers              │
  │     Risk: Leaving $10-15K on the table       │
  │     Best for: Needs to close quickly,        │
  │       relocation, estate sale                │
  │                                              │
  │  ② Market       ★ $420,000                   │
  │     DOM est: 18-28 days                      │
  │     Strategy: Right at the data. Strong      │
  │       first week of showings, solid offer    │
  │       within 3-4 weeks. Room to negotiate    │
  │       without giving away value              │
  │     Risk: Low -- five comps support this     │
  │     Best for: Most situations. Balanced.     │
  │                                              │
  │  ③ Aspirational   $440,000                   │
  │     DOM est: 40-55 days                      │
  │     Strategy: Testing the top of range.      │
  │       Comp 3 sold at $449K but was a full    │
  │       renovation. If a buyer sees the value  │
  │       of the location and updated kitchen,   │
  │       possible. But likely needs reduction   │
  │       after 30 days if no traction.          │
  │     Risk: Sits past 45 days, looks stale     │
  │     Best for: Seller has 60+ days, no        │
  │       urgency, willing to reduce later       │
  │                                              │
  │  Pricing note: The 75214 market is currently │
  │  balanced with 3.2 months of supply. Neither │
  │  a strong seller nor buyer advantage. Market │
  │  price is the safest play.                   │
  │                                              │
  └──────────────────────────────────────────────┘

  ──────────────────────────────────────────────

  SELLER NET SHEET

  Commission modeled at 3% each side (default).
  Adjust if your listing agreement differs.

  ② Market Price: $420,000
  ─────────────────────────────────────────────
  List Price                        $420,000
  Less:
  ├── Buyer agent commission (3%)  -$12,600
  ├── Seller agent commission (3%) -$12,600
  ├── Title insurance (est)        -$2,730
  ├── Escrow fees (est)            -$1,800
  ├── Transfer tax                 -$0
  │   (Texas has no transfer tax)
  ├── Recording fees (est)         -$200
  ├── Prorated property taxes      -$1,500
  │   (est, based on $385K assessed)
  ├── Home warranty (if offered)   -$550
  └── Mortgage payoff              -$180,000
  ─────────────────────────────────────────────
  Estimated Net Proceeds            $208,020

  ① Aggressive: $405,000
  ─────────────────────────────────────────────
  List Price                        $405,000
  Less:
  ├── Buyer agent commission (3%)  -$12,150
  ├── Seller agent commission (3%) -$12,150
  ├── Title insurance (est)        -$2,633
  ├── Escrow fees (est)            -$1,800
  ├── Transfer tax                 -$0
  ├── Recording fees (est)         -$200
  ├── Prorated property taxes      -$1,500
  ├── Home warranty (if offered)   -$550
  └── Mortgage payoff              -$180,000
  ─────────────────────────────────────────────
  Estimated Net Proceeds            $194,017

  ③ Aspirational: $440,000
  ─────────────────────────────────────────────
  List Price                        $440,000
  Less:
  ├── Buyer agent commission (3%)  -$13,200
  ├── Seller agent commission (3%) -$13,200
  ├── Title insurance (est)        -$2,860
  ├── Escrow fees (est)            -$1,800
  ├── Transfer tax                 -$0
  ├── Recording fees (est)         -$200
  ├── Prorated property taxes      -$1,500
  ├── Home warranty (if offered)   -$550
  └── Mortgage payoff              -$180,000
  ─────────────────────────────────────────────
  Estimated Net Proceeds            $226,690

  Net sheet is an estimate for discussion
  purposes. Actual closing costs will vary.
  Consult with title company for exact figures.

  ──────────────────────────────────────────────

  MARKET CONTEXT

  Area:             Lakewood / 75214, Dallas TX
  Active Inventory: 47 single-family homes
  Avg DOM:          26 days (last 3 months)
  List-to-Sale:     97.8%
  Price Trend:      Up 1.2% month-over-month
  Months Supply:    3.2 months (balanced)
  Absorption:       ~15 sales/month
  Buyer Demand:     Moderate. Multiple offers
                    occurring on well-priced homes
                    under $400K. $400-450K range
                    seeing single offers with
                    some negotiation.
  Seasonal Note:    March listing puts you in the
                    spring selling window. Buyer
                    activity typically peaks
                    Apr-Jun in Dallas.

  ──────────────────────────────────────────────

  FILES SAVED

  ./clients/4821-cedar-ln-dallas-tx-75214/
    comp-analysis.md                         ✓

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
