<p align="center"><img src="assets/logo.png" width="96" height="96" alt="Rankglass"></p>

# Rankglass MCP server

App Store and Google Play ASO data in the AI app you already use. Connect Claude, ChatGPT, Cursor, Codex or any MCP client to your [Rankglass](https://rankglass.com) workspace and ask which keywords dropped this week, where your app ranks in each country, what your competitors rank for and changed, and what to fix in your listing first. The assistant answers from the ranks Rankglass checked, not from memory.

- **Server URL:** `https://app.rankglass.com/api/mcp`
- **Transport:** Streamable HTTP (remote, hosted by Rankglass)
- **Auth:** OAuth 2.1 with dynamic client registration. You sign in with your Rankglass account in the browser, pick a workspace and allow it; no API key. Clients that can't sign in can send a workspace API key instead.
- **Access:** read-only. No tool changes your workspace or starts paid work.
- **Plan:** MCP and API access come with the Starter, Pro and Agency plans ([pricing](https://rankglass.com/pricing)).
- **Registry:** [`com.rankglass/rankglass`](https://registry.modelcontextprotocol.io/v0/servers?search=com.rankglass) in the official MCP Registry
- **Docs:** https://rankglass.com/mcp

This repository holds the listing metadata and setup instructions. The server itself is hosted by Rankglass; there is nothing to install or run.

## Tools

| Tool | What it does |
| --- | --- |
| `list_apps` | Your apps, their stores, tracked countries, keyword counts and this week's headline numbers |
| `get_keyword_rankings` | Every tracked keyword of an app in one store and country: rank, 7-day change, best rank, estimated searches, difficulty and competitors' ranks |
| `get_rank_changes` | The biggest gains and losses over the last 1 to 29 days, and keywords that entered or left the top 10 |
| `get_competitors` | Followed competitors with ratings, head-to-head keyword counts and keyword gaps |
| `get_competitor_keywords` | The keywords a competitor ranks for in one country, with searches, difficulty and both ranks |
| `get_competitor_insights` | A competitor's store facts, chart ranks, estimated downloads and revenue ranges, and what its reviewers say |
| `get_competitor_growth` | How a competitor gets its users: ads, social accounts, creators, store search and website, with estimated ranges |
| `get_store_page_changes` | Recent title, subtitle, description, screenshot, version and release note changes for your app and competitors |
| `get_aso_score` | Your 0–100 ASO score for a store and country, the checks behind it and quick keyword wins |
| `get_weekly_brief` | Your app's latest weekly brief: what changed, the likely reasons and what to do next |
| `get_keyword_game_plan` | The latest game plan for a tracked keyword: a goal rank and up to five steps |

Every tool declares `readOnlyHint: true`, `destructiveHint: false` and `openWorldHint: false`.

## Connect

You need a Rankglass account on a plan with API access, as a workspace owner or admin. [Sign up](https://app.rankglass.com/signup).

### Claude (claude.ai and desktop)

1. Open **Customize → Connectors**, click **+ Add**, then **Add custom connector**.
2. Name it Rankglass, paste `https://app.rankglass.com/api/mcp` and click **Continue**. Under **OAuth client**, choose **Register automatically**, then **Add**.
3. Sign in with your Rankglass account, pick the workspace and click **Allow**.
4. In a chat, open **+ → Connectors** and make sure Rankglass is on.

### ChatGPT

1. On chatgpt.com, go to **Plugins**. Adding your own MCP server depends on your plan; on a work account your admin may need to allow it.
2. Click **+**, choose **Add custom MCP server**, name it Rankglass, paste the server URL and pick **OAuth**. Accept the warning, click **Create as a plugin** and install it.
3. Sign in with your Rankglass account, pick the workspace and click **Allow**. In a chat, type **@** and pick Rankglass.

### Claude Code

```bash
claude mcp add --transport http --scope user rankglass https://app.rankglass.com/api/mcp
```

Then run `/mcp` in Claude Code and sign in.

### Codex

```bash
codex mcp add rankglass --url https://app.rankglass.com/api/mcp
codex mcp login rankglass
```

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rankglass": { "url": "https://app.rankglass.com/api/mcp" }
  }
}
```

Then click **Connect** next to Rankglass in Cursor's MCP settings.

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "rankglass": { "type": "http", "url": "https://app.rankglass.com/api/mcp" }
  }
}
```

### Clients that can't sign in

Send a workspace API key (Rankglass → Settings → Workspace → API & MCP) as `Authorization: Bearer YOUR_API_KEY`, or as `x-api-key`. The same key works for the [REST API](https://rankglass.com/mcp#rest-api).

### OpenClaw and other agents with skills

The [`skills/rankglass`](skills/rankglass/SKILL.md) skill tells the agent how to connect the server and use its tools.

## Limits

Each connected app and each key can make 60 requests a minute and 2,000 a day, shared by the MCP server and the REST API.

## Privacy and support

- Privacy policy: https://rankglass.com/legal/privacy-policy (see "Connected AI apps")
- Terms: https://rankglass.com/legal/terms
- Disconnect an app any time in Rankglass under Settings → Workspace → API & MCP → Connected apps
- Support: hi@rankglass.com

## License

The contents of this repository (docs and listing metadata) are MIT licensed. The Rankglass service is proprietary.
