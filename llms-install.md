# Connect AEO API in Cline

Open MCP Servers and add a remote server named `aeoapi`. Choose Streamable HTTP and enter `https://api.aeoapi.dev/mcp`. In the local server settings, set the `Authorization` header to `Bearer`, one space and your API key.

If you edit the client configuration directly, merge this entry into the local settings and replace the placeholder there.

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

Connect and list tools. With an `account:read` key, call `get_account` without arguments and read `structuredContent.data`.
