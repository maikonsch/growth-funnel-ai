# MCP Setup Guide

This plugin works with Meta Ads and Microsoft Clarity either through MCP servers (recommended) or direct API keys in `.env`. This guide covers the MCP approach.

---

## What is MCP?

MCP (Model Context Protocol) lets Claude call external tools and APIs directly during a conversation. Once configured, you don't need to manually fetch data — Claude pulls it automatically when you run `/funnel:analyze`.

---

## Option A: API keys (quickest to start)

1. Copy `.env.example` to `.env`
2. Fill in your keys (see comments in the file for where to get each one)
3. Restart Claude Code
4. Run `/funnel:setup check` to verify

No MCP installation needed.

---

## Option B: MCP servers

### Meta Ads MCP

Search for a Meta Ads MCP server on the Claude Code plugin marketplace or GitHub. A compatible server must expose tools that can:
- Fetch campaign/ad set insights by date range and ad account
- Create or update campaigns and ads

Once you have a Meta MCP server installed, add it to your `~/.claude/mcp-config.json`:

```json
{
  "mcpServers": {
    "meta": {
      "command": "npx",
      "args": ["-y", "your-meta-mcp-package"],
      "env": {
        "META_ACCESS_TOKEN": "your_token_here",
        "META_AD_ACCOUNT_ID": "act_XXXXXXXXXX"
      }
    }
  }
}
```

Replace `your-meta-mcp-package` with the actual package name of the MCP server you're using.

### Microsoft Clarity MCP

Add a Clarity MCP server to `~/.claude/mcp-config.json`:

```json
{
  "mcpServers": {
    "clarity": {
      "command": "npx",
      "args": ["-y", "your-clarity-mcp-package"],
      "env": {
        "CLARITY_PROJECT_ID": "your_project_id",
        "CLARITY_API_TOKEN": "your_token_here"
      }
    }
  }
}
```

---

## Renewing a Meta Access Token

Meta User Access Tokens expire every 60 days. When your token expires:

1. Go to https://developers.facebook.com/tools/explorer/
2. Select your app
3. Click **Generate Access Token**
4. Request permissions: `ads_read`, `ads_management`, `business_management`
5. Copy the new token
6. Update `META_ACCESS_TOKEN` in your `.env` or MCP config
7. Restart Claude Code
8. Run `/funnel:setup check` to verify

**Tip:** Use a System User token to avoid expiry. In Meta Business Manager → Users → System Users, create a system user and generate a non-expiring token with the same permissions.

---

## Verifying your setup

Run `/funnel:setup check` after any configuration change. It will report which integrations are connected and flag any authentication errors.
