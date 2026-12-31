# investment-analyzer: worked example

This is a complete example of this skill's output. Match its structure, depth, and tone. Don't reuse its facts, names, or numbers; every real run uses live data.

## COMPLETE EXAMPLE

### Example Input:
> Analyze 2847 Maple Ave, Dallas TX 75201 as a rental property. Purchase price $285,000. Investor wants to put 25% down. Needs about $12,000 in cosmetic updates. Interested in BRRRR.

### Example Output:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  INVESTMENT ANALYSIS
  2847 Maple Ave, Dallas TX 75201
  Generated Mar 8, 2026

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  DATA SOURCES
  ├── Redfin (Firecrawl)        ✓ live
  ├── Rent comps (Perplexity)   ✓ live
  ├── Market context (Perplexity)✓ live
  └── Regulations (Perplexity)  ✓ live

  ──────────────────────────────────────────────────

  PROPERTY DETAILS

  Address:        2847 Maple Ave, Dallas TX 75201
  Type:           Single Family
  Beds / Baths:   3 / 2
  Sqft:           1,680
  Year Built:     1958
  Lot Size:       0.14 acres (6,098 sqft)
  Condition:      Dated — needs cosmetic update
  Redfin Est:     $292,000
  Annual Tax:     $5,420
  HOA:            $0
  Source: Redfin (scraped live via Firecrawl)

  ──────────────────────────────────────────────────

  RENT COMP REPORT

  ┌───┬──────────────────────┬───────┬──────┬──────┬───────────┐
  │ # │ Address              │ Rent  │ Bd/Ba│ Sqft │ Condition │
  ├───┼──────────────────────┼───────┼──────┼──────┼───────────┤
  │ 1 │ 2903 Maple Ave       │$1,950 │ 3/2  │1,720 │ Updated   │
  │ 2 │ 2714 Cedar Springs   │$1,850 │ 3/2  │1,600 │ Average   │
  │ 3 │ 3010 Routh St        │$2,100 │ 3/2  │1,850 │ Updated   │
  │ 4 │ 2655 Howell St       │$1,750 │ 3/1  │1,480 │ Dated     │
  │ 5 │ 2918 McKinney Ave    │$2,200 │ 3/2  │1,900 │ Renovated │
  │ 6 │ 2801 Thomas Ave      │$1,800 │ 3/2  │1,650 │ Average   │
  └───┴──────────────────────┴───────┴──────┴──────┴───────────┘

  Average: $1,942/mo | $1.13/sqft
  Vacancy Rate: 6.2% (75201 average)

  Recommended Rent (as-is):     $1,800/mo
  Recommended Rent (post-rehab): $1,950 - $2,050/mo
  Basis: 3/2, 1,680 sqft, cosmetic update brings
  it in line with updated comps on Maple Ave

  Source: Perplexity (live rental data)

  ──────────────────────────────────────────────────

  CASH FLOW ANALYSIS — AS-IS ($1,800/mo rent)

  Scenario: 25% Down at 7.0% / 30-year fixed

  REVENUE
  Gross Monthly Rent            $1,800
  - Vacancy (6.2%)              ($112)
  = Effective Gross Income      $1,688

  EXPENSES
  Mortgage (P&I)                ($1,422)
    Loan: $213,750 at 7.0%
  Property Tax                  ($452)
  Insurance (est.)              ($158)
  Maintenance (1% of value/yr)  ($238)
  Property Mgmt (10%)           ($180)
  HOA                           $0
  = Total Monthly Expenses      ($2,450)

  ┌──────────────────────────────────────────────┐
  │                                              │
  │  NET MONTHLY CASH FLOW        -$762          │
  │  NET ANNUAL CASH FLOW         -$9,144        │
  │                                              │
  │  ✗  NEGATIVE CASH FLOW                      │
  │  This property loses money at current rent   │
  │  with 25% down at 7%.                        │
  │                                              │
  └──────────────────────────────────────────────┘

  ──────────────────────────────────────────────

  CASH FLOW ANALYSIS — POST-REHAB ($2,000/mo rent)

  Scenario: 25% Down at 7.0% / 30-year fixed

  REVENUE
  Gross Monthly Rent            $2,000
  - Vacancy (6.2%)              ($124)
  = Effective Gross Income      $1,876

  EXPENSES
  Mortgage (P&I)                ($1,422)
  Property Tax                  ($452)
  Insurance (est.)              ($158)
  Maintenance (1% of value/yr)  ($238)
  Property Mgmt (10%)           ($200)
  HOA                           $0
  = Total Monthly Expenses      ($2,470)

  ┌──────────────────────────────────────────────┐
  │                                              │
  │  NET MONTHLY CASH FLOW        -$594          │
  │  NET ANNUAL CASH FLOW         -$7,128        │
  │                                              │
  │  ✗  STILL NEGATIVE                          │
  │  Post-rehab rent improvement helps but       │
  │  does not get to breakeven at 7% rate.       │
  │                                              │
  └──────────────────────────────────────────────┘

  Breakeven Rent: $2,494/mo
  (Above market for this property. Not realistic.)

  ──────────────────────────────────────────────

  DOWN PAYMENT COMPARISON (post-rehab, $2,000/mo)

  ┌─────────┬──────────┬──────────┬──────────────┐
  │ Down %  │ Mortgage │ Net/Mo   │ Cash-on-Cash │
  ├─────────┼──────────┼──────────┼──────────────┤
  │ 20%     │ $1,516   │ -$688    │ -10.6%       │
  │ 25%     │ $1,422   │ -$594    │ -7.1%        │
  │ 30%     │ $1,327   │ -$500    │ -5.1%        │
  │ 50%     │ $948     │ -$121    │ -0.8%        │
  │ 100%    │ $0       │ +$826    │ +2.9%        │
  └─────────┴──────────┴──────────┴──────────────┘

  Note: Only cash purchase produces positive
  monthly cash flow at current rates. This is a
  rate problem — the property works at 5-5.5%
  rates but not at 7%.

  ──────────────────────────────────────────────────

  KEY METRICS

  ┌──────────────────────────────────────────────┐
  │                                              │
  │  Cap Rate:              5.1%                 │
  │    Area Average:        5.8% (75201)         │
  │    Verdict:             Below average         │
  │                                              │
  │  Cash-on-Cash (25%):    -7.1%                │
  │    Target:              8-12%                 │
  │    Verdict:             Does not meet target  │
  │                                              │
  │  GRM:                   11.9                  │
  │    ($285,000 / $24,000 annual rent)          │
  │    Verdict:             Average               │
  │                                              │
  │  DSCR:                  0.76                  │
  │    ($14,424 NOI / $17,064 debt service)      │
  │    Verdict:             Below 1.0 — will not  │
  │    qualify for DSCR loan                     │
  │                                              │
  │  Price/Sqft:            $170                  │
  │    Area Average:        $185                  │
  │    Verdict:             Buying below avg $/sf │
  │                                              │
  └──────────────────────────────────────────────┘

  ──────────────────────────────────────────────────

  VALUE-ADD OPPORTUNITIES

  Rent Increase Potential
  ├── Cosmetic rehab ($12K)        +$200/mo
  │   Basis: Updated 3/2s on Maple renting $1,950-2,100
  │   ROI on rehab: $2,400/yr on $12K = 20% return
  │   on the rehab spend itself
  └── Verdict: Rehab pays for itself but does not
      fix the negative cash flow at current rates

  ADU Potential
  ├── Lot size: 6,098 sqft
  ├── Dallas allows ADUs on lots 5,000+ sqft
  │   (Council approved expanded ADU rules 2024)
  ├── Estimated ADU rent: $900-1,100/mo
  ├── ADU build cost: $80,000-120,000
  └── Verdict: Possible. Would turn the deal
      cash-flow positive. Requires significant
      additional capital and 6-9 month build.

  Section 8 Viability
  ├── HUD FMR for 3-bed in Dallas: $1,821/mo
  ├── vs Market rent: $1,800-2,000
  └── Verdict: FMR is close to market. No
      meaningful advantage with Section 8 here.

  Short-Term Rental (Airbnb)
  ├── Dallas requires STR permit + $452 annual fee
  ├── Must be primary residence OR get Type 2 permit
  ├── Estimated nightly rate: $145-175
  ├── Est. occupancy: 65-70%
  ├── Est. monthly gross: $2,828-3,675
  └── Verdict: STR would produce positive cash flow
      but requires permit, furnishing ($15-20K),
      and active management. Higher risk.

  ──────────────────────────────────────────────────

  BRRRR ANALYSIS

  ┌──────────────────────────────────────────────┐
  │                                              │
  │  B — BUY                                     │
  │  Purchase Price:         $285,000            │
  │  Closing Costs (3%):     $8,550              │
  │  Total Acquisition:      $293,550            │
  │                                              │
  │  R — REHAB                                   │
  │  Rehab Budget:           $12,000             │
  │  Scope: Cosmetic — paint, flooring, fixtures │
  │  Timeline: 3-4 weeks                         │
  │  Total Into Deal:        $305,550            │
  │                                              │
  │  Cash In (25% down + closing + rehab):       │
  │  $71,250 + $8,550 + $12,000 = $91,800       │
  │                                              │
  │  R — RENT                                    │
  │  After-Repair Rent:      $2,000/mo           │
  │  Basis: Updated 3/2 comps on Maple Ave       │
  │                                              │
  │  R — REFINANCE                               │
  │  After-Repair Value:     $305,000 (est.)     │
  │  Refinance at 75% LTV:  $228,750             │
  │  Payoff Existing Loan:   $213,750            │
  │  Cash Back at Refi:      $15,000             │
  │                                              │
  │  R — REPEAT                                  │
  │  Cash Left in Deal:      $76,800             │
  │  ($91,800 invested - $15,000 back)           │
  │                                              │
  │  ✗  BRRRR DOES NOT WORK HERE                │
  │                                              │
  │  You recover only 16% of your cash.          │
  │  The purchase price is too close to ARV      │
  │  for BRRRR to make sense. This is a          │
  │  buy-and-hold deal, not a BRRRR deal.        │
  │                                              │
  └──────────────────────────────────────────────┘

  ──────────────────────────────────────────────────

  5-YEAR HOLD PROJECTION

  Assumptions:
  ├── Appreciation:     3.5% annually
  ├── Rent Growth:      2.5% annually
  ├── Expense Growth:   2% annually
  └── Down Payment:     25% ($71,250)

  ┌──────┬──────────┬──────────┬──────────┬──────────┐
  │ Year │ Cash Flow│ Equity   │ Apprec.  │ Total    │
  │      │ (annual) │ (paydown)│          │ Return   │
  ├──────┼──────────┼──────────┼──────────┼──────────┤
  │ 1    │ -$7,128  │ $3,912   │ $9,975   │ $6,759   │
  │ 2    │ -$6,516  │ $4,188   │ $10,324  │ $7,996   │
  │ 3    │ -$5,880  │ $4,482   │ $10,685  │ $9,287   │
  │ 4    │ -$5,220  │ $4,800   │ $11,059  │ $10,639  │
  │ 5    │ -$4,536  │ $5,136   │ $11,446  │ $12,046  │
  └──────┴──────────┴──────────┴──────────┴──────────┘

  5-Year Summary:
  Total Cash Flow:             -$29,280
  Equity from Paydown:         $22,518
  Equity from Appreciation:    $53,489
  Total Wealth Built:          $46,727
  On $91,800 invested:         51% total (10.2%/yr)

  Note: The return is driven entirely by
  appreciation and principal paydown, not cash
  flow. You are paying $487/mo (average) out of
  pocket for the first 5 years to build $46K in
  equity. That is a wealth-building play, not an
  income play.

  ──────────────────────────────────────────────────

  RISK FACTORS

  Jurisdiction
  ├── Texas is landlord-friendly
  ├── Eviction timeline: 30-45 days typical
  ├── No state income tax
  └── Verdict: LOW RISK — favorable legal environment

  Insurance
  ├── Home built 1958 — may need updated plumbing/
  │   electrical for standard policy
  ├── Not in a flood zone (check FEMA maps)
  └── Estimate: $1,900/yr (verify with agent)

  Property Tax
  ├── Current: $5,420/yr
  ├── Dallas County reassesses on sale
  ├── May increase to $5,800-6,200 after purchase
  │   at $285K
  └── Texas has no cap on increases for non-homestead

  Neighborhood Trend
  ├── 75201 (Uptown/Oak Lawn): IMPROVING
  ├── Population growing, new development active
  ├── Strong rental demand from young professionals
  ├── Walk Score: 82
  └── Verdict: This area appreciates well.
      The play here is long-term equity, not
      monthly cash flow.

  ──────────────────────────────────────────────────

  DEAL SCORECARD

  ┌──────────────────────────────────────────────┐
  │                                              │
  │  Cash Flow Score:          2 / 10            │
  │    Negative at all leverage levels            │
  │                                              │
  │  Appreciation Potential:   8 / 10            │
  │    75201 is improving, strong demand          │
  │                                              │
  │  Risk Level:               7 / 10            │
  │    TX landlord-friendly, good area, but      │
  │    1958 build adds maintenance risk          │
  │                                              │
  │  Overall:                  5 / 10            │
  │                                              │
  │  ★ RECOMMENDATION:  HOLD                    │
  │                                              │
  │  This property does not cash flow at 7%      │
  │  rates. The math only works as a long-term   │
  │  appreciation play — you are paying out of   │
  │  pocket every month to build equity in a     │
  │  strong neighborhood. That can make sense    │
  │  for investors with W-2 income who want      │
  │  tax benefits and equity growth. But if the  │
  │  investor needs cash flow, this is a pass.   │
  │  At 5.5% rates, this deal turns positive.    │
  │  Worth watching if rates drop.               │
  │                                              │
  └──────────────────────────────────────────────┘

  ──────────────────────────────────────────────────

  WHAT MAKES THIS DEAL WORK

  ① Rates drop to 5.5% → refinance, cash flow turns
    positive at ~$80/mo
  ② ADU added → $900+/mo additional income, deal
    works at any rate
  ③ STR strategy → $2,800+/mo gross, cash flow
    positive even at 7%, but requires permit +
    furnishing capital
  ④ Cash purchase → $826/mo positive cash flow,
    2.9% cash-on-cash (weak for cash buyer)

  WHAT KILLS THIS DEAL

  ① Rates stay at 7%+ with no value-add strategy
  ② Major repair on 1958 systems (plumbing,
    electrical, foundation) — eats into any
    equity gains
  ③ Vacancy above 10% — deepens the monthly loss

  ──────────────────────────────────────────────────

  FILES SAVED

  ./clients/2847-maple-ave-dallas-tx/
    investment-analysis.md                    ✓
  ./clients/market-profiles/75201.md         ✓ (updated)
  ./clients/pipeline.md                      ✓ (appended)

  ──────────────────────────────────────────────────

  WHAT'S NEXT

  → /lead-recon          Research the seller for negotiation intel
  → /comp-crusher        Full comp analysis for ARV confidence
  → /investment-analyzer Run another property for comparison

  Or give me another address and purchase price.
```
