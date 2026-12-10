<p align="center"><img src="logo.png" alt="MintMe" width="120"></p>

# MintMe MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mintme-com-mcp-aeeba682/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mintme-com-mcp-aeeba682)

Official remote [Model Context Protocol](https://modelcontextprotocol.io/) server for [MintMe](https://www.mintme.com/).

MintMe is a crypto exchange and a free, no-code token creator, running since 2018. Anyone can create a token or meme
coin with just an e-mail address, give it a community page and let people trade it on MintMe right away.

This server gives AI assistants and agents read-only access to MintMe's public data: markets, prices, order books,
recent trades, assets and tokens. It can also check a proposed token name and return a free sign-up link that creates
the token.

| | |
|---|---|
| Endpoint | `https://mintme.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | none (no API key, no account) |
| Access | read-only; the server never trades, moves funds or creates anything by itself |
| Official MCP Registry | [`com.mintme/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.mintme) |

The server is hosted by MintMe. This repository holds its documentation and example client configuration only; there
is nothing to install or run locally.

## Tools

All tools are read-only (`readOnlyHint: true`, `destructiveHint: false`). Market pairs are written `BASE_QUOTE`, for
example `1000x_MINTME` or `MINTME_USDC`. Data is cached for up to 60 seconds.

| Tool | What it returns |
|---|---|
| `get_markets` | All MintMe markets with 24 h data (last price, best bid and ask, volumes, estimated USD volume, change, high, low), sorted by USD volume; filter by quote currency or traded markets only; paginated. |
| `get_ticker` | Last price, 24 h volumes and estimated USD volume for the given market pairs (up to 50). |
| `get_assets` | Coins and deployed tokens with deposit/withdraw status, minimum withdrawal, maker/taker fees, blockchain and contract address. |
| `get_orderbook` | Order book of one market pair: best bid and ask, price levels, or single orders. |
| `get_trades` | Recent completed trades of one market pair, newest first. |
| `search_tokens` | Up to 10 tokens whose name starts with the query, including tokens not deployed to a blockchain, with deployment status, blockchains and token page. |
| `get_token_info` | One token by exact name: deployment status and blockchains, contract address and fees, Telegram and Discord links, top 10 holder balances (no user names), token page and steps to buy. |
| `create_token_link` | Checks a proposed token name against MintMe's rules and availability and returns a free sign-up link that creates the token with that name. It creates nothing by itself. |

## Install

### Claude Code

```bash
claude mcp add --transport http mintme https://mintme.com/mcp
```

### Claude Desktop and claude.ai

Settings → Connectors → Add custom connector, then enter the name `MintMe` and the URL `https://mintme.com/mcp`.

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "mintme": {
      "url": "https://mintme.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "mintme": {
      "type": "http",
      "url": "https://mintme.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/mintme-com/mcp
```

Or add it to `~/.gemini/settings.json` yourself:

```json
{
  "mcpServers": {
    "mintme": {
      "httpUrl": "https://mintme.com/mcp"
    }
  }
}
```

### Cline

Ask Cline to install the MintMe MCP server from `https://github.com/mintme-com/mcp` (it follows
[llms-install.md](llms-install.md)), or add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "mintme": {
      "type": "streamableHttp",
      "url": "https://mintme.com/mcp"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "mintme": {
      "serverUrl": "https://mintme.com/mcp"
    }
  }
}
```

### Other clients

Any MCP client that supports remote servers over Streamable HTTP can use `https://mintme.com/mcp`. A generic example
is in [mcp.json](mcp.json); the official registry entry is in [server.json](server.json).

## Example prompts

- "What are the most traded markets on MintMe in the last 24 hours?"
- "What is the current MINTME price in USDC on MintMe?"
- "Show me the order book and the last trades for 1000x_MINTME."
- "Find MintMe tokens whose name starts with cat."
- "Tell me about the MintMe token 1000x: is it deployed, on which blockchain, and how do I buy it?"
- "I want to create a token called Moon Cats for my community. Is the name free on MintMe?"

## More

- REST API v2 documentation: https://www.mintme.com/dev/documentation/v2
- OpenAPI spec: https://www.mintme.com/dev/documentation/v2.json
- llms.txt: https://mintme.com/llms.txt
- How to create a meme coin for free: https://www.mintme.com/kb/How-to-create-a-meme-coin-for-free

## Support

Questions about this server or listing it: listing@mintme.com. Account and trading support: support@mintme.com.
Issues in this repository are welcome too.

## License

The documentation and configuration files in this repository are released under the [MIT License](LICENSE). The
server itself is operated by MintMe and is not part of this repository.
