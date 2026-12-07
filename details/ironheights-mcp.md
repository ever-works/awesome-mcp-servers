# Ironheights MCP

Stdio MCP server built into the open-source Ironheights CLI (`ironheights mcp`). It checks AI agent skills and MCP tools before an agent installs or trusts them: `check_skill` returns a grade, an allow/blocked verdict and findings for a skill folder or ClawHub skill, and `tool_manifest_check` pins MCP tool descriptions to catch drift.

## Basic Info

- **Name:** Ironheights MCP
- **Category:** Security Attestation Mcp Servers
- **Source URL:** https://github.com/Frank-Masciopinto/ironheights
- **Website:** https://www.ironheights.dev
- **Tags:** `security`, `agent-skills`, `prompt-injection`, `supply-chain`, `static-analysis`, `local-server`

## Features

- `check_skill` scans a local skill folder (Claude Code, Codex, Cursor, OpenClaw) or a ClawHub skill and returns a grade, an allow/blocked verdict and findings with rule, severity, file, line and fix.
- `tool_manifest_check` hashes each MCP tool's name, description and schema against stored pins and flags changes (rug pulls).
- Other tools include `get_rule`, `verdict_gate` and `check_coverage`.
- Default scans are static and local; skill content is not sent anywhere.
- Detection is rule-based, so it misses some attacks written in plain language, and a clean result is not a guarantee.

## Setup

- Install: `npx -y ironheights mcp` (npm `ironheights`, Node 20+).
- Claude Code: `claude mcp add ironheights -- npx -y ironheights mcp`. Other clients: `{"command": "npx", "args": ["-y", "ironheights", "mcp"]}`.
- No account or API key.
- Docs: https://github.com/Frank-Masciopinto/ironheights/blob/main/docs/mcp.md
- License: Apache-2.0.
