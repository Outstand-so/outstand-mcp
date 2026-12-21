<p align="center">
  <a href="https://www.outstand.so"><img src="assets/outstand-logo.png" alt="Outstand" width="96" height="96"></a>
</p>

<h1 align="center">Outstand MCP Server</h1>

<p align="center">
  Publish, schedule and analyze social media posts across 12 networks from Claude, ChatGPT, Cursor, Codex and any MCP client.
</p>

<p align="center">
  <a href="https://www.outstand.so">Website</a> ·
  <a href="https://www.outstand.so/docs/mcp">Docs</a> ·
  <a href="https://www.outstand.so/docs/mcp/setup">Setup guide</a> ·
  <a href="https://www.outstand.so/docs/mcp/tools">Tool reference</a> ·
  <a href="https://www.outstand.so/facts">Facts</a>
</p>

<p align="center">
  <a href="https://claude.ai/directory/outstand"><img src="https://img.shields.io/badge/Claude-Connector_directory-D97757?logo=claude&logoColor=white" alt="Listed in the Claude connector directory"></a>
  <a href="https://chatgpt.com/plugins/plugin_asdk_app_6ac40d7a438c8191b32cc7b1da54d105"><img src="https://img.shields.io/badge/ChatGPT-Plugins_directory-10A37F" alt="Listed in the ChatGPT Plugins directory"></a>
</p>

---

