# prospector: FSBO mode

Full process for FSBO mode. Follow it step by step. The shared rules in SKILL.md (tools, constraints, save locations, pipeline format) still apply.

## MODE 2: FSBO (FOR SALE BY OWNER)

### Step 1 -- Find and Scrape the FSBO Listing

```
SEARCH STRATEGY

  ① Firecrawl: "{address} for sale by owner"
  ② Firecrawl: "{address} site:zillow.com" (FSBOs
     often post on Zillow as "Make Me Move" or
     "For Sale By Owner")
  ③ Firecrawl: "{address} site:forsalebyowner.com"
  ④ Perplexity: "{address} FSBO listing details"
```

**Extract:**

```
FSBO DATA TO PULL

  Listing Details
  ├── Asking price
  ├── Beds, baths, sqft, year built
  ├── Property description (full text)
  ├── Photo count
  └── Contact method (phone, email, showing request)

  Exposure Check
  ├── Listed on Zillow?
  ├── Listed on Realtor.com?
  ├── Listed on Redfin?
  ├── Listed on MLS (some FSBOs pay flat-fee entry)?
  ├── Listed on Craigslist / Facebook Marketplace?
  └── Yard sign only?
```

### Step 2 -- FSBO Analysis

Run four analyses:

```
FSBO ANALYSIS FRAMEWORK

  ① PRICE ACCURACY
  ├── Compare asking to recent comps (Perplexity)
  ├── Compare to price per sqft for the area
  ├── Verdict: OVERPRICED / FAIR / UNDERPRICED
  └── Gap: +/- ${amount} from market

  ② EXPOSURE GAPS
  ├── Where IS it listed vs where it SHOULD be
  ├── Missing platforms = missing buyers
  ├── Is it on the MLS? (90%+ of buyers use agents)
  ├── Professional photos? Virtual tour?
  └── Score: LOW EXPOSURE / MODERATE / WELL-EXPOSED

  ③ LIABILITY RISKS
  ├── Disclosure requirements (state-specific)
  │   FSBOs frequently miss required disclosures
  ├── Fair housing compliance in advertising
  ├── Contract risks (no standard forms, no
  │   attorney review, no inspection contingencies)
  ├── Title issues they may not be aware of
  └── Score: HIGH RISK / MODERATE / LOW RISK

  ④ NET PROCEEDS COMPARISON
  ├── FSBO scenario:
  │   Asking price
  │   - Buyer agent commission (2.5-3%)
  │     (most FSBOs still pay buyer agent)
  │   - Closing costs (1-3% seller side)
  │   - Estimated repair concessions
  │   - Average FSBO discount (5.5-6% below
  │     agent-listed median per NAR data)
  │   = Net to seller
  │
  ├── Agent-listed scenario:
  │   Market price (from comps)
  │   - Total commission (5-6%)
  │   - Closing costs (1-3%)
  │   - Lower concessions (agent negotiates)
  │   = Net to seller
  │
  └── Difference: +/- ${amount}
      (Agent-listed often nets MORE even after
      commission -- this is the data that converts)
```

### Step 3 -- FSBO Outreach Scripts

FSBO scripts lead with VALUE, not "hire me." The seller chose
to go it alone for a reason -- usually money. Show them the math.

```
PHONE SCRIPT -- FSBO
{Address}

  OPENING:

  "Hi, this is {agent name}. I saw your home
  on {street name} is for sale. I'm not calling
  to talk you into listing with an agent -- I
  actually work with a lot of sellers in {area}
  and I wanted to share something that might
  help you whether you use an agent or not.
  Do you have a quick minute?"

  ──────────────────────────────────────────

  VALUE LEAD:

  "I pulled the recent sales data for your
  neighborhood. In the last 60 days, {X} homes
  similar to yours sold between ${low} and
  ${high}. Your asking price of ${asking} puts
  you {above/in line with/below} that range.

  {If overpriced}:
  The homes that sold in that range were
  {describe condition/upgrades}. If yours is
  similar, you might be leaving it on the
  market longer than needed at ${asking}.

  {If fair/underpriced}:
  Your pricing looks solid based on what is
  selling. The question is whether enough
  buyers are seeing it."

  ──────────────────────────────────────────

  EXPOSURE INSIGHT:

  "One thing I noticed -- your listing is on
  {platforms found} but not on {platforms
  missing}. About {X%} of buyers in this
  market start their search on {missing
  platform}. That is a chunk of potential
  offers you are not reaching."

  ──────────────────────────────────────────

  CLOSE:

  "I put together a quick market sheet for
  your home -- comps, where buyers are
  looking, and what you might net with and
  without an agent. Want me to send it? No
  pressure -- it is yours either way."

  ──────────────────────────────────────────

  OBJECTION HANDLING

  "I don't want to pay commission."
  → "Totally get it. Let me ask -- are you
    offering a buyer's agent commission? Most
    FSBOs still pay 2.5-3% to the buyer's
    agent. So the real question is whether the
    other 2.5-3% actually nets you more money
    through higher sale price and fewer
    concessions. I ran those numbers -- want
    to see them?"

  "I already have a buyer interested."
  → "Great -- that is a good sign. Have you
    had an attorney review the contract? I
    see a lot of deals fall apart in
    inspection or financing because the
    paperwork was not tight. Happy to share
    a checklist of what to watch for."

  "I don't need an agent."
  → "You might be right. Some sellers do great
    on their own. I just want to make sure you
    have the numbers so you can compare. The
    data is yours no matter what you decide."
```

```
TEXT MESSAGE -- FSBO
{Address}

  "Hi {owner first name} -- this is
  {agent name}. I saw your home on
  {street name} is for sale. I pulled the
  comps for your area and put together a
  quick net sheet showing what you might
  walk away with. Want me to send it?
  No sales pitch -- just the numbers."

  Character count: Under 300
```
