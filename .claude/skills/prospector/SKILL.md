---
name: prospector
description: "Research expired listings, FSBOs, and circle prospecting opportunities with live data — then generate personalized outreach scripts for every channel. Use when the agent needs more listings, wants to prospect expireds/FSBOs, or just sold/listed a home and wants to canvas the neighborhood. Firecrawl analyzes why listings failed. Perplexity provides market context."
---

# /prospector -- Listing Opportunity Research + Outreach Scripts

> **Purpose:** The highest-conversion prospecting sources -- expired
> listings and FSBOs -- convert at 15-25% vs 2-3% for cold leads. But
> agents avoid them because the research takes 20-30 minutes per
> property. This does it in 2 minutes. One address in, a full outreach
> package out.

---

## TOOLS (all optional)

- **Firecrawl MCP** -- scrapes original listings from Redfin/Zillow/Realtor.com
- **Perplexity MCP** -- pulls market context, comps, and neighborhood data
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

Three modes, each producing a complete outreach package:

1. **EXPIRED** -- Researches why a listing did not sell, then generates
   outreach scripts that address the specific failure points
2. **FSBO** -- Analyzes a for-sale-by-owner listing for pricing accuracy,
   exposure gaps, and liability risks, then generates value-first scripts
3. **CIRCLE** -- Takes a just-sold or just-listed address and generates
   neighbor outreach (letters, door-knock scripts, social posts, radius emails)

Every mode outputs 5 outreach channels:
- Phone call script (with objection handling)
- Email template
- Text message
- Handwritten note template
- Video message script (30 seconds)

## WHAT THIS SKILL DOES NOT DO

- Does not provide seller contact information (phone, email) -- that
  requires paid skip trace services
- Does not guarantee listing data accuracy -- public records lag
- Does not access MLS directly
- Does not send messages -- it generates the scripts

---

## INPUTS

| Input | Required | Example |
|-------|----------|---------|
| Address | Yes | "4821 Cedar Ln, Dallas TX 75214" |
| Mode | Yes | "expired" or "fsbo" or "circle" |
| Agent name | Helpful | "Sarah Johnson" (personalizes scripts) |
| Additional context | Helpful | "Expired after 90 days" or "FSBO on Zillow at $450K" or "Just sold for $412K" |

---

## GOAL

- Primary: Give the agent a research-backed outreach package in
  2-3 minutes that would normally take 20-30 minutes of manual work
- Secondary: Increase listing conversion by leading with specific
  data and insights instead of generic "I can sell your home" pitches

---

## MODES

Pick the mode from the user's request (ask in one line if it's unclear), then read that mode's file in this skill's folder and follow it step by step:

| Mode | When | Read |
|------|------|------|
| EXPIRED | A listing expired or was withdrawn without selling | `mode-expired.md` |
| FSBO | The owner is selling it themselves | `mode-fsbo.md` |
| CIRCLE | A nearby home just sold or just listed, and you want the neighbors | `mode-circle.md` |

Only read the file for the mode you're running.

---

## COMPLETE EXAMPLE -- EXPIRED LISTING MODE

A full worked example of this skill's output is in `examples.md` in this skill's folder. The OUTPUT FORMAT section in this file is enough for a normal run. Read `examples.md` only if you are unsure how detailed a section should be or how it should look. Never copy its facts.

---

## CONSTRAINTS

- No words from the HARD NO list (`../start-here/output-format.md`)
- Never trash the previous agent -- show expertise, not criticism
- Every script must reference specific data from the analysis
- Phone scripts must include objection handling (minimum 3 objections)
- Text messages must be under 300 characters
- Handwritten notes must be under 5 sentences
- Video scripts must be under 35 seconds when read aloud
- Email templates must be 150-200 words
- FSBO net proceeds comparison must show real numbers, not percentages alone
- Circle prospecting must reference the specific trigger event
- All scripts must feel like a conversation, not a pitch
- Do not invent listing data -- if Firecrawl cannot find the listing,
  note what is missing and work with available data
- All output follows `../start-here/output-format.md`
- All saves follow `../start-here/client-memory.md`

---

## SAVE LOCATIONS

```
EXPIRED + FSBO:
  ./clients/prospecting/{address-slug}/
    expired-analysis.md    OR  fsbo-analysis.md
    outreach-scripts.md

CIRCLE:
  ./clients/prospecting/{trigger-address-slug}/
    circle-outreach.md

ALWAYS:
  ./clients/market-profiles/{zip}.md  (cache market data)
  ./clients/pipeline.md               (append prospect entry)
  ./clients/learnings.md              (append if outcome is known)
```

---

## PIPELINE ENTRY FORMAT

When adding a prospect to pipeline.md:

```
| Client | Address | ZIP | Stage | Source | Last Updated | Notes |
|--------|---------|-----|-------|--------|-------------|-------|
| [Owner if known] | 1847 Lakewood Blvd, Dallas TX | 75214 | Prospecting | Expired listing | 2026-03-08 | Listed 95 days at $699K, expired Jan 15. Overpriced by ~14%. Recommended relaunch $619-635K. |
```

Stage progression for prospects:
```
Prospecting -> Contacted -> Responded -> Listing Appointment -> Listed
```

---

## BATCH MODE

If the agent provides multiple addresses:

```
"Run these 5 expireds:
 1847 Lakewood Blvd
 2205 Abrams Rd
 4412 Swiss Ave
 1622 N Beacon St
 3301 Mockingbird Ln"
```

Run each property through the full analysis. At the end, add a
priority ranking:

```
  PROSPECT PRIORITY

  ★ 1847 Lakewood Blvd    Overpriced 14%, easy fix
  ★ 4412 Swiss Ave         Undermarketed, strong home
    2205 Abrams Rd         Condition issues, harder sell
    1622 N Beacon St       Relisted with same agent
    3301 Mockingbird Ln    Overpriced + condition issues

  Recommendation: Start with Lakewood Blvd and
  Swiss Ave -- highest probability of conversion.
```
