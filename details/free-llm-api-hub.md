# Free LLM API Hub

Local MCP server over a dated, sourced dataset of LLM API providers with a free tier or trial credits: search providers, check whether one is free and how recently it was verified, and get a ready-to-paste OpenAI client config.

## Basic Info

- **Name:** Free LLM API Hub
- **Category:** AI Integration MCP Servers
- **Source URL:** https://github.com/pacocartones/free-llm-api-hub
- **Website:** https://freellmapihub.com
- **Tags:** `llm`, `free-tier`, `openai-compatible`, `dataset`, `local-server`

## Features

- Read-only, idempotent tools over stdio: search providers, read one entry with its docs link and check date, freshness grade, "is it free?" answers and OpenAI client configs.
- 95 providers (dataset v2.15.0), each with limits, whether a card is required and a source link.
- Fields the dataset could not confirm are reported as "not confirmed", never as "no".
- Fetches the public JSON dataset over HTTPS once on first use; a local copy can be passed with `--data`.

## Setup

- Run: `npx -y free-llm-api-hub-mcp@0.2.1` (Node.js 22.14 or later).
- Claude Code: `claude mcp add free-llm-api-hub -- npx -y free-llm-api-hub-mcp@0.2.1`. Other clients: `{"command": "npx", "args": ["-y", "free-llm-api-hub-mcp@0.2.1"]}`.
- No account or API key.
- License: MIT.
