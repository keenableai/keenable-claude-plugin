# Keenable plugin for Claude

Search the web and read pages as clean markdown from Claude with
[Keenable](https://keenable.ai), a web search engine built for AI agents.
**Keyless:** no signup and no API key for search and page reading.

The plugin connects Claude to Keenable's hosted MCP server and adds five skills:
search, page reading, cited research, docs lookup before coding, and Live
Monitors. Monitors need your own Keenable account (see
[Use your own account](#use-your-own-account)).

## Install

**Claude Code**

```
/plugin marketplace add keenableai/keenable-claude-plugin
/plugin install keenable@keenable
```

Run `/mcp` to confirm the `keenable` server is connected with its search and
fetch tools, then ask something that needs the live web.

**Claude (web, Desktop, Cowork)**

Add the plugin from the directory in Claude once it is listed. Until then, the
same server is available as the **Keenable Web Search** connector in
**Customize → Connectors**.

## Tools

| Tool | What it does |
|---|---|
| `search_web_pages` | Ranked web results with an excerpt of each page, narrowed by site or publication date when needed. |
| `fetch_page_content` | Any URL as clean markdown, or only the part an extraction prompt asks for. |

With your own Keenable account, the server also offers the Live Monitors tools:
`create_monitor`, `list_monitors`, `get_monitor`, `update_monitor`,
`delete_monitor`, `restore_monitor`, `trigger_monitor` and `get_deliveries`. A
monitor is a standing search that collects new pages about a topic as
deliveries. A delivery with results is billed to your account; an empty one is
free ([pricing](https://docs.keenable.ai/pricing)).

## Skills

| Skill | What it does |
|---|---|
| `keenable-search` | Finds pages and current facts, narrowed by site, excluded domains and publish date. |
| `keenable-fetch` | Reads up to 20 URLs as clean markdown, or only what a prompt asks for. |
| `keenable-research` | Splits a broad question, reads the strongest sources, cross-checks, and writes a cited report. |
| `keenable-docs-lookup` | Checks current official docs, changelogs and release notes before writing or fixing code. |
| `keenable-monitors` | Creates and manages Live Monitors and reads what they found. |

The skills are ported from the [Keenable CLI skills](https://github.com/keenableai/keenable-cli/tree/main/skills),
with CLI commands replaced by the MCP tools.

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

```text
Watch the web for news about open-weights LLM releases and give me a daily
digest at 9:00 Berlin time.
```

## Use your own account

The plugin sends no credentials, so it runs on Keenable's shared public tier
([rate limits](https://docs.keenable.ai/rate-limits)) and offers no monitors.
Connect your own Keenable account for higher rate limits and Live Monitors:

- **Claude Code:** add the same server yourself with an API key from the
  [console](https://app.keenable.ai/console/api-keys), kept in the
  `KEENABLE_API_KEY` environment variable. The single quotes keep the key out
  of the config: Claude Code reads the variable when it connects. Claude Code
  then skips the plugin's keyless copy of the server, so the tools are not
  listed twice, and the skills keep working with yours:

  ```bash
  claude mcp add --transport http --scope user keenable https://api.keenable.ai/mcp \
    --header 'X-API-Key: ${KEENABLE_API_KEY}'
  ```

- **Claude (web, Desktop, Cowork):** add a custom connector with the URL
  `https://api.keenable.ai/mcp-oauth` and sign in to Keenable. See the
  [Claude guide](https://docs.keenable.ai/integrations/claude#use-your-own-account).

## Data and security

The plugin talks only to `https://api.keenable.ai/mcp` over HTTPS. Search
queries, the optional search `objective`, requested URLs and, with your own
account, monitor topics are sent to Keenable, along with an
`X-Keenable-Title: claude-plugin` header that identifies the plugin's traffic.
It sends no credentials, runs no local code or shell commands, and reads no
local files. See the [privacy policy](https://keenable.ai/privacy).

## Resources

- [Keenable](https://keenable.ai)
- [Documentation](https://docs.keenable.ai)
- [Support](https://keenable.ai/contact)

## License

MIT
