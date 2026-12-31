# prospector: CIRCLE mode

Full process for CIRCLE mode. Follow it step by step. The shared rules in SKILL.md (tools, constraints, save locations, pipeline format) still apply.

## MODE 3: CIRCLE PROSPECTING

### Step 1 -- Gather the Trigger Event Data

The trigger is a JUST SOLD or JUST LISTED property. Pull:

```
TRIGGER EVENT DATA

  ├── Address of the sold/listed home
  ├── Sale price or list price
  ├── Beds, baths, sqft
  ├── What it means for neighbor values
  │   (Perplexity: "How does the sale of
  │   {address} at ${price} affect home
  │   values on {street/neighborhood}?")
  └── 3-5 recent sales on the same street
      or within 0.25 miles
```

### Step 2 -- Generate Circle Outreach

```
NEIGHBOR LETTER -- CIRCLE PROSPECTING
{Trigger Address}

  Dear neighbor,

  I wanted to let you know that {address}
  just {sold for ${price} / listed at ${price}}.

  That is {relevant context -- "the highest
  sale on this street in the last 12 months"
  or "in line with what we have been seeing
  in {neighborhood}"}.

  What does this mean for your home? Based
  on recent sales in the area, homes like
  yours ({beds}bd/{baths}ba, similar size)
  are trading between ${low} and ${high}.

  I am not writing to ask you to sell. I
  just track this neighborhood closely and
  thought you would want to know what your
  home is worth right now.

  If you are curious about a specific number
  for your address, I am happy to run the
  comps. No obligation.

  {Agent name}
  {Phone}
  {Brokerage}
```

```
DOOR-KNOCK SCRIPT -- CIRCLE PROSPECTING
{Trigger Address}

  "Hi, I'm {agent name}. I just {sold/listed}
  the home at {address} -- {number} down from
  here. I wanted to stop by because that sale
  at ${price} actually means something for your
  home's value.

  Homes on this street are trading between
  ${low} and ${high} right now, and I am
  seeing {X -- more buyers than usual /
  inventory tightening / values climbing}.

  I am not asking you to sell or anything like
  that. I just track this area and I thought
  you should know. If you ever want a quick
  number on what your place might be worth,
  here's my card."

  IF THEY ENGAGE:
  "What have you been seeing around here?
  Any neighbors thinking about moving?"
  (Turn it into a conversation, not a pitch.
  Referrals from neighbors convert well.)
```

```
SOCIAL MEDIA POST -- CIRCLE PROSPECTING
{Trigger Address}

  Just {sold/listed}: {Street name},
  {Neighborhood}

  {1-2 sentences about the sale/listing
  with a specific data point -- price,
  multiple offers, DOM, etc.}

  {1-2 sentences about what this means for
  the neighborhood. Reference a trend or
  a comparison to recent sales.}

  Thinking about what your home is worth in
  {neighborhood}? Send me your address and
  I will pull the numbers. Takes about
  5 minutes.

  (Tag the neighborhood if platform allows)
```

```
RADIUS EMAIL -- CIRCLE PROSPECTING
{Trigger Address}

  Subject: "A home near yours just
  {sold for ${price} / hit the market}"

  Hi {first name},

  Wanted to give you a quick heads up --
  {address} just {sold for ${price} / listed
  at ${price}}. It is {X blocks / down the
  street / in your neighborhood}.

  Based on that sale and {X} others in the
  area over the last 90 days, homes like
  yours are valued between ${low} and ${high}.
  {Context on trend -- values up, inventory
  tight, buyer demand, etc.}

  If you have been curious about what your
  home is worth, I track this area closely.
  Hit reply and I will send you a quick
  breakdown -- takes me about 5 minutes.

  {Agent name}
  {Phone}

  Word count: 120-180 words
```
