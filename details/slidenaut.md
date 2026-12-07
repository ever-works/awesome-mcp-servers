# Slidenaut

Hosted MCP server for making and posting TikTok and Instagram slideshows: an agent picks a hook shape, renders 9:16 and 4:5 slides inside each app's safe zones, posts or schedules them to connected accounts, and reads each post's views and saves to write the next ones.

## Basic Info

- **Name:** Slidenaut
- **Category:** Marketing & Sales MCP Servers
- **Source URL:** https://github.com/tomoyaf/slidenaut-mcp
- **Website:** https://slidenaut.com
- **Tags:** `social-media`, `tiktok`, `instagram`, `marketing`, `remote`, `oauth`

## Features

- 26 tools for research, writing, rendering, publishing and reading results.
- Hook shapes taken from slideshows that grew, with links to the posts they came from.
- Slides rendered at 9:16 for TikTok and 4:5 for Instagram, with text kept inside the safe zones.
- Posts now or on a schedule, to the accounts connected in Slidenaut.
- Reads each post's views and saves, so the agent can write the next hooks from what worked.
- 25 languages.

## Setup

- Endpoint: `https://slidenaut.com/mcp` (Streamable HTTP), OAuth 2.1 sign-in or an API key.
- Claude Code: `claude mcp add --transport http --scope user slidenaut https://slidenaut.com/mcp`.
- Docs: https://slidenaut.com/docs

## Pricing

- 7-day free trial (card needed), then $15/mo for the first 10 subscribers and $19/mo for the next 20; 2 accounts included.
