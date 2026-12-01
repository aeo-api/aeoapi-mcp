# Connect AEO API in Cline

Open MCP Servers and add a remote server named `aeoapi`. Choose Streamable HTTP and enter `https://api.aeoapi.dev/mcp`.

- For a free public audit, leave authentication off. List the tools, call `start_public_audit` with a domain, then use the returned ID and token with `get_public_audit`. See the [audit limits](TOOLS.md#free-public-audit).
- For account tools in a client that supports OAuth, choose OAuth. Your client opens the AEO API sign-in page. Sign in, review the permissions and choose **Allow**.
- To connect with an API key, set the `Authorization` header to `Bearer`, one space and your key.

For the API key option, merge this entry into your local settings and replace the placeholder there.

```json
{
  "mcpServers": {
    "aeoapi": {
      "type": "streamableHttp",
      "url": "https://api.aeoapi.dev/mcp",
      "headers": {
        "Authorization": "Bearer <API key>"
      }
    }
  }
}
```

Connect and list tools. With the `account:read` permission, call `get_account` without arguments and read `structuredContent.data`.
