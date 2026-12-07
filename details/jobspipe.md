# JobsPipe

Hosted MCP server for live job postings from 30+ job boards, ATS feeds and public employment services, normalized into one schema.

## Basic Info

- **Name:** JobsPipe
- **Category:** Business Commerce MCP Servers
- **Source URL:** https://github.com/jobspipe/mcp
- **Website:** https://jobspipe.dev
- **MCP Endpoint:** `https://mcp.jobspipe.dev/mcp` (Streamable HTTP, OAuth or Bearer API key)
- **Docs:** https://docs.jobspipe.dev/ai-agents/mcp
- **License:** MIT
- **Tags:** `jobs`, `job-search`, `remote`, `oauth`

## Features

- `search_jobs` exposes filters for location, salary, seniority, skills, visa stance, language and work arrangement.
- `create_signal` saves a search and notifies new matches by email, Slack or webhook.
- A smaller no-key server at `https://jobspipe.dev/mcp` serves real postings for evaluation.

## Setup

- Add `https://mcp.jobspipe.dev/mcp` as a remote MCP server and sign in with OAuth, or send a JobsPipe API key as a Bearer header. A free account is available.
