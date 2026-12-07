# OursMeme MCP

MCP server for OURS (ours.meme), a perpetual futures exchange on BNB Chain with BTC, ETH and gold (XAU) markets, margined in USDC or in meme tokens. Remote tools read market data and build unsigned transactions; local mode trades through a scoped session key that cannot withdraw funds.

## Basic Info

- **Name:** OursMeme MCP
- **Category:** Blockchain Crypto Mcp Servers
- **Source URL:** https://github.com/muranwirebaugh-cmyk/ours-mcp
- **MCP Endpoint:** `https://devapi.ours.meme/api/mcp`
- **Agent page:** https://ours.meme/en/agent
- **Tags:** `crypto`, `defi`, `trading`, `bnb-chain`, `remote`

## Features

- Read-only market data and unsigned EVM transaction builders over the remote endpoint.
- A second endpoint, `https://devapi.ours.meme/api/baw/mcp`, covers Binance Agentic Wallet sub-accounts.
- Local mode (`npx -y ours-mcp`) pairs a trading session key that the on-chain registry limits to trading, with no withdrawals or transfers.
- Local guardrails: per-order cap, maximum leverage, daily cap, market allowlist and a kill switch.

## License

MIT.
