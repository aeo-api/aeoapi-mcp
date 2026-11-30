<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-on-dark.svg">
    <img src="logo.svg" alt="AEO API" width="140" height="140">
  </picture>
</p>

<h1 align="center">AEO API MCP</h1>

<p align="center">Read brand mentions, citations and usage from your MCP client.</p>

<p align="center">
  <a href="https://aeoapi.dev">Website</a> ·
  <a href="https://aeoapi.dev/docs">API docs</a> ·
  <a href="https://aeoapi.dev/docs/mcp">MCP setup</a> ·
  <a href="https://aeoapi.dev/docs/getting-started">Get access</a>
</p>

---

## What AEO API is

AEO API measures how often brands appear in AI search answers and which sources those answers cite. You can read those measurements alongside the prompts, brands and reports in your account.

## What this MCP server is

The hosted Model Context Protocol (MCP) server lets your client read and update AEO API data using named tools. Its catalog contains 4 documentation tools, 57 data tools and, for keys with write permissions, up to 115 write tools. Every write tool shows a preview first and changes nothing until you send `confirm: true`. The tools on your connection depend on your plan, role, key permissions and enabled features.

## Find the server

Connect directly to `https://api.aeoapi.dev/mcp` using Streamable HTTP. The [registry manifest](server.json) describes the endpoint and the required header.

## What you can do with it

| Task | Tools |
| --- | --- |
| Read your plan and usage | `get_account`, `get_usage` |
| Find the brand and prompts to measure | `list_brands`, `list_prompts` |
| Find citations and missing sources | `get_citation_inventory`, `get_citation_gaps` |
| Compare two monthly reports | `compare_reports` |
| Check which fields an endpoint accepts | `list_endpoints`, `get_endpoint` |

See the [complete tool list and required arguments](TOOLS.md).

### Example requests

- “Which brands can I read with this account?”
- “Compare the October and September reports for this brand.”
- “Which pages were cited in answers that left out my brand?”

## What you need

Use an activated Analyzer or Optimizer account with hosted MCP access and a scoped API key. Your client must support Streamable HTTP and custom headers. Supply `Authorization: Bearer <API key>` through its local secret settings. For the environment-based examples below, make `AEO_API_KEY` available to the client process. [Get started with AEO API](https://aeoapi.dev/docs/getting-started).

## Setup

After connecting, list the available tools. With the `account:read` permission, call `get_account` with `{}` and read the overview in `structuredContent.data`.

### Codex

Register the server from a shell that has access to your key.

```bash
codex mcp add aeoapi --url https://api.aeoapi.dev/mcp --bearer-token-env-var AEO_API_KEY
```

The [Codex plugin](.codex-plugin/plugin.json) also bundles the server and skills. To use it from this checkout, run `codex plugin marketplace add .` in the repository root, then select AEO API in the plugin picker. Use one connection method. [Codex MCP settings](https://developers.openai.com/codex/mcp/).

### Claude Code

Merge this entry into the project’s `.mcp.json`. Claude Code reads the header value from your environment. [Claude Code MCP settings](https://code.claude.com/docs/en/mcp).

```json
{
  "mcpServers": {
    "aeoapi": {
      "type": "http",
      "url": "https://api.aeoapi.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${AEO_API_KEY}"
      }
    }
  }
}
```

### Claude Desktop

Use a connector that accepts a custom Authorization header. If your Desktop connector only takes a URL, follow the Claude Code setup above to supply the key.

### Cursor

Merge the [Cursor configuration](.cursor-plugin/mcp.json) into your local `~/.cursor/mcp.json`. Cursor reads `AEO_API_KEY` from its environment. [Cursor MCP settings](https://cursor.com/docs/mcp).

### Windsurf

In Cascade’s MCP settings, add a remote entry under `mcpServers`. Set `serverUrl` to `https://api.aeoapi.dev/mcp` and set the `Authorization` header in the local settings to `Bearer`, a space and your key.

### Gemini CLI

From this repository, link the [Gemini extension](gemini-extension.json) with `gemini extensions link .`. Launch Gemini with `AEO_API_KEY` in its environment and use `/mcp` to inspect the available tools. [Gemini MCP settings](https://geminicli.com/docs/tools/mcp-server/).

### Cline

Follow the [Cline install guide](llms-install.md) for remote server settings and a first account read.

### VS Code with GitHub Copilot

Add this server to your MCP configuration. Start VS Code with access to `AEO_API_KEY`.

```json
{
  "servers": {
    "aeoapi": {
      "type": "http",
      "url": "https://api.aeoapi.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${env:AEO_API_KEY}"
      }
    }
  }
}
```

### Any other client

Select Streamable HTTP, enter the hosted URL and configure the Bearer header. Use your client’s tool discovery command to see what the key can read.

## Rate limits

If a request returns HTTP 429, wait for the interval in `Retry-After` when supplied. A tool error can also include `retry_after` in seconds. Use `get_usage` to check account usage.

## Things worth knowing before you start

- Use `list_brands` to find the brand ID before asking for a brand-specific report.
- For period comparisons, use the same brand, sources and date range length.
- Creating brands, starting runs and editing drafts use the [REST API](https://aeoapi.dev/docs/api-reference).

## Troubleshooting

| What you see | What to check |
| --- | --- |
| 401 | Confirm the client can read the key and sends the full Bearer header. |
| 403 or a missing tool | Check your key permissions, account plan and access to the brand. |
| 405 in a browser | Use an MCP client with Streamable HTTP to connect to the endpoint. |
| Empty report | Confirm the brand ID and period. An empty report can mean there were no recorded answers. |

## Agent skills

- [aeoapi-account](skills/aeoapi-account/SKILL.md) | Read the AEO API account plan, limits and usage.
- [aeoapi-visibility](skills/aeoapi-visibility/SKILL.md) | Compare brand visibility and citations in recorded AI search answers.
- [aeoapi-integration](skills/aeoapi-integration/SKILL.md) | Look up AEO API endpoints, request fields and permissions when integrating a client.

## Documentation and support

See [MCP setup](https://aeoapi.dev/docs/mcp) for connection details, [getting started](https://aeoapi.dev/docs/getting-started) for account access and the [API reference](https://aeoapi.dev/docs/api-reference) for request fields.

## About this repository

This repository contains the client settings, registry manifest, tool reference and workflow skills for the hosted service. AEO API operates the remote endpoint.

## License

[MIT](LICENSE).
