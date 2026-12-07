# Rug Munch Intelligence MCP

MCP server with crypto intelligence tools for AI agents, including token risk scoring, wallet forensics and EVM and Solana chain data. Priced tools are paid per call over x402 in USDC; read-only tools answer without payment.

## Basic Info

- **Name:** Rug Munch Intelligence MCP
- **Category:** Blockchain Crypto Mcp Servers
- **Source URL:** https://github.com/Rug-Munch-Media-LLC/rmi-mcp-x402
- **Website:** https://rugmunch.io
- **Tags:** `crypto`, `blockchain`, `security`, `x402`, `python`

## Features

- Tool families for EVM and Solana chain data, intelligence (token risk, wallets), web extraction and infrastructure status.
- Each priced tool returns an x402 challenge, verifies the payment and then runs.
- Bundled facilitator that settles payments and stores receipts in Redis to block replays.

## Setup

Self-hosted with Python 3.11+ or Docker Compose, using your own payee address, RPC endpoint and data keys. MIT licensed, in beta.
