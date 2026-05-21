---
name: analyze
description: Pull Meta Ads + Clarity data and identify your top funnel bottlenecks ranked by revenue impact
argument-hint: "optional URL to analyze (defaults to DEFAULT_FUNNEL_URL)"
---

# Funnel Analyze Skill

Pulls live data from Meta Ads and Microsoft Clarity, correlates the signals, and produces a ranked bottleneck report with specific, actionable recommendations.

## Quick Start

- `/funnel:analyze` — analyze your default funnel URL
- `/funnel:analyze https://yourpage.com` — analyze a specific URL

---

## Workflow

### Step 0: Check prerequisites

Follow `shared/references/prerequisites.md` to detect which integrations are available (MCP vs. API key vs. not connected).

Determine the target URL: use `$ARGUMENTS` if provided, else use `DEFAULT_FUNNEL_URL`. If neither exists, ask the user for the URL.

If Meta is not connected, stop and show the Meta setup message. Clarity is recommended but not blocking — if unavailable, continue with a warning and note which signals will be missing.

### Step 1: Pull Meta Ads data

Pull the last 30 days of data for campaigns/ad sets driving traffic to the target URL (or the top-spending campaigns if URL filtering isn't available).

Collect:
- Impressions, Reach, Frequency
- CTR (Link Click-Through Rate)
- CPM
- Landing Page Views and Landing Page View Rate
- Conversions and Conversion Rate
- CPA (Cost per conversion)
- ROAS (if purchase events are tracked)
- Hook Rate (ThruPlay / Impressions × 100, for video ads)
- Top 3 best-performing ad creatives by CTR
- Top 3 worst-performing ad creatives by CPA

**If using MCP mode:** call the appropriate `mcp__meta__*` tools to fetch this data.

**If using API mode:** make the following Meta Graph API call:
```
GET https://graph.facebook.com/v19.0/{ad_account_id}/insights
?fields=impressions,reach,frequency,ctr,cpm,actions,action_values,cost_per_action_type,spend,landing_page_views
&date_preset=last_30d
&level=campaign
&access_token={META_ACCESS_TOKEN}
```

Parse the response and organize by campaign.

### Step 2: Pull Clarity data

Pull data for the target URL from the last 30 days.

Collect:
- Session count
- Average scroll depth
- Bounce rate
- Rage click count and which elements are being rage-clicked
- Dead click hotspots
- Top exit pages within the funnel
- Average session duration

**If using MCP mode:** call the appropriate `mcp__clarity__*` tools.

**If using API mode:** call the Clarity API:
```
GET https://www.clarity.ms/api/v1/projects/{CLARITY_PROJECT_ID}/metrics
Authorization: Bearer {CLARITY_API_TOKEN}
```

Parse the behavioral signals.

### Step 3: Correlate and diagnose

Apply the diagnosis logic from `shared/references/meta-kpis.md` and `shared/references/clarity-signals.md`.

For each signal pair, identify which stage of the funnel is leaking:

```
Ad (Meta) → Landing Page (Clarity) → Conversion
```

Produce a ranked list of bottlenecks. Rank by: **estimated revenue impact** (not just severity). A 1% CTR improvement on a $10k/month ad spend is worth more than fixing a rage click on a low-traffic page.

### Step 4: Output the analysis report

Format:

```
## Funnel Analysis — [URL] — [date range]

### Data summary
Meta: $X spent | X impressions | X CTR | X conversions | $X CPA
Clarity: X sessions | X% avg scroll depth | X% bounce | X rage-click locations

---

### Top bottlenecks (ranked by revenue impact)

#### #1 — [Bottleneck title] — Est. impact: $X/month
**Signal:** [What the data shows — be specific with numbers]
**Diagnosis:** [What this means per the frameworks in meta-kpis.md / clarity-signals.md]
**Recommended fix:** [Specific action — not vague advice]
**How to test it:** [What to change, what metric to watch, over what timeframe]

#### #2 — [...]
...

---

### What's working (don't break it)
- [Ad creative / audience / page section performing above benchmark]

---

### Next step
Run `/funnel:copy-variants` to generate copy variants targeting bottleneck #1.
Run `/funnel:ab-setup` to structure the test.
```

Keep the report under one screen of reading. If the user wants more detail on any bottleneck, they can ask.
