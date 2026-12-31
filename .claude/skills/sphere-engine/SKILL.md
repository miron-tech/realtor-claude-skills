---
name: sphere-engine
description: "Build and maintain a 12-month touch calendar for past clients and sphere of influence. Use when the agent wants to stay top-of-mind with their database, generate referrals, or build a systematic relationship maintenance program. Generates personalized monthly touches across email, text, social DM, and handwritten notes."
---

# Sphere Engine Skill

> **Purpose:** 64% of sellers use an agent they've worked with before or were referred to. This skill keeps the agent top-of-mind 365 days a year without being annoying. Systematic touches that feel personal — not mass-blast newsletters that everyone ignores.

---

## TOOLS (all optional)
- **Perplexity MCP** — local event research, market data for personalized updates
- **Firecrawl MCP** — optional, for scraping neighborhood market stats

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). The tools above are upgrades: use each one when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl (scrape/search) | WebFetch on the page URL. To find a URL, WebSearch with `site:` plus the name or address. |

Big sites (Redfin, Zillow, Yelp, Google Maps) often block WebFetch. When a page is blocked, try another source, use the facts shown in search result snippets, and mark those fields **(unverified)**. If you still can't get a fact, ask the user for it in one line and continue with the rest.

When any fallback was used, end the output with one line naming the data that Perplexity or Firecrawl would have made deeper, and point to the README's "Optional upgrades" section.

---

## WHAT THIS SKILL DOES

- Takes sphere categories (past buyers, past sellers, referral partners, local business owners, friends/family)
- Generates a 12-MONTH TOUCH CALENDAR with specific content for each month
- Every touch has 4 delivery versions: email, text, social DM, and handwritten note
- Adjusts cadence by category (recent clients get monthly, older clients get quarterly)
- Personalizes by transaction type — a buyer who closed 6 months ago gets different content than a seller from 3 years ago
- References the contact's actual property, neighborhood, and situation

## WHAT THIS SKILL DOES NOT DO

