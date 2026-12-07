# Vythos

Hosted MCP server for Vythos, a client playbook for freelancers, consultants and small agencies: gives AI tools the client rules, rates and past work each task needs and checks drafts against them.

## Basic Info

- **Name:** Vythos
- **Category:** Business Productivity
- **Source URL:** https://github.com/tech-Vythos/mcp
- **Website:** https://vythos.tech
- **Docs:** https://doc.vythos.tech
- **MCP Endpoint:** `https://api.vythos.tech/api/mcp/sse` (OAuth or API key)
- **MCP Registry:** `tech.vythos/mcp`
- **Tags:** `productivity`, `context`, `remote`, `oauth`

## Features

- `get_context` returns the client rules, day rates, payment terms and past work a task needs.
- `check_draft` checks quotes, proposals and client copy against your playbook before you send them.
- Connects sources such as Google Drive, Notion, Gmail, Slack, Harvest and Fireflies once for every AI tool.

## Setup

- Copy the server address from the AI tools page of your Vythos workspace. Chat apps sign in with OAuth; editors use an API key in a Bearer header.
