# prospector: EXPIRED mode

Full process for EXPIRED mode. Follow it step by step. The shared rules in SKILL.md (tools, constraints, save locations, pipeline format) still apply.

## MODE 1: EXPIRED LISTINGS

### Step 1 -- Find and Scrape the Original Listing

Use Firecrawl to locate the listing on Redfin, Zillow, or Realtor.com.

```
SEARCH STRATEGY

  ① Firecrawl search: "{address} site:redfin.com"
  ② If not found: "{address} site:zillow.com"
  ③ If not found: "{address} site:realtor.com"
  ④ If all fail: Use Perplexity for cached listing data

  Use proxy: "stealth" on all scrapes.
  Use waitFor: 5000 on Redfin/Zillow.
```

**Extract from the listing:**

```
LISTING DATA TO PULL

  Property Details
  ├── Beds, baths, sqft, year built, lot size
  ├── Property type (SFH, condo, townhome)
  └── Condition signals (updated, original, etc.)

  Listing History
  ├── Original list price
  ├── Price reduction history (dates + amounts)
  ├── Days on market (total)
  ├── Listing date and expiration/withdrawal date
  └── Previous listing agent and brokerage

  Marketing Signals
  ├── Photo count and quality indicators
  ├── Listing description (full text)
  ├── Virtual tour / video present?
  └── Featured on social media / syndicated sites?

  Comparable Context
  ├── What similar homes sold for during that period
  ├── Average DOM for the area during listing period
  └── List-to-sale ratio for the area
```

### Step 2 -- Analyze Why It Did Not Sell

Run the data through this diagnostic framework:

```
FAILURE ANALYSIS FRAMEWORK

  PRICING
  ├── Was original price above area comps?
  │   Compare list price to median sold in ZIP
  │   during listing period.
  ├── Were price reductions too slow?
  │   If first reduction came after 30+ days,
  │   they chased the market down.
  ├── Did they end up below where they should
  │   have started?
  │   If final price < market value, overpricing
  │   cost them -- buyers assumed something was
  │   wrong.
  └── Score: OVERPRICED / MARGINAL / PRICED OK

  MARKETING QUALITY
  ├── Photo count (< 15 = weak, 15-25 = adequate,
  │   25+ = strong)
  ├── Photo quality signals:
  │   - Dark, cluttered, or poorly staged?
  │   - Exterior photos missing?
  │   - Key rooms missing (kitchen, primary bath)?
  ├── Description quality:
  │   - Generic template language?
  │   - Missing key selling points?
  │   - Too short (< 100 words)?
  ├── Virtual tour or video?
  │   Missing = missed the online buyer
  └── Score: WEAK / ADEQUATE / STRONG

  MARKET TIMING
  ├── Did they list during a seasonal lull?
  │   (Nov-Jan in most markets)
  ├── Was inventory unusually high during their
  │   listing period?
  ├── Did interest rates spike during their time
  │   on market?
  └── Score: BAD TIMING / NEUTRAL / GOOD TIMING

  AGENT PERFORMANCE
  ├── Was the listing syndicated broadly?
  │   (Check if it appeared on Zillow, Realtor,
  │   Redfin, Homes.com)
  ├── Any open houses held?
  ├── Social media presence for the listing?
  ├── Broker responsiveness signals?
  └── Score: UNDERMARKETED / STANDARD / WELL-MARKETED

  PROPERTY CONDITION
  ├── Visible deferred maintenance in photos?
  ├── Outdated finishes that hurt perceived value?
  ├── Curb appeal issues?
  └── Score: NEEDS WORK / DATED / SHOW-READY
```

**Compile into a verdict:**

```
WHY IT DID NOT SELL -- VERDICT

  Primary factor:     {OVERPRICED / UNDERMARKETED / etc.}
  Contributing:       {secondary factor}
  Market context:     {what was happening in the area}

  Confidence:         {HIGH / MEDIUM / LOW}
  (Based on how much data was available)
```

### Step 3 -- Generate Outreach Scripts

Every script must:
- Reference specific data from the analysis
- Show expertise without trashing the previous agent
- Lead with the homeowner's frustration, not your services
- Feel like a conversation, not a pitch

---

#### EXPIRED -- Phone Call Script

