# Agent Payment Node (APN)

Local-first payment runtime and stdio MCP server for AI agents: the owner sets limits and approves direct transfers, and x402 purchases run inside a spending policy the owner activated.

## Basic Info

- **Name:** Agent Payment Node (APN)
- **Category:** Payments
- **Source URL:** https://github.com/nuanu-ai/agent-payment-node
- **Website:** https://agentpaymentnode.com
- **License:** MIT
- **Tags:** `payments`, `x402`, `crypto`, `wallet`, `local`

## Features

- Direct transfers on EVM networks, Solana and TRON wait for the owner's approval in a foreground terminal.
- Standard x402 purchases run only inside an owner-activated policy with per-operation and daily caps.
- Each payment is a durable operation with an idempotency key, so a crash or a lost response never sends the same money twice.
- Runs on Apple Silicon macOS with Node 24.

## Setup

- Install with `brew install nuanu-ai/tap/apn`, print the client configuration with `apn mcp config`, and run the server with `apn mcp serve`.
- It can move real funds: read the custody and threat model in the README before connecting a wallet.