[Outstand](https://www.outstand.so) is a unified social media API. This is its official, hosted MCP server: connect it once and your AI agent can post, schedule, reply, read analytics and handle direct messages on every network Outstand supports, without a separate integration per platform.

This repository holds the listing metadata and setup instructions. The server itself is hosted by Outstand, so there is nothing to install or run.

| | |
| --- | --- |
| **Server URL** | `https://mcp.outstand.so/mcp` |
| **Transport** | Streamable HTTP (MCP revision 2026-07-28; clients on the 2025 revisions are also supported) |
| **Authentication** | OAuth 2.1 with PKCE and dynamic client registration (recommended), or an Outstand API key as a `Bearer` token |
| **MCP Registry** | `so.outstand/outstand` |

## Prerequisites

1. An Outstand account. [Sign up](https://www.outstand.so/app/signup); plans start at $19/month ([pricing](https://www.outstand.so/pricing.md)).
2. At least one social account connected in the [Outstand dashboard](https://www.outstand.so/app).
3. For the API key method only: an API key from the dashboard (keys start with `ost_`).

## Quick start (OAuth)

Add `https://mcp.outstand.so/mcp` as a remote MCP server. Your client opens Outstand in the browser, you sign in and pick the organization it may access, and the tools are ready. No API key and no config file.

### Claude (Desktop and Web)

Outstand is in the [Claude connector directory](https://claude.ai/directory/outstand): open it and click **Connect**. To add it by URL instead, go to **Settings → Connectors → Add custom connector**, set the URL to `https://mcp.outstand.so/mcp`, then click **Connect**.

### ChatGPT

Outstand is in the [ChatGPT Plugins directory](https://chatgpt.com/plugins/plugin_asdk_app_6ac40d7a438c8191b32cc7b1da54d105): open it and install the plugin, or open **Plugins** in ChatGPT and search for **Outstand**. To add it by URL instead, go to **Settings → Connectors → Create**, set the MCP server URL to `https://mcp.outstand.so/mcp`, then click **Connect**. Connectors or developer mode must be enabled for your account.

### Claude Code

```bash
claude mcp add -t http outstand https://mcp.outstand.so/mcp
```

Then run `/mcp` inside Claude Code and choose to authenticate.

### Codex

```bash
codex mcp add outstand --url https://mcp.outstand.so/mcp
codex mcp login outstand
```

### Cursor

Add to `.cursor/mcp.json`. Cursor prompts you to sign in on first use.

```json
{
  "mcpServers": {
    "outstand": {
      "url": "https://mcp.outstand.so/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "outstand": {
      "type": "http",
      "url": "https://mcp.outstand.so/mcp"
    }
  }
}
```

### Grok

**Settings → Plugins**, add a custom connector with the server URL `https://mcp.outstand.so/mcp` and no headers. Grok opens the sign-in flow itself.

### Any other client

Point it at `https://mcp.outstand.so/mcp`. The server answers an unauthenticated request with `401` and [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) protected-resource metadata, so clients that support MCP authorization discover the sign-in flow automatically.

## API key (Bearer token)

Use this when your client cannot add a remote connector, or for headless setups. Send `Authorization: Bearer ost_your_key`.

> [!WARNING]
> An API key can use every Outstand tool in the organization it was created in, and keys do not expire. Create a separate, named key for each place you paste one, so you can revoke just that key from **Settings → API Keys** in the [dashboard](https://www.outstand.so/app).

**Claude Code**

```bash
claude mcp add -t http -H "Authorization: Bearer ost_your_key" outstand https://mcp.outstand.so/mcp
```

**Codex** (reads the key from an environment variable)

```bash
export OUTSTAND_API_KEY=ost_your_key
codex mcp add outstand --url https://mcp.outstand.so/mcp --bearer-token-env-var OUTSTAND_API_KEY
```

**Claude Desktop, Cursor or Windsurf** (through the `mcp-remote` bridge)

```json
{
  "mcpServers": {
    "outstand": {
      "command": "npx",
      "args": ["mcp-remote", "https://mcp.outstand.so/mcp", "--header", "Authorization: Bearer ost_your_key"]
    }
  }
}
```

Zapier, Make and n8n connect with a key too. See the [setup guide](https://www.outstand.so/docs/mcp/setup) for those and for troubleshooting.

## Plugins

These bundle the same server with skills and commands for a specific agent:

| Agent | Plugin | Install |
| --- | --- | --- |
| Claude Code | [Outstand-so/claude-code-marketplace](https://github.com/Outstand-so/claude-code-marketplace) | `/plugin marketplace add Outstand-so/claude-code-marketplace`, then `/plugin install outstand@outstand` |
| Grok Build | [Outstand-so/outstand-agent](https://github.com/Outstand-so/outstand-agent) | Open `/plugin`, search for **Outstand** and install |
| Cursor and Grok Bot | [Outstand-so/grok-bot-agent-plugin](https://github.com/Outstand-so/grok-bot-agent-plugin) | From the plugin marketplace, or use its `mcp.json` |

Other agents that read `SKILL.md` files can install the skills with `npx skills add Outstand-so/claude-code-marketplace`.

## Authentication and network

OAuth uses the authorization code flow with PKCE (`S256`) and dynamic client registration, so clients register themselves and no client ID is needed. The access token is scoped to the one organization picked on the consent screen. An API key is tied to the organization it was created in. Both stop working if the organization has no active Outstand subscription.

| Endpoint | Purpose |
| --- | --- |
| `https://mcp.outstand.so/mcp` | MCP server (Streamable HTTP) |
| `https://mcp.outstand.so/.well-known/oauth-protected-resource/mcp` | Protected resource metadata ([RFC 9728](https://www.rfc-editor.org/rfc/rfc9728)) |
| `https://www.outstand.so/app/.well-known/oauth-authorization-server` | Authorization server metadata ([RFC 8414](https://www.rfc-editor.org/rfc/rfc8414)) |
| `https://www.outstand.so/app` | Sign-in, organization selection and consent |
| `https://*.r2.cloudflarestorage.com` | Presigned upload URLs from `request_media_upload_url`, used only when uploading a file |
| `https://media.outstand.so` | Public URLs of uploaded media |

## What you can ask

- "Post this to X and LinkedIn"
- "Schedule a tweet for tomorrow at 9am"
- "How did my last Instagram post perform?"
- "Upload this image and post it to Threads"
- "Reply to my unread Instagram DMs"

## Tools

The [tool reference](https://www.outstand.so/docs/mcp/tools) is the complete, current list with every parameter.

| Group | Tools |
| --- | --- |
| **Posts** | `create_post`, `update_post`, `list_posts`, `get_post`, `get_post_analytics`, `delete_post`, `delete_remote_post`, `repost_post`, `create_reply`, `get_replies` |
| **Social accounts** | `list_social_accounts`, `get_social_account`, `delete_social_account`, `connect_bluesky`, `get_account_metrics`, `get_audience_demographics`, `list_pinterest_boards`, `linkedin_search_followers`, `linkedin_lookup_organization`, `search_instagram_audio` |
| **Conversations** | `list_conversations`, `get_conversation`, `list_messages`, `start_conversation`, `send_message`, `cancel_scheduled_message`, `react_to_message`, `remove_message_reaction`, `mark_conversation_read` |
| **Media** | `request_media_upload_url`, `confirm_media_upload`, `list_media`, `get_media`, `delete_media` |
| **Social networks** | `create_social_network`, `list_social_networks`, `get_social_network`, `update_social_network`, `delete_social_network`, `get_auth_url` |
| **Account** | `get_account_usage` |
| **Docs** | `search_docs` |
| **Feedback** | `submit_feedback` |

Two read-only resources give your agent ambient context: `outstand://social-accounts` (connected accounts and their status) and `outstand://supported-networks` (platform features and OAuth requirements).

Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`), so a client can tell a lookup from a publish or a deletion before calling it. Every tool call follows the [organization permissions](https://www.outstand.so/docs/organization-permissions) of the user or key behind the connection.

## Supported networks

X (Twitter), LinkedIn, Instagram, Facebook, Threads, TikTok, YouTube, Bluesky, Pinterest, Google Business Profile, Vimeo and Reddit.

X (Twitter), Google Business Profile, Vimeo and Reddit need your own developer app credentials (BYOK). The other networks also work with Outstand's managed keys. See [Configurations](https://www.outstand.so/docs/configurations).

## Links

- Website: https://www.outstand.so
- MCP overview: https://www.outstand.so/mcp
- Documentation: https://www.outstand.so/docs/mcp
- Facts: https://www.outstand.so/facts
- Pricing: https://www.outstand.so/pricing.md
- Privacy policy: https://www.outstand.so/privacy
- Terms: https://www.outstand.so/terms
- Trust center: https://trust.outstand.so
- Support: support@outstand.so

Outstand is operated by FortyTwo Eleven Consulting AB.