```
PHONE SCRIPT -- EXPIRED LISTING
{Address}

  OPENING (10 sec):

  "Hi, this is {agent name}. I'm a real estate
  agent here in {area}. I know your home at
  {street address} was on the market recently
  and it looks like it came off. I'm not calling
  to give you a hard sell -- I just noticed a
  few things about the listing that I think
  contributed to why it sat, and I wanted to
  share them with you. Do you have about
  2 minutes?"

  ──────────────────────────────────────────

  IF THEY SAY YES (transition to insight):

  "So I looked at the data for {neighborhood}
  during the time your home was listed.
  {X} homes in your area sold during that
  same period at a median of ${amount}.
  Your home was listed at ${list price},
  which put it about {$X / X%} above where
  the market was trading.

  {If price reductions happened}:
  It looks like there were {X} price reductions,
  but by the time the price got closer to market,
  buyers had already moved on to newer listings.
  That pattern is really common -- it is not a
  reflection of the home.

  {If marketing was weak}:
  I also noticed the listing had {X} photos
  {and/or} no virtual tour. In this market,
  {X%} of buyers start online. If the first
  impression does not grab them, they scroll
  past.

  The good news -- your home did not sell because
  of something fixable. Not because of the home
  itself."

  ──────────────────────────────────────────

  CLOSE:

  "I put together a quick breakdown of what I
  would do differently if we brought it back to
  market. No obligation. Can I email that over
  to you?"

  ──────────────────────────────────────────

  OBJECTION HANDLING

  "We're taking a break from selling."
  → "Totally fair. Mind if I send the analysis
    anyway? That way if you revisit it in a few
    months, you will have a fresh set of eyes on
    what to adjust. No follow-up unless you
    want it."

  "We're going to relist with our agent."
  → "Makes sense -- you have a relationship there.
    If it would help, I am happy to share the
    market data I pulled so you both have the
    latest numbers going in. No strings."

  "We're not interested."
  → "Understood. I appreciate your time."
    (End the call. Do not push.)

  "What would you price it at?"
  → "Based on what sold in {area} in the last
    60 days, I would be looking at the
    ${range} range. But I would want to see the
    home in person before giving you a firm number.
    Would a quick walk-through work this week?"
```

---

#### EXPIRED -- Email Template

```
EMAIL -- EXPIRED LISTING
{Address}

  Subject: "Your home on {street name} --
  I think I see what happened"

  Hi {owner first name},

  I noticed your home at {address} came off the
  market after {X} days. That is frustrating,
  and I wanted to reach out -- not with a sales
  pitch, but with something I think is actually
  useful.

  I pulled the market data for {neighborhood}
  during the time your home was listed. {X} homes
  in the area sold during that same window at a
  median of ${amount}. Based on your home's
  features ({beds}bd/{baths}ba, {sqft} sqft),
  I think the pricing was {above/at/below} where
  the market was, and {factor #2 -- marketing,
  timing, etc.} may have been a factor too.

  None of that is a knock on your home. It just
  means the approach needs adjusting.

  I put together a one-page breakdown of what
  I would change if this comes back to market.
  Want me to send it over? No obligation, no
  follow-up calls unless you ask.

  {Agent name}
  {Phone}
  {Brokerage}

  Word count: 150-200 words
```

---

#### EXPIRED -- Text Message

```
TEXT MESSAGE -- EXPIRED LISTING
{Address}

  "Hi {owner first name} -- this is
  {agent name}, a local agent in {area}.
  I saw your home on {street} came off the
  market. I pulled the numbers and I think
  I see why it sat. Happy to share what I
  found -- no strings. Want me to send it
  over?"

  Character count: Under 300
  Tone: Casual, helpful, zero pressure
```

---

#### EXPIRED -- Handwritten Note Template

```
HANDWRITTEN NOTE -- EXPIRED LISTING
{Address}

  {Owner first name} --

  I noticed your home on {street name}
  came off the market recently. I work
  with sellers in {neighborhood} and I
  looked at the data for your area --
  I think I see a few things that could
  make a difference if you decide to
  try again.

  No pressure at all. If you are curious,
  give me a call or text.

  {Agent name}
  {Phone}

  Note: Use a real card, not a printed
  template. Blue ink. Keep it short --
  3-4 sentences max.
```

---

#### EXPIRED -- Video Message Script (30 sec)

```
VIDEO MESSAGE -- EXPIRED LISTING
{Address}

  Record on phone, send via text or email.
  BombBomb, Loom, or just a selfie video.

  "Hey {owner first name}, this is
  {agent name}. I noticed your home on
  {street name} came off the market, and
  I wanted to reach out because I actually
  pulled the numbers for {neighborhood}
  and I think I see what happened.

  {X} homes in your area sold during the
  time yours was listed, and the pricing
  and {marketing/timing} look like they
  may have been working against you.

  I put together a quick breakdown. Can I
  send it over? No pressure at all --
  just wanted to share what I found."

  Duration: 25-35 seconds
  Setting: Standing, natural light,
  no background noise
  Tone: Helpful neighbor, not salesperson
```
