# Mailcoach MCP Server

Official hosted MCP server for Mailcoach: read email lists, subscribers, campaigns, templates and campaign statistics, and optionally draft campaigns and templates and send test emails.

## Basic Info

- **Name:** Mailcoach MCP Server
- **Category:** Email Marketing
- **Source URL:** https://www.mailcoach.app/docs/integrations/mcp-server/
- **MCP Endpoint:** `https://mcp.mailcoach.app` (Streamable HTTP, OAuth)
- **Self-hosted docs:** https://www.mailcoach.app/self-hosted/docs/v10/other/mcp-server/
- **Tags:** `email-marketing`, `newsletter`, `campaigns`, `remote`, `oauth`

## Features

- Read access by default: email lists, subscribers, campaigns and their statistics, campaign templates and recent transactional mail log items.
- Optional write access to create and update draft campaigns and templates and to send test emails.
- No tool sends a campaign to a full audience, and results follow your existing Mailcoach permissions.
- You choose which teams the assistant can access when you approve the connection.

## Setup

- Add `https://mcp.mailcoach.app` as a remote MCP server or custom connector and approve the OAuth prompt. Clients without remote HTTP support can use `npx -y mcp-remote https://mcp.mailcoach.app`.
- Self-hosted Mailcoach installations run their own MCP server, described in the self-hosted documentation.
