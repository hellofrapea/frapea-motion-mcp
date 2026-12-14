# Installing the Frapea Motion MCP server

This is a remote MCP server. Nothing to build or run locally, no API key.

1. Add this to the MCP settings:

```json
{
  "mcpServers": {
    "frapea-motion": {
      "type": "streamableHttp",
      "url": "https://motion.frapea.com/mcp"
    }
  }
}
```

2. Ask the user to open https://motion.frapea.com in their browser.
3. Call the `connect` tool and follow what it returns (a pairing link or code for the user).
