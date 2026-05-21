# growth-funnel-ai

A Claude Code plugin that connects Meta Ads and Microsoft Clarity to identify funnel bottlenecks, generate copy variants using proven frameworks, and structure A/B tests — all from your terminal.

An open-source example of what's possible when you combine Claude Code with live marketing data. Fork it, adapt it, or use it as a reference for building your own Claude Code plugins.

---

## The problem it solves

Most growth teams have the data. Meta Ads Manager shows you CTR and CPA. Clarity shows you rage clicks and scroll depth. But the data lives in separate tabs, synthesis happens in a Google Doc once a month, and the copy that gets written is disconnected from what the data actually says.

This plugin closes the loop: it pulls live data from both sources, correlates the signals, and produces a ranked diagnosis of where your funnel is leaking — then generates copy variants that directly address each bottleneck.

---

## What it does

| Command | What it does |
|---------|-------------|
| `/funnel:setup` | Connect Meta Ads and Clarity (MCP or API key), set your default URL |
| `/funnel:analyze` | Pull 30 days of data, identify bottlenecks ranked by revenue impact |
| `/funnel:copy-variants` | Generate 3 copy variants for a bottleneck using AIDA, PAS, or Before/After/Bridge |
| `/funnel:ab-setup` | Structure the A/B test: control vs. variant, success metric, required sample size |
| `/funnel:report` | Weekly performance report — what changed, why, and what to do next |

### The workflow

```
/funnel:analyze
  → identifies: "Hero headline has 28% scroll depth and 1.1% CTR on the Meta ad driving to it"
  → diagnosis: "Ad promise ≠ page headline. PAS framework recommended."

/funnel:copy-variants 1
  → generates 3 variants for the hero section: AIDA / PAS / Before-After-Bridge
  → offers: generate full HTML page, upload via FTP, or create Meta campaign draft

/funnel:ab-setup "hero headline — control vs. PAS variant"
  → defines the test, calculates sample size, sets decision date
  → prevents early stopping and p-hacking

/funnel:report
  → weekly: what moved, what caused it, 3 specific actions for next week
  → automate with: /loop 10080m /funnel:report
```

---

## How it connects to your tools

The plugin works in two modes for each integration:

**MCP mode** (recommended): If you have a Meta or Clarity MCP server running, Claude calls it directly. No manual data fetching.

**API key mode**: Add your credentials to `.env`. Claude makes the API calls via the Meta Graph API and Clarity REST API.

Both modes are detected automatically. See [mcp-setup.md](mcp-setup.md) for configuration.

**Applying changes** works at whatever automation level you have:
- Generate a new HTML landing page and upload manually
- Auto-deploy via FTP if `FTP_HOST` is configured in `.env`
- Create a Meta campaign draft via Meta MCP/API (requires user confirmation before submitting)
- Output copy for manual application if you're on a CMS with no API

---

## Installation

### Option A — Claude Code CLI

```bash
# 1. Clone the repo
git clone https://github.com/maikonsch/growth-funnel-ai.git
cd growth-funnel-ai

# 2. Add as a local marketplace
claude plugin marketplace add .

# 3. Install the plugin
claude plugin install growth-funnel-ai@growth-funnel-ai

# 4. Set up credentials
cp .env.example .env
# Edit .env with your API keys

# 5. Run setup
# In Claude Code: /funnel:setup
```

### Option B — Claude Cowork

1. Download this repo as a ZIP (GitHub → Code → Download ZIP)
2. In Cowork → Plugins → **+** → Upload plugin → drag the ZIP
3. Run `/funnel:setup`

---

## Credentials

Copy `.env.example` to `.env` and fill in your keys:

```
META_ACCESS_TOKEN=         # From Meta Developer Tools
META_AD_ACCOUNT_ID=        # format: act_XXXXXXXXXX
CLARITY_PROJECT_ID=        # From Clarity project URL
CLARITY_API_TOKEN=         # From Clarity Settings → API
FTP_HOST=                  # Optional: for auto-deploy
DEFAULT_FUNNEL_URL=        # The page you're optimizing
```

See [mcp-setup.md](mcp-setup.md) for detailed instructions including how to get each key and how to renew expired Meta tokens.

---

## Architecture

```
growth-funnel-ai/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── skills/
│   ├── setup/SKILL.md           # /funnel:setup
│   ├── analyze/SKILL.md         # /funnel:analyze
│   ├── copy-variants/SKILL.md   # /funnel:copy-variants
│   ├── ab-setup/SKILL.md        # /funnel:ab-setup
│   └── report/SKILL.md          # /funnel:report
└── shared/references/
    ├── prerequisites.md          # Integration detection logic
    ├── copywriting-frameworks.md # AIDA, PAS, Before/After/Bridge, 4Ps
    ├── meta-kpis.md              # What each Meta metric signals
    └── clarity-signals.md        # How to read rage clicks, scroll depth, etc.
```

Each skill is a plain Markdown file that instructs Claude on what data to pull, how to interpret it, and what to output. No compiled code. The shared references act as a persistent knowledge base that all skills draw from, keeping diagnosis logic consistent.

---

## Extending this plugin

This is designed to be forked and extended. Common additions:

- **Add a new skill:** create `skills/your-skill/SKILL.md`, follow the same structure
- **Add a new integration:** document it in `shared/references/prerequisites.md` with MCP + API key detection
- **Add a new copywriting framework:** add it to `shared/references/copywriting-frameworks.md` — all skills pick it up automatically
- **Connect a CMS:** add CMS API calls to the deploy section of `copy-variants/SKILL.md`

---

## About

Built by [Mike](https://github.com/maikonsch) to demonstrate what's possible when you bring Claude Code into a real growth workflow — connecting live ad data, behavioral analytics, and copywriting frameworks into a single automated loop.

The architecture is deliberately transparent: every decision made by Claude is traceable to a specific framework in `shared/references/`. This makes it auditable, extensible, and easy to debug when the AI produces something unexpected.

MIT License. Fork freely.
