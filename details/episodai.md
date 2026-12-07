# EpisodAI

Local MCP memory server for coding agents that keeps memories, a knowledge graph and vector and full-text indexes in one SQLite database, with Obsidian vault ingest and no telemetry.

## Basic Info

- **Name:** EpisodAI
- **Category:** Knowledge Management Memory
- **Source URL:** https://github.com/lalithbuilds/episodai
- **Website:** https://lalithbuilds.github.io/episodai/
- **License:** MIT
- **Tags:** `memory`, `knowledge-graph`, `sqlite`, `obsidian`, `local`

## Features

- 15 MCP tools, including `save_memory`, `search_memory`, `query_graph`, `auto_context` and `ingest_obsidian`.
- Hybrid retrieval that fuses `sqlite-vec` vector search, FTS5 full-text search and graph memory.
- Works offline: the core tier needs only `mcp` and SQLite, and the full tier adds local `fastembed` embeddings with no cloud API key.
- Optional HTTP bridge with a dashboard; binding it beyond loopback requires an API key.

## Setup

- Install from the repository with `pip install -e .` (core tier) or `pip install -e ".[all]"` (local embeddings); the README has the MCP client configuration.
- Formerly published as Episoda Alpha MCP.
