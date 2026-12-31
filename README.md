# Real Estate Agent Claude Skills

AI skills that turn [Claude Code](https://claude.ai/claude-code) into your real estate business assistant. Research leads in seconds, pull live comps, generate listing marketing, build follow-up sequences, and run your sphere program — all from the terminal.

**Built by [RankGrid](https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=realtor-readme)**

---

## Featured Skills

### Lead Recon

A lead comes in. You need to respond fast and sound like you already know the property. Lead Recon does the research in 60 seconds — property data, area context, motivation scoring, and a personalized speed response ready to send.

**What it pulls:**
- Property details (beds, baths, sqft, lot size, year built, tax data)
- Area context (schools, walkability, neighborhood trends)
- Market snapshot for the ZIP code
- Owner motivation signals
- Lead score with reasoning
- Speed response script (text, email, or phone)

**Two modes:**
- **Fast Mode** (60 seconds) — Perplexity-only. Enough to respond immediately.
- **Deep Mode** (3-5 minutes) — Adds Firecrawl scraping from Redfin/Zillow for verified property data, photos, and price history.

```
You: "New Zillow lead — 4821 Cedar Ln, Dallas TX 75214"
Claude: [Property data, area context, lead score, speed response ready to send]
```

---

### Comp Crusher

Pull live comparable sales, make smart adjustments, and build a 3-tier pricing strategy with a seller net sheet. Everything you need for a pricing conversation — backed by data, not gut feel.

**What it produces:**
- 5-6 comparable sales with adjustments (lot size, condition, upgrades, location)
- Transparent adjustment math (every number explained)
- Relevance scoring for each comp
- 3-tier pricing strategy (Aggressive, Market, Aspirational)
- Seller net sheet for each tier
- Market context overlay

**Data sources:**
- Firecrawl scrapes Redfin for verified comp data
- Perplexity pulls market context for the ZIP
- Adjustments follow documented formulas — no black-box math

```
You: "Pull comps for my listing appointment at 742 Oakwood Dr"
Claude: [5 comps with adjustments, 3-tier pricing, seller net sheet]
```

---

## All 12 Skills

| Skill | What It Does |
|-------|-------------|
| **Lead Recon** | Research any lead in 60 seconds — property data, area context, motivation score, speed response |
| **Comp Crusher** | Live comps, smart adjustments, 3-tier pricing strategy, seller net sheet |
| **Nurture Coach** | 7-touch follow-up sequences with exact scripts for text, email, phone, video, social DM |
| **Listing Arsenal** | One address → 25+ marketing assets (MLS descriptions, social posts, emails, open house promos) |
| **Listing Presentation** | Data-driven listing presentation with comps, marketing plan, and net proceeds |
| **Open House Machine** | Full open house campaign — pre-event promos, day-of scripts, post-event follow-up |
| **Market Intel** | Weekly market reports + 7-platform social content from one ZIP code |
| **Neighborhood Dominator** | Own a ZIP code — area guide, SEO pages, 12-month content calendar |
| **Prospector** | Expired listing, FSBO, and circle prospecting — research + scripts in 2 minutes |
| **Sphere Engine** | 12-month touch calendar for past clients and sphere of influence |
| **Review Engine** | Post-close review requests, review responses, referral sequences |
| **Investment Analyzer** | Cash flow, cap rate, cash-on-cash, BRRRR analysis, deal scorecard |

---

## How It Works

You talk to Claude normally. The orchestrator detects what you need and routes to the right skill.

```
You: "I just got a lead at 4821 Cedar Ln, Dallas TX 75214"
Claude: [Runs Lead Recon → property data, area context, lead score, speed response]

You: "Pull comps for my listing appointment Thursday"
Claude: [Runs Comp Crusher → 5 comps, 3-tier pricing, seller net sheet]

You: "They went cold, haven't heard back in 2 weeks"
Claude: [Runs Nurture Coach → 7-touch follow-up sequence with exact scripts]

You: "We signed the listing, need marketing"
Claude: [Runs Listing Arsenal → 25+ assets: MLS, social, email, open house]

You: "What should I post this week?"
Claude: [Runs Market Intel → full content package for 7 platforms]
```

Skills chain together automatically. Lead Recon feeds Comp Crusher. Comp Crusher feeds Listing Presentation. Each skill passes only the data the next one needs.

---

## Setup

### 1. Install Claude Code

macOS, Linux, or WSL:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Claude Code needs a paid Claude plan (Pro, Max, Team, or Enterprise) or an Anthropic API key. The free Claude plan does not include it. Other install options are in the [official setup guide](https://code.claude.com/docs/en/setup).

### 2. Clone This Repo

```bash
git clone https://github.com/miron-tech/realtor-claude-skills.git
cd realtor-claude-skills
```

The tools install as real Claude Code skills in `.claude/skills/`. Start Claude Code in the folder and type `/` to see them (`/start-here` and the rest), or just ask in plain English and Claude picks the right one.


### 3. Connect Data Sources (Recommended)

The skills work best with live data. Add these MCP servers from your terminal. `--scope user` makes them available in every project.

**Perplexity** (market data, schools, neighborhood intel):
```bash
claude mcp add --scope user perplexity -e PERPLEXITY_API_KEY=your-key-here -- npx -y @perplexity-ai/mcp-server
```
Get a Perplexity API key at [perplexity.ai](https://www.perplexity.ai/)

**Firecrawl** (property data from Redfin/Zillow):
```bash
claude mcp add --scope user firecrawl -e FIRECRAWL_API_KEY=your-key-here -- npx -y firecrawl-mcp
```
Get a Firecrawl API key at [firecrawl.dev](https://www.firecrawl.dev/)

Run `claude mcp list` to confirm they're connected. Prefer per-project setup? Use `--scope project` instead, which writes a `.mcp.json` file in the repo (it's in `.gitignore` so your keys stay local).

### 4. Start Using It

```bash
cd realtor-claude-skills
claude
```

Then tell Claude what you need:
- "Run lead recon on 4821 Cedar Ln, Dallas TX 75214"
- "Pull comps for my listing appointment at 742 Oakwood Dr"
- "Build a follow-up sequence for my cold seller lead"
- "What should I post on social media this week?"

---

## What You Need vs What's Optional

| Connection | What It Powers | Without It |
|------------|---------------|------------|
| **Perplexity** | Live market data, school ratings, area context | Skills still work but use manual input instead of live data |
| **Firecrawl** | Property data scraping from Redfin/Zillow | You provide property details manually |
| **Notion** | Pipeline tracking, content calendar | Skills use local `./clients/` directory instead |
| **Playwright** | Browser automation for MLS/county sites | Manual lookups |

**Minimum setup:** Clone the repo and start Claude. Everything works with manual input. Add Perplexity + Firecrawl for live data.

---

## How Skills Work Together

Skills chain automatically. Each step feeds data to the next.

```
Lead comes in
  → Lead Recon (research + speed response)
  → Nurture Coach (follow-up sequences)

Seller lead path
  → Comp Crusher (pricing + comps)
  → Listing Presentation (win the appointment)
  → Listing Arsenal (25+ marketing assets)
  → Open House Machine (full event campaign)

Weekly marketing
  → Market Intel (content for 7 platforms)
  → Neighborhood Dominator (long-term positioning)

Deal closes
  → Review Engine (5-star reviews + referrals)
  → Sphere Engine (keep them forever)

Pipeline thin
  → Prospector (expired, FSBO, circle prospecting)

Investor client
  → Investment Analyzer (cash flow + deal scorecard)
```

---

## Client Data

Everything persists in a local `./clients/` directory:

```
./clients/
  pipeline.md                    ← Active leads + listings
  content-calendar.md            ← Upcoming content tracked
  market-profiles/75214.md       ← Cached market data by ZIP
  smith-4821-cedar-ln/
    lead-recon.md                ← Research output
    comp-analysis.md             ← Pricing + comps
    nurture-sequence.md          ← Follow-up plan
    listing-assets/              ← Marketing materials
```

Market data is cached by ZIP code and reused across clients in the same area. The system gets smarter the more you use it.

---

## Want Autopilot?

These skills generate the strategy. You copy-paste and execute.

Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=realtor-readme

---

## License

MIT. See [LICENSE](LICENSE). Use it however you want.

---

Built by [Miron Briley](https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=realtor-readme) at RankGrid.
