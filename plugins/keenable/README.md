# Keenable plugin for Claude

Search the web and read pages as clean markdown from Claude with
[Keenable](https://keenable.ai), a web search engine built for AI agents.
**Keyless:** no signup and no API key.

The plugin connects Claude to Keenable's hosted MCP server and adds skills for
searching, reading pages, watching topics with Live Monitors and multi-source
research with citations.

## Install

**Claude Code**

```
/plugin marketplace add keenableai/keenable-claude-plugin
/plugin install keenable@keenable
```

Run `/mcp` to confirm the `keenable` server is connected with both tools, then
ask something that needs the live web.

**Claude (web, Desktop, Cowork)**

Add the plugin from the directory in Claude once it is listed. Until then, the
same server is available as the **Keenable Web Search** connector in
**Customize → Connectors**.

## Tools

| Tool | What it does |
|---|---|
| `search_web_pages` | Ranked web results with an excerpt of each page, narrowed by site or publication date when needed. |
| `fetch_page_content` | Any URL as clean markdown, or only the part an extraction prompt asks for. |

With an API key or a Keenable sign-in (see [Your own account](#your-own-account)),
the server also lists eight Live Monitors tools: `create_monitor`,
`list_monitors`, `get_monitor`, `update_monitor`, `trigger_monitor`,
`delete_monitor`, `restore_monitor` and `get_deliveries`. A monitor is a
standing search: Keenable matches newly crawled pages against it and sends what
fits as deliveries.

## Skills

| Skill | What it does |
|---|---|
| `keenable-search` | Web searches: queries, the `objective` field, site and date filters, citing results. |
| `keenable-fetch` | Reading pages: up to 20 URLs a call, extraction prompts, live reads. |
| `keenable-monitors` | Live Monitors: setting one up, reading its deliveries, changing, pausing or deleting it. Needs an API key or sign-in. |
| `keenable-deep-research` | Breaks a broad question into sub-questions, reads the strongest sources, cross-checks, and writes a cited answer. |

## Example prompts

```text
Find the release notes for every version of zod between the one in package.json
and the latest, list the breaking changes, and update our schemas to match.
```

```text
Look for reports of this error on github.com from the last 30 days and tell me
whether there is a known fix.
```

```text
Research the leading agent observability platforms and compare them in a table,
with a source link for every claim.
```

## Your own account

The plugin sends no credentials, so it runs on Keenable's shared public tier
([rate limits](https://docs.keenable.ai/rate-limits)) and lists no monitor
tools. To use your own Keenable account, with higher limits and Live Monitors:

- **Claude Code:** add the same server yourself with an API key from the
  [console](https://app.keenable.ai/console). Claude Code then skips the
  plugin's keyless copy of it, so the tools are not listed twice, and the
  skills keep working with your server:

  ```bash
  claude mcp add --transport http --scope user keenable https://api.keenable.ai/mcp \
    --header "X-API-Key: keen_<your_key>"
  ```

- **Claude (web, Desktop, Cowork):** add a custom connector with the URL
  `https://api.keenable.ai/mcp-oauth` and sign in to Keenable. See the
  [Claude guide](https://docs.keenable.ai/integrations/claude#use-your-own-account).

## Data and security

The plugin talks only to `https://api.keenable.ai/mcp` over HTTPS. Search
queries, the optional search `objective` and requested URLs are sent to Keenable, along with an
`X-Keenable-Title: claude-plugin` header that identifies the plugin's traffic.
It sends no credentials, runs no local code or shell commands, and reads no
local files. See the [privacy policy](https://keenable.ai/privacy).

## Resources

- [Keenable](https://keenable.ai)
- [Documentation](https://docs.keenable.ai)
- [Support](https://keenable.ai/contact)

## License

MIT
