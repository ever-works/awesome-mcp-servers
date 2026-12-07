# CloudGPU MCP

Local and remote MCP server for renting cloud GPUs from an AI agent: compare offers, check VRAM fit, get quotes, run jobs within approved spending limits, download results and release instances.

## Basic Info

- **Name:** CloudGPU MCP
- **Category:** Cloud Platforms
- **Source URL:** https://github.com/cloudgpu-app/cloudgpu-mcp
- **Docs:** https://cloudgpu.app/docs/mcp
- **MCP Endpoint:** `https://cloudgpu.app/mcp` (Streamable HTTP, OAuth 2.1)
- **MCP Registry:** `io.github.cloudgpu-app/cloudgpu-mcp`
- **License:** MIT
- **Tags:** `gpu`, `cloud`, `compute`, `local`, `remote`

## Features

- `list_regional_offers` and `quote_compute` compare GPUs and estimate a job before any account is connected.
- Renting needs an account link the user approves, with a spending limit, GPU concurrency and expiry.
- Uploads code and data, runs the job, watches logs, downloads results and destroys the instance.
- Per-minute or started-hour billing depending on the offer; see https://cloudgpu.app/pricing.

## Setup

- Local: `npx -y cloudgpu-mcp` (Node.js 18.3 or newer). Remote: add `https://cloudgpu.app/mcp` and sign in.
