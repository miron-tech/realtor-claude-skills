---
name: review-engine
description: "Generate post-close review requests, review response templates, referral sequences, and testimonial extraction. Use when a deal just closed and the agent needs to collect a 5-star Google review, respond to existing reviews, or build a referral pipeline from closed clients. Includes the HEARD framework for negative review response."
---

# Review & Referral Engine Skill

> **Purpose:** Agents with 50+ Google reviews get 3x more inbound leads. Most agents forget to ask — or worse, they send a generic "Please leave a review!" link that gets ignored. This skill automates the ask, builds the referral pipeline, and turns every closed deal into a marketing asset.

---

## TOOLS (all optional)
- None required. This skill works without MCP.
- **Perplexity MCP** — optional, for pulling review velocity benchmarks and local competition review counts.

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). The tools above are upgrades: use each one when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl (scrape/search) | WebFetch on the page URL. To find a URL, WebSearch with `site:` plus the name or address. |

Big sites (Redfin, Zillow, Yelp, Google Maps) often block WebFetch. When a page is blocked, try another source, use the facts shown in search result snippets, and mark those fields **(unverified)**. If you still can't get a fact, ask the user for it in one line and continue with the rest.

When any fallback was used, end the output with one line naming the data that Perplexity or Firecrawl would have made deeper, and point to the README's "Optional upgrades" section.

---

## WHAT THIS SKILL DOES

1. **Review Request Sequence** — 3-touch sequence to get a Google review after closing
2. **Review Response Templates** — ready-to-post responses for 5-star, 4-star, and negative reviews
3. **Referral Sequence** — 3-touch post-close sequence to generate referrals
4. **Testimonial Extraction** — turns a review into social proof for website, social media, listing presentations, and email signatures

## WHAT THIS SKILL DOES NOT DO

