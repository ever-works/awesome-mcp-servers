# Soloknuckle

Open-source local CLI and MCP server for AI-assisted development hygiene: secret scanning, interception of destructive commands, quality and test gates, and flaky-test detection. Runs on Node.js 20+ with no API key.

## Basic Info

- **Name:** Soloknuckle
- **Category:** Security Attestation Mcp Servers
- **Source URL:** https://github.com/z99wE/soloknuckle
- **npm:** `soloknuckle`
- **Tags:** `security`, `testing`, `cli`, `local`

## Features

- Scans agent-generated changes for leaked secrets and credentials.
- Intercepts destructive commands before an agent runs them.
- Quality and test gates with a scorecard, usable in CI and git hooks.
- Flaky-test detection.
- The same checks are exposed to agents as MCP tools that return machine-readable verdicts.

## Setup

Run `npx soloknuckle init` in a project. Everything runs locally; no API key is needed.
