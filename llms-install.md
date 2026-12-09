# Installing the MintMe MCP server

MintMe's MCP server is a **remote** server hosted by MintMe. There is nothing to clone, build or run locally, and no
API key is needed.

- Server name: `mintme`
- URL: `https://mintme.com/mcp`
- Transport: Streamable HTTP
- Authentication: none
- Access: read-only

## Steps for Cline

1. Open the Cline MCP settings file (`cline_mcp_settings.json`).
2. Add this entry inside `mcpServers` (keep any servers that are already there):

```json
{
  "mcpServers": {
    "mintme": {
      "type": "streamableHttp",
      "url": "https://mintme.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Save the file. Cline connects to the server; no restart or environment variables are needed.

## Check that it works

Call the `get_ticker` tool with `{"market_pairs": ["MINTME_USDC"]}`. It should return the last price and 24 h volume
of MINTME in USDC.

Available tools: `get_markets`, `get_ticker`, `get_assets`, `get_orderbook`, `get_trades`, `search_tokens`,
`get_token_info`, `create_token_link`. All are read-only.