- Does not post reviews or responses for the agent (manual or RankGrid platform autopilot)
- Does not build long-term sphere touches (that's /sphere-engine)
- Does not create listing marketing (that's /listing-arsenal)
- Does not manage active lead follow-up (that's /nurture-coach)

---

## INPUTS NEEDED

| Input | Required | Example |
|-------|----------|---------|
| Client name | Yes | "Jane and Tom Smith" |
| Transaction type | Yes | "Sold their home" or "Bought first home" |
| Property address | Helpful | "4821 Cedar Ln, Dallas TX 75214" |
| Special notes | Helpful | "Tight timeline, found home in 2 weeks" |
| Google review link | Helpful | Agent's direct Google review URL |
| Close date | Helpful | "March 5, 2026" (default: today) |

> **Minimum viable input:** Client name + transaction type. Everything else improves personalization.

---

## GOAL

- Primary: Get a 5-star Google review from every closed client
- Secondary: Turn every closed deal into 1-2 referrals within 90 days
- Tertiary: Build a library of testimonial assets the agent can use in listing presentations, social posts, and email signatures

---

## SECTION 1: REVIEW REQUEST SEQUENCE

Three touches. Each one escalates slightly. Stop the sequence the moment a review is posted.

### Touch 1 — Closing Day (Text)

**Timing:** Same day as closing, 2-4 hours after the client has the keys.
**Channel:** Text message (highest open rate, most natural for closing day)
**Goal:** Catch them while the emotion is high. They just got keys or just got a check — that is the moment.

**Format rules:**
- Under 300 characters
- Reference a specific moment from working together
- Include the direct Google review link
- End with something warm, not transactional

### Touch 2 — Day 3 (Email)

**Timing:** 3 days after close
**Channel:** Email
**Goal:** Give them a specific prompt so they know WHAT to write. Most people skip reviews because they don't know what to say. Remove that friction.

**Format rules:**
- Subject line under 50 characters
- 3-4 short paragraphs
- Include 2-3 prompts: "What meant the most to you?" or "What would you tell a friend about working together?"
- Include the direct Google review link
- No guilt, no pressure

### Touch 3 — Day 7 (Text)

**Timing:** 7 days after close (only if no review yet)
**Channel:** Text
**Goal:** Final reminder. Light, no pressure. If they don't do it after 3 touches, move on. Pushing harder damages the relationship.

**Format rules:**
- Under 250 characters
- Acknowledge that life is busy
- Make it easy — one tap on the link
- This is the last ask. If no review, do not ask again.

---

## SECTION 2: REVIEW RESPONSE TEMPLATES

### 5-Star Responses (5 variations)

Every response must:
- Reference something SPECIFIC from the review or the transaction
- Not start with "Thank you for your kind words" (everyone says that)
- Feel like the agent actually typed it, not a template
- Include a forward-looking line ("Enjoy the new place" or "Excited for what's next for you")

Rotate through 5 variations so responses do not look copy-pasted across multiple reviews.

### 4-Star Responses

- Acknowledge the positive
- Address any concern mentioned without being defensive
- Show appreciation without groveling
- Offer to follow up offline if there was a specific issue

### 3-Star and Below: HEARD Framework

Every negative or neutral review follows this structure:

```
H — HEAR
    Acknowledge their specific concern. Repeat it
    back so they know you actually read the review.
    "I hear you — the communication during the
    inspection period wasn't where it should have been."

E — EMPATHIZE
    Show you understand the frustration. Not a
    scripted "I understand your concerns" — actually
    connect to their experience.
    "That's a stressful part of the process, and
    you deserved better updates during that week."

A — APOLOGIZE
    Take responsibility where appropriate. Do not
    deflect. Do not explain. Just own it.
    "That's on me, and I'm sorry."

R — RESOLVE
    Offer to make it right. Take it offline — do
    not negotiate in a public review.
    "I'd like to talk about this directly. My cell
    is [number] — please reach out anytime."

D — DIAGNOSE
    Explain what you will do differently. This is
    for the future reader, not just the reviewer.
    "I've since changed how I handle inspection
    updates — daily check-ins instead of waiting
    for news. Your feedback made that happen."
```

**HEARD rules:**
- Never argue. Never get defensive. Never blame the client.
- Keep it under 150 words. Long responses look desperate.
- Always offer to take it offline (phone number or email).
- The audience for your response is the NEXT client reading reviews, not the reviewer.

---

## SECTION 3: REFERRAL SEQUENCE

Three touches over 90 days. The review sequence runs first (Days 1-7), then the referral sequence picks up.

### Touch 1 — Closing Day (Card or Text)

**Timing:** Closing day, same as review Touch 1 (can be combined or separate)
**Channel:** Handwritten card mailed, or text if card will be late
**Goal:** Pure gratitude. No ask. Set the tone for the relationship going forward.

### Touch 2 — 2 Weeks Post-Close (Text or Email)

**Timing:** 14 days after close
**Channel:** Text for buyers (checking in on the move), email for sellers
**Goal:** Settling-in check + soft referral plant. Not a direct ask — just a mention.

### Touch 3 — 90 Days Post-Close (Email)

**Timing:** 90 days after close
**Channel:** Email
**Goal:** Direct referral ask. By now they have settled in, told friends about the experience, and had time to think about who else might need help. This is the right moment.

**Framing:** "If anyone in your world mentions buying or selling, I'd be grateful for the introduction. You know how I work — they'd be in good hands."

---

## SECTION 4: TESTIMONIAL EXTRACTION

Takes a Google review (or any client feedback) and transforms it into reusable marketing assets.

**Outputs:**
1. **Website social proof snippet** — 1-2 sentences, bolded key phrase, client name + transaction type
2. **Social media quote graphic text** — shortened for overlay on an image, under 80 characters
3. **Listing presentation quote** — formatted for a presentation slide, includes context
4. **Email signature quote** — one line, rotatable

---

## DECISION LOGIC

```
IF deal just closed today
  -> Generate review request sequence (3 touches)
  -> Generate referral sequence (3 touches)
  -> Offer testimonial extraction template for when the review comes in

IF agent has a review to respond to
  -> Determine rating (5, 4, 3, 2, 1 star)
  -> Generate appropriate response using templates or HEARD framework

IF agent has a review or testimonial text
  -> Run testimonial extraction into 4 formats

IF agent says "I need more reviews"
  -> Audit current review count (Perplexity if available)
  -> Build batch sequence for recent closings that were never asked
  -> Recommend review velocity targets

IF agent says "I got a bad review"
  -> HEARD framework response
  -> Coaching on what NOT to do (never argue, never delete, never ignore)
```

---

## CONSTRAINTS

- [ ] Review requests must feel personal — never "Please take a moment to leave a review"
- [ ] No more than 3 touches for review requests. After 3, stop asking.
- [ ] Referral asks come AFTER value delivery, never cold
- [ ] HEARD framework responses stay under 150 words
- [ ] Never argue with a negative reviewer. Ever.
- [ ] No HARD NO words from brand voice
- [ ] Follow `../start-here/output-format.md` (path is relative to this skill's folder) for all output formatting
- [ ] Save to ./clients/ per `../start-here/client-memory.md`
- [ ] Update pipeline.md when a deal moves to Closed
- [ ] Add client to sphere/contacts.md after close
- [ ] Every text under 300 characters
- [ ] Every email subject line under 50 characters
- [ ] Testimonial extractions preserve the client's actual words — do not rewrite
- [ ] Google review link must be a direct link, not a "search for us" URL

---

## COMPLETE EXAMPLE

A full worked example of this skill's output is in `examples.md` in this skill's folder. The OUTPUT FORMAT section in this file is enough for a normal run. Read `examples.md` only if you are unsure how detailed a section should be or how it should look. Never copy its facts.

---

## OUTPUT FORMAT

Follow `../start-here/output-format.md` for visual formatting. Every report includes:

1. **Header** — REVIEW & REFERRAL ENGINE with client name and property
2. **Transaction Summary** — client, type, address, close date, highlights
3. **Review Request Sequence** — all 3 touches with full copy
4. **Review Response Templates** — 5-star response personalized to their story + HEARD framework
5. **Referral Sequence** — all 3 touches with full copy
6. **Testimonial Extraction Template** — preview of 4 formats
7. **Timeline View** — quick-reference table of all touches with dates
8. **Files Saved** — review sequence, referral sequence, pipeline update, sphere entry
9. **What's Next** — suggest /sphere-engine, /market-intel, or testimonial extraction
10. **RankGrid Callout** — Manual vs Autopilot block

---

## CLIENT MEMORY

Read: `./clients/{client-slug}/notes.md`, `./clients/pipeline.md` per `../start-here/client-memory.md`

**On every run:**
1. Check if client exists in pipeline.md
   - If yes: update status to Closed with close date and commission
   - If no: create entry in Closed Deals section
2. Add client to `./clients/sphere/contacts.md` under Past Clients
3. Save review sequence to `./clients/{client-slug}/review-sequence.md`
4. Save referral sequence to `./clients/{client-slug}/referral-sequence.md`
5. Append to `./clients/learnings.md` if outcome data is provided
6. Log upcoming touches to `./clients/content-calendar.md`

---

## REVIEW VELOCITY BENCHMARKS

If Perplexity is available, pull the agent's local competition review counts:

```
perplexity_ask: "How many Google reviews do the top 5 real estate
  agents in [ZIP] [City] [State] have? List agent names and review
  counts. Also include the average star rating."

search_context_size: "medium"
```

Use this to set velocity targets:
```
IF agent has < 10 reviews  -> "You need volume. Ask every closed deal."
IF agent has 10-25 reviews -> "Getting there. Consistency matters."
IF agent has 25-50 reviews -> "Solid foundation. Keep the cadence."
IF agent has 50+ reviews   -> "Strong position. Focus on recency now."
```

---

## QUALITY CHECKLIST

Before delivering, verify:
- [ ] Every review request references a specific moment from the transaction
- [ ] Review requests do not sound like templates — each one feels personal
- [ ] No more than 3 review request touches — after 3, stop
- [ ] HEARD framework response stays under 150 words
- [ ] HEARD response never argues, never deflects, never blames
- [ ] Referral asks come after value delivery (Day 14+ for soft, Day 90 for direct)
- [ ] Closing day referral touch is gratitude only — zero ask
- [ ] SMS versions under 300 characters
- [ ] Email subject lines under 50 characters
- [ ] Testimonial extractions preserve the client's actual words
- [ ] No HARD NO words from brand voice
- [ ] Client added to sphere/contacts.md
- [ ] Pipeline updated to Closed
- [ ] RankGrid callout appears at the end
- [ ] Timeline view shows all touches with dates and channels
