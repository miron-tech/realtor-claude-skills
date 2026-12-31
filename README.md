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

### Step 1: Install Claude Code

macOS, Linux, or WSL:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Claude Code needs a paid Claude plan (Pro, Max, Team, or Enterprise) or an Anthropic API key. The free Claude plan does not include it. Other install options are in the [official setup guide](https://code.claude.com/docs/en/setup).

### Step 2: Install the skills

Make a folder to work from and start Claude Code inside it. Your saved work goes in `./clients/` inside that folder.

```bash
mkdir -p ~/Documents/my-real-estate
cd ~/Documents/my-real-estate
claude
```

Inside Claude Code, run these two commands, one at a time:

```
/plugin marketplace add miron-tech/realtor-claude-skills
/plugin install realtor@rankgrid-realtor
```

Restart Claude Code (type `/exit`, then `claude` again). Type `/realtor` and you'll see every skill: `/realtor:lead-recon` and the rest. You can also just ask in plain English and Claude picks the right one.

To get new skills and fixes later, run `/plugin marketplace update rankgrid-realtor`.

**Prefer to copy the files yourself?** Clone the repo and copy the `.claude` folder and `CLAUDE.md` into your working folder:

```bash
git clone https://github.com/miron-tech/realtor-claude-skills.git
cp -r realtor-claude-skills/.claude realtor-claude-skills/CLAUDE.md ~/Documents/my-real-estate/
```

Already have a `CLAUDE.md` there? Paste ours at the bottom of yours instead of overwriting it. Copied skills show up without the `realtor:` prefix (`/lead-recon`).

### Step 3: Start using it

```bash
cd ~/Documents/my-real-estate
claude
```

Then tell Claude what you need:

```
Run lead recon on 4821 Cedar Ln, Dallas TX 75214
Pull comps for my listing appointment at 742 Oakwood Dr, Plano TX
Build a follow-up sequence for my cold seller lead
What should I post on social media this week?
```

Use your own addresses and details. The ones here only show the format.

### What you get with no API keys

Every skill works with just Claude Code. Market data, school ratings, neighborhood info, and local events come from built-in web search. Redfin and Zillow block the built-in reader, so exact property details (beds, baths, sqft, year built) come from you, or from Firecrawl if you add it. Anything Claude couldn't confirm is marked **(unverified)**.

### Optional upgrades

Two API keys make the data faster and more complete: Perplexity (market data, schools, neighborhood intel) and Firecrawl (property details from Redfin and Zillow). The skills use them automatically once they're connected. Add them from your terminal (`--scope user` makes them available in every folder):

```bash
claude mcp add --scope user perplexity -e PERPLEXITY_API_KEY=your-key-here -- npx -y @perplexity-ai/mcp-server
claude mcp add --scope user firecrawl -e FIRECRAWL_API_KEY=your-key-here -- npx -y firecrawl-mcp
```

Get keys at [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) (prepaid credits, about $5 to start) and [firecrawl.dev](https://www.firecrawl.dev/) (free tier). Restart Claude Code, then type `/mcp` to check they're connected. You need [Node.js](https://nodejs.org/) installed for `npx`.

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
