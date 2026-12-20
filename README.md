# Datamagnet MCP Server

[![Datamagnet MCP connector](https://glama.ai/mcp/connectors/co.datamagnet/datamagnet/badges/score.svg)](https://glama.ai/mcp/connectors/co.datamagnet/datamagnet)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-datamagnet-co-datamagnet-mcp-1bc78d90/badge.svg)](https://www.tensorblock.co/mcp/servers/github-datamagnet-co-datamagnet-mcp-1bc78d90)

Live LinkedIn people, company, post and job data, ICP search and job-change signals for AI agents, as a **hosted** MCP server.

```
https://mcp.datamagnet.co/mcp
```

- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (most clients sign in through the browser), or a Datamagnet API key as a bearer token
- **Official MCP Registry:** `co.datamagnet/datamagnet`
- **Pricing:** 10 free credits on signup, no credit card; tools cost the same credits as the [Datamagnet API](https://www.datamagnet.co/pricing/?utm_source=github&utm_medium=mcp_directory&utm_campaign=mcp_listing)

> This repository holds the server's public metadata and setup instructions. It contains no server source code: the server is hosted and maintained by Datamagnet, so there is nothing to install or run.

## What it does

Paste a LinkedIn profile, company, post or job URL and your assistant gets structured data fetched at request time, not from a stale snapshot. It can search for people and accounts that match an ideal customer profile using plain-language filters, pull the people who commented on or reacted to a post, and look up a company's funding history.

It also manages standing **signal monitors**: watch a list of champions for job changes, or find people engaging with posts about a topic, and Datamagnet notifies you by email or webhook. Write tools are annotated so clients ask before they run; deleting a monitor is marked destructive.

## Tools

| Tool | What it does | Credits |
|---|---|---|
| `get_person_profile` | A person's profile: name, headline, current role and company, location, experience, education | 1 (+2 per optional interest flag) |
| `get_person_activity` | What a person recently posted, commented on, reacted to or published | 10 |
| `get_company_profile` | Company profile: industry, headcount, HQ, specialties, recent updates | 1 (+10 insights, +5 funding) |
| `get_company_posts` | Posts from a company page, with engagement counts | 10 |
| `get_company_funding_rounds` | Funding history by domain: amount, round type, date | 5 |
| `get_job_details` | One job posting: title, description, location, seniority, applicants, hiring company | 1 (+1 hiring team) |
| `get_post` | One post by URL: author, text, media, engagement, publish time | 1 |
| `get_post_engagement` | People who commented on, reacted to or reposted a post | 10 per page |
| `search_people` | Find people matching an ICP, with plain-language filters | 10 per page |
| `search_companies` | Find accounts matching an ICP | 10 per page |
| `list_filter_values` | Every valid value for the ICP search filters | free |
| `suggest_filter_values` | Matching values for one filter (company, title, location, school…) | 1 |
| `create_signal` | Start a standing monitor (job change, new post, engagement…) | free |
| `list_signals` | List the account's monitors and their status | free |
| `list_signal_leads` | Leads found by the account's engagement monitors | free |
| `update_signal` | Change a monitor | free |
| `delete_signal` | Permanently delete a monitor (destructive) | free |
| `check_credits` | Current credit balance | free |

## Setup

**Claude (web, desktop, mobile):** Customize → Connectors → **Add custom connector**. Name it `Datamagnet`, paste `https://mcp.datamagnet.co/mcp`, then select **Add** → **Connect** and approve sign-in. Enable Datamagnet from the tools menu in a chat.

**Claude Code**
```bash
claude mcp add --transport http --scope user datamagnet https://mcp.datamagnet.co/mcp
# then run /mcp, select datamagnet, choose Authenticate
```

**ChatGPT (Developer mode: Plus, Pro, Business, Enterprise, Education):** create an app named `Datamagnet`, paste `https://mcp.datamagnet.co/mcp`, choose **OAuth**, approve sign-in, then enable the app from the tools menu in a new chat.

**Cursor** (`~/.cursor/mcp.json`). Then Settings → MCP → datamagnet → **Connect**.
```json
{
  "mcpServers": {
    "datamagnet": { "url": "https://mcp.datamagnet.co/mcp" }
  }
}
```

**VS Code (Copilot agent mode)** (`.vscode/mcp.json`)
```json
{
  "servers": {
    "datamagnet": { "type": "http", "url": "https://mcp.datamagnet.co/mcp" }
  }
}
```

**Windsurf** (`~/.codeium/windsurf/mcp_config.json`)
```json
{
  "mcpServers": {
    "datamagnet": { "serverUrl": "https://mcp.datamagnet.co/mcp" }
  }
}
```

**Codex CLI**
```bash
codex mcp add datamagnet --url https://mcp.datamagnet.co/mcp
codex mcp login datamagnet
```

**Gemini CLI** (`~/.gemini/settings.json`). Then run `/mcp auth datamagnet`.
```json
{
  "mcpServers": {
    "datamagnet": { "httpUrl": "https://mcp.datamagnet.co/mcp" }
  }
}
```

**Clients without OAuth: API key as bearer**
```json
{
  "mcpServers": {
    "datamagnet": {
      "url": "https://mcp.datamagnet.co/mcp",
      "headers": { "Authorization": "Bearer YOUR_DATAMAGNET_API_KEY" }
    }
  }
}
```

## Example prompts

1. "Look up https://www.linkedin.com/in/<handle>/ and summarise their current role, previous companies and what they've posted this month."
2. "Find 20 VPs of Sales at Series B SaaS companies in the US with 50–200 employees."
3. "Who commented on this post? <post URL>. List their titles and companies."
4. "Watch these 15 customer champions and tell me when any of them changes jobs."
5. "How much has <company domain> raised, and when was the last round?"

## Links

- Setup guide: https://www.datamagnet.co/mcp/?utm_source=github&utm_medium=mcp_directory&utm_campaign=mcp_listing
- API docs: https://docs.datamagnet.co/api-reference/introduction?utm_source=github&utm_medium=mcp_directory&utm_campaign=mcp_listing
- Pricing: https://www.datamagnet.co/pricing/?utm_source=github&utm_medium=mcp_directory&utm_campaign=mcp_listing
- Privacy policy: https://www.datamagnet.co/privacy-policy/
- Terms: https://www.datamagnet.co/terms/
- Support: support@datamagnet.co

## Registry manifest

[`server.json`](server.json) is the manifest published to the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=co.datamagnet).
