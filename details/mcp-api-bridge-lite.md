# MCP API Bridge Lite

Minimal Python MCP server that exposes one REST API to AI agents through a single api_request tool (GET, POST, PUT and DELETE), configured with a base URL and an optional bearer key.

## Basic Info

- **Name:** MCP API Bridge Lite
- **Category:** Api Integration Mcp Servers
- **Source URL:** https://github.com/tiranmoskovitch-dev/mcp-api-bridge-lite
- **Tags:** `api`, `rest`, `python`, `local`

## Features

- One `api_request` tool for GET, POST, PUT and DELETE calls to any path of the configured API.
- Query parameters and JSON bodies.
- Optional bearer authentication.

## Setup

- `pip install mcp aiohttp`, set `MCP_API_BASE_URL` (and optionally `MCP_API_AUTH_KEY`), then run `python server.py` over stdio. The author also sells a full version with multi-endpoint config, rate limiting and caching.
