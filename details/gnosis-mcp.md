# Gnosis MCP

Zero-config MCP server for searchable documentation. Loads markdown docs into SQLite (FTS5) by default, or PostgreSQL with pgvector hybrid search, and exposes search and retrieval tools to AI agents.

## Basic Info

- **Name:** Gnosis MCP
- **Category:** Documentation Learning Resources
- **Source URL:** https://github.com/nicholasglazer/gnosis-mcp
- **PyPI:** `gnosis-mcp`
- **Website:** https://gnosismcp.com
- **Tags:** `documentation`, `search`, `sqlite`, `postgresql`, `rag`, `python`

## Features

- Ingests a folder of markdown docs into a local database.
- Full-text search with SQLite FTS5 by default; PostgreSQL with pgvector for hybrid search.
- Search, retrieval and management tools and resources for agents.

## Setup

- `pip install gnosis-mcp`, then `gnosis-mcp ingest ./docs/` and `gnosis-mcp serve`. MIT licensed.