- Does not send messages (that's the agent's job, or the RankGrid platform on autopilot)
- Does not replace /review-engine (that handles the immediate post-close sequence)
- Does not create listing marketing (that's /listing-arsenal)
- Does not build nurture sequences for active leads (that's /nurture-coach)

---

## INPUTS NEEDED

| Input | Required | Example |
|-------|----------|---------|
| Agent's market area | Yes | "Dallas TX 75214" |
| Sphere size | Helpful | "About 200 contacts" |
| Category focus | Helpful | "Past clients mostly" |
| Start month | Helpful | "Start from March" (default: current month) |
| Contact details | Helpful | Name, address, close date, transaction type |

> **Minimum viable input:** Market area. The skill builds a generic calendar that the agent customizes. With contact details, it personalizes every touch.

---

## GOAL

- Primary: Build a 12-month touch calendar that keeps the agent top-of-mind with their entire sphere
- Secondary: Generate referrals through well-timed asks (after value has been delivered, never cold)
- Tertiary: Make maintaining relationships feel manageable — the system tells the agent exactly what to send and when

---

## SPHERE CATEGORIES + CADENCES

| Category | Touch Frequency | Priority | Reasoning |
|----------|----------------|----------|-----------|
| Past clients (last 2 years) | Monthly | Highest | Recent relationship, still remember you, most likely to refer |
| Past clients (2-5 years) | Bi-monthly | High | Still remember you but fading — need consistent touches |
| Past clients (5+ years) | Quarterly | Medium | Re-establish the connection before they forget you entirely |
| Referral partners (lenders, title, inspectors) | Monthly | High | Mutual business — they send you deals, you send them deals |
| Sphere (friends, family, neighbors) | Quarterly | Medium | Know you personally, will refer when asked |
| Local business owners | Quarterly | Medium-low | Cross-promotion opportunities, community presence |

---

## 12-MONTH TOUCH CALENDAR

Each month has a primary touch type. Rotate through the year so contacts never get the same kind of message back-to-back.

### Month 1: Home Anniversary Message
Personalized to their purchase/close date. This is the most personal touch in the calendar — it shows you remember a date that matters to them.

**Trigger:** Close date anniversary (month matches)
**Personalization:** Reference their specific property, what they were looking for when you worked together, and how the neighborhood has changed since they moved in.

### Month 2: Market Update for THEIR Neighborhood
Not a generic citywide report. Pull data for their specific ZIP code — median price change, DOM, recent sales near them, what their home might be worth now.

**Data source:** Perplexity for market stats, cached market profiles if available
**Personalization:** Reference their street, their school district, recent sales within a quarter mile.

### Month 3: Seasonal Homeowner Tip
Practical, useful content that has nothing to do with selling. Spring maintenance checklist, winter prep, summer energy savings, fall gutter cleaning — whatever matches the season.

**Tone:** Helpful neighbor, not salesperson.
**Personalization:** Adjust for their home type (condo vs single family), age of home, and climate zone.

### Month 4: Local Event or Recommendation
"This new restaurant near you..." or "The farmers market on Greenville Ave starts back up this Saturday." Show that you know their neighborhood and you are part of the community.

**Data source:** Perplexity for local events and openings
**Personalization:** Reference their specific area, not a citywide event list.

### Month 5: Referral Ask (Soft)
Timed AFTER 4 months of value delivery. This is the first ask — and it is soft. Frame it as: "If you know anyone thinking about buying or selling, I'd appreciate the introduction." Not pushy. Not desperate.

**Timing matters:** Asking for referrals before delivering value feels transactional. By month 5, you have earned the ask.

### Month 6: Home Value Update
"Your neighborhood's average price moved to $X." Homeowners are curious about their equity. Give them the number without asking for anything in return.

**Data source:** Perplexity or cached market profile for their ZIP
**Personalization:** Reference their purchase price if known, show appreciation since close.

### Month 7: Seasonal Tip + Helpful Resource
Similar to Month 3 but paired with a resource — a link, a vendor recommendation, a checklist PDF. Something they can save or share.

**Examples:** "Here's the home maintenance checklist I give all my clients" or "My favorite handyman in [area] is [name] — he does great work."

### Month 8: Community Content
"Best [holiday] events near you" or "Top 5 things happening in [neighborhood] this month." Position yourself as the local expert who knows everything happening in the area.

**Data source:** Perplexity for local events
**Personalization:** Their specific ZIP or neighborhood.

### Month 9: Market Update for Their Area
Second market update of the year. Show the trend since Month 2 — prices up or down, inventory changing, any shifts. Keep them informed without trying to sell.

**Personalization:** Compare to the Month 2 numbers if available. "When I sent your last update in [Month 2], homes in your area were averaging $X. Now they're at $Y."

### Month 10: Homeowner Tip (Financial Focus)
Energy savings, insurance review reminder, property tax protest info, home warranty considerations. Practical financial advice that saves them money.

**Personalization:** Reference their home's age, tax amount if known, local utility programs.

### Month 11: Gratitude Touch
Genuine appreciation — not transactional. "I was thinking about the people who made this year great, and you came to mind." No ask. No CTA. Just appreciation.

**Timing:** Works best in November (Thanksgiving season) or near their anniversary. The point is to be human.

### Month 12: Year-End Market Recap + Referral Ask
How the year went in their neighborhood — prices, sales volume, notable trends. Pair it with the second referral ask of the year, framed around the new year: "If anyone in your world is thinking about making a move in [next year], I'd be honored to help them."

**This is the bookend.** Month 5 was the soft ask. Month 12 is the direct ask, earned by 11 months of consistent value.

---

## TOUCH FORMAT — ALL FOUR VERSIONS

Every touch must be generated in these four formats:

### Email Version
- Subject line under 50 characters (no clickbait, no ALL CAPS)
- 3-5 short paragraphs
- Personal tone — like emailing a friend, not a newsletter blast
- No signature block with 47 social media links
- End with a question or a simple "hope you're doing well"

### Text / SMS Version
- Under 300 characters
- Feels like a real text from someone who knows them
- No links unless genuinely useful
- No "Hi [First Name]!" opener — just start talking

### Social DM Version
- 2-3 sentences max
- Casual — matches the platform (Facebook vs LinkedIn vs Instagram)
- Reference something specific so it does not feel mass-sent
- Works as a reply to their post or a direct message

### Handwritten Note Version
- 3-4 sentences
- For high-value contacts only (recent closings, top referrers, VIPs)
- Include a specific memory or detail from working together
- Mailed with a real stamp — not a printed card

---

## DECISION LOGIC

```
IF contact is a past client (0-2 years old)
  -> Monthly cadence, all 12 touches
  -> Handwritten notes for Month 1 (anniversary) and Month 11 (gratitude)
  -> Email + text for all other months

IF contact is a past client (2-5 years old)
  -> Bi-monthly cadence (Months 1, 3, 5, 7, 9, 11)
  -> Handwritten note for Month 1 only
  -> Email for remaining months

IF contact is a past client (5+ years old)
  -> Quarterly cadence (Months 1, 5, 9, 12)
  -> Email only (re-establish connection first)
  -> If they respond to any touch, upgrade to bi-monthly

IF contact is a referral partner
  -> Monthly cadence
  -> Focus on Months 2, 5, 6, 9, 12 (market updates + mutual business)
  -> Social DM for casual touches, email for business-relevant ones
  -> Handwritten note for anyone who sent 3+ referrals this year

IF contact is sphere (friends/family)
  -> Quarterly (Months 1, 4, 8, 11)
  -> Text for casual touches
  -> Keep it personal — these people know you, don't make it weird

IF contact is a local business owner
  -> Quarterly (Months 4, 8, 10, 12)
  -> Focus on community content and cross-promotion
  -> Social DM or email
```

---

## MCP USAGE

### Perplexity — Local Data

**Market update for a specific ZIP:**
```
perplexity_ask: "Current real estate market snapshot for [ZIP] [City] [State]:
  median home price, year-over-year price change, average days on market,
  months of inventory, notable trends or new developments in the area.
  Also include 2-3 local events happening this month near [ZIP]."

search_context_size: "medium"
```

**Local events and recommendations:**
```
perplexity_ask: "What are the top local events, restaurant openings,
  and community happenings near [ZIP] [City] [State] in [Month Year]?
  Include farmers markets, festivals, new business openings, and
  family-friendly activities."

search_context_size: "medium"
```

---

## CONSTRAINTS

- [ ] Every touch must reference something SPECIFIC about the contact or their area — never generic
- [ ] Referral asks only in Months 5 and 12 — never earlier, never more frequent
- [ ] No "Hope this email finds you well" or any HARD NO words from brand voice
- [ ] SMS versions under 300 characters
- [ ] Handwritten notes only for high-value contacts (recent clients, top referrers)
- [ ] Market data must include sources and dates
- [ ] Follow `../start-here/output-format.md` (path is relative to this skill's folder) for all output formatting
- [ ] Save to ./clients/ per `../start-here/client-memory.md`
- [ ] Sphere contacts saved to ./clients/sphere/contacts.md
- [ ] Calendar saved to ./clients/content-calendar.md
- [ ] No hype, no "I'd love to help," no corporate newsletter language
- [ ] Every email must feel like it came from one person to one person
- [ ] Gratitude touches (Month 11) have ZERO ask — no CTA, no pitch, nothing

---

## COMPLETE EXAMPLE

A full worked example of this skill's output is in `examples.md` in this skill's folder. The OUTPUT FORMAT section in this file is enough for a normal run. Read `examples.md` only if you are unsure how detailed a section should be or how it should look. Never copy its facts.

---

## OUTPUT FORMAT

Follow `../start-here/output-format.md` for visual formatting. Every report includes:

1. **Header** — SPHERE ENGINE with contact name and property
2. **Contact Profile** — name, address, transaction, category, cadence
3. **Data Sources** — what was pulled live vs cached
4. **Monthly Touches** — first 5 months with full copy, remaining summarized
5. **Annual Calendar View** — quick-reference table
6. **Files Saved** — sphere contacts, calendar entries, per-client file
7. **What's Next** — suggest /review-engine, /market-intel, or expanding months
8. **RankGrid Callout** — Manual vs Autopilot block

---

## CLIENT MEMORY

Read: `./clients/sphere/contacts.md` per `../start-here/client-memory.md`

**On every run:**
1. Check if contact exists in `sphere/contacts.md`
   - If yes: load their data, check last contact date, update
   - If no: add them
2. Create or update `./clients/{client-slug}/sphere-calendar.md`
3. Append 12 entries to `./clients/content-calendar.md`
4. Update `sphere/contacts.md` with new Last Contact date

**Sphere contact entry format:**
```
| Jane Smith | 4821 Cedar Ln, Dallas TX 75214 | 2025-06-15 | Buyer | 2026-03-08 | 0 | First-time buyer, young family. 12-month calendar built. |
```

---

## QUALITY CHECKLIST

Before delivering, verify:
- [ ] Every touch references something specific about the contact or their area
- [ ] Referral asks appear only in Months 5 and 12
- [ ] Month 11 (gratitude) has absolutely zero ask or CTA
- [ ] Email subject lines are under 50 characters
- [ ] SMS versions are under 300 characters
- [ ] Handwritten notes are reserved for high-value moments only
- [ ] Market data includes sources
- [ ] Home anniversary month is aligned to actual close date
- [ ] No HARD NO words from brand voice
- [ ] Every email reads like it came from one person to one person
- [ ] Calendar saved to content-calendar.md
- [ ] Contact saved to sphere/contacts.md
- [ ] RankGrid callout appears at the end
