# Prerequisites

Before running any skill, detect which integrations are available and adapt.

## Detection Order

### Meta Ads
1. Check if `mcp__meta__*` tools are available → **use MCP mode**
2. Else check if `META_ACCESS_TOKEN` env var is set → **use API mode**
3. Else → stop and show the Meta setup instructions below

### Microsoft Clarity
1. Check if `mcp__clarity__*` tools are available → **use MCP mode**
2. Else check if `CLARITY_API_TOKEN` and `CLARITY_PROJECT_ID` env vars are set → **use API mode**
3. Else → warn that Clarity data will be unavailable, ask user if they want to proceed with Meta data only

### FTP / Auto-deploy
1. Check if `FTP_HOST`, `FTP_USER`, `FTP_PASSWORD` are all set → **auto-deploy available**
2. Else → output files locally and prompt user to upload manually

---

## Failure Messages

### Meta not configured
> "Meta Ads is not connected. You have two options:
>
> **Option A — MCP (recommended):** Install the Meta MCP server and add it to your `~/.claude/mcp-config.json`. See `mcp-setup.md` for instructions.
>
> **Option B — API key:** Copy `.env.example` to `.env`, add your `META_ACCESS_TOKEN` and `META_AD_ACCOUNT_ID`, then restart Claude Code.
>
> To get a Meta token: go to https://developers.facebook.com/tools/explorer/, select your app, request `ads_read` + `ads_management` permissions, and generate a User Access Token. Tokens expire every 60 days."

### Meta token expired
> "Your Meta access token has expired (they last 60 days). To renew:
> 1. Go to https://developers.facebook.com/tools/explorer/
> 2. Select your app and generate a new User Access Token with `ads_read` + `ads_management`
> 3. Update `META_ACCESS_TOKEN` in your `.env` file (or update the env var in your MCP config)
> 4. Restart Claude Code and try again."

### Clarity not configured
> "Microsoft Clarity is not connected. You can still run the analysis using Meta data only, but behavioral signals (rage clicks, scroll depth, session recordings) will be missing.
>
> To connect Clarity: go to https://clarity.microsoft.com → Settings → API, generate an API token, and add `CLARITY_PROJECT_ID` and `CLARITY_API_TOKEN` to your `.env` file."

---

## Skill Requirements Matrix

| Skill | Meta | Clarity | FTP |
|-------|:----:|:-------:|:---:|
| `/funnel:setup` | — | — | — |
| `/funnel:analyze` | Required | Recommended | — |
| `/funnel:copy-variants` | Recommended | Recommended | Optional |
| `/funnel:ab-setup` | Recommended | — | — |
| `/funnel:report` | Required | Recommended | — |
