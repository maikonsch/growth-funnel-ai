---
name: setup
description: One-time setup — connect Meta Ads and Clarity, configure your funnel URL
argument-hint: "'check' to re-verify connections without re-running setup"
---

# Setup Skill

One-time onboarding that ensures all integrations are connected before using the other skills.

## Quick Start

- `/funnel:setup` — full setup (checks what's missing, does only what's needed)
- `/funnel:setup check` — re-verify connections without re-running setup

---

## Workflow

### Step 0: Check existing configuration

If `$ARGUMENTS` is "check", jump to Step 4 (verification) and skip the interactive steps.

Check what's already configured:
- Is `META_ACCESS_TOKEN` set and non-empty?
- Is `META_AD_ACCOUNT_ID` set and non-empty?
- Is `CLARITY_API_TOKEN` and `CLARITY_PROJECT_ID` set?
- Is `DEFAULT_FUNNEL_URL` set?
- Are any Meta MCP tools (`mcp__meta__*`) available?
- Are any Clarity MCP tools (`mcp__clarity__*`) available?

Skip any step where the configuration already exists and is valid.

### Step 1: Meta Ads connection

If Meta is not connected, present both options:

> **Connecting Meta Ads — choose your method:**
>
> **Option A — MCP (recommended for ongoing use):**
> Install a Meta MCP server and add it to `~/.claude/mcp-config.json`. See `mcp-setup.md` for the exact configuration. Once configured, restart Claude Code.
>
> **Option B — API token (simpler to start):**
> 1. Go to https://developers.facebook.com/tools/explorer/
> 2. Select your app (or create one at developers.facebook.com)
> 3. Click "Generate Access Token"
> 4. Request these permissions: `ads_read`, `ads_management`, `business_management`
> 5. Copy the token
> 6. Add it to your `.env` file: `META_ACCESS_TOKEN=your_token_here`
> 7. Also add your Ad Account ID: `META_AD_ACCOUNT_ID=act_XXXXXXXXXX`
>    (Find this in Meta Business Suite → Settings → Ad Accounts)
>
> **Important:** User Access Tokens expire every 60 days. When that happens, repeat steps 1-6.
> For non-expiring access, create a System User token in Meta Business Manager → Users → System Users.

Ask the user which option they're using and confirm when done.

### Step 2: Clarity connection

If Clarity is not connected, present both options:

> **Connecting Microsoft Clarity — choose your method:**
>
> **Option A — MCP:**
> If you have a Clarity MCP server configured, it will be detected automatically. See `mcp-setup.md`.
>
> **Option B — API token:**
> 1. Go to https://clarity.microsoft.com
> 2. Select your project (or create one)
> 3. Go to Settings → API
> 4. Generate an API token
> 5. Copy your Project ID from the URL: clarity.microsoft.com/projects/view/**YOUR_PROJECT_ID**/
> 6. Add both to your `.env`:
>    `CLARITY_PROJECT_ID=your_project_id`
>    `CLARITY_API_TOKEN=your_token`
>
> Clarity is recommended but not required. You can proceed with Meta data only.

### Step 3: Default funnel URL

Ask:
> "What's the main URL you want to analyze? This is the landing page or funnel entry point you want to optimize."

Save it as `DEFAULT_FUNNEL_URL` in `.env`. They can override it per-run with `/funnel:analyze https://yourpage.com`.

### Step 4: Verify connections

Run a live check on each configured integration:

**Meta check:** Make a lightweight API call (e.g., fetch the ad account name) to confirm the token is valid. If it fails with a 401 error, the token has expired — show the renewal instructions from `shared/references/prerequisites.md`.

**Clarity check:** Make a lightweight API call to confirm the project ID and token are valid.

Report results:
```
✓ Meta Ads connected — account: [account name]
✓ Microsoft Clarity connected — project: [project name]
✓ Default funnel URL: [url]

Ready. Available commands:
  /funnel:analyze         → pull data and identify bottlenecks
  /funnel:copy-variants   → generate copy variants for a bottleneck
  /funnel:ab-setup        → structure an A/B test
  /funnel:report          → generate a weekly performance summary
```

Or if something failed:
```
✗ Meta Ads — token expired. [renewal instructions]
✓ Microsoft Clarity connected
⚠ Default funnel URL not set — you'll need to pass a URL to each command
```
