# Recall Kitchen

Hosted MCP server for searching government product recall notices from U.S. CPSC, FDA, USDA FSIS and NHTSA, plus Health Canada and CFIA, by keyword, product name, UPC or vehicle make and model. Each result links to the official agency notice.

## Basic Info

- **Name:** Recall Kitchen
- **Category:** Search Discovery MCP Servers
- **Source URL:** https://recallkitchen.com/docs
- **MCP Endpoint:** `https://app.recallkitchen.com/mcp`
- **Clients:** https://github.com/Recall-Kitchen/rk-mcp
- **Tags:** `government-data`, `search`, `x402`, `remote`

## Features

- Search recalls by keyword, product name, UPC, or vehicle make and model.
- Fetch the full text of a recall notice.
- Covers U.S. CPSC, FDA, USDA FSIS and NHTSA recalls, plus Health Canada and CFIA recalls and safety alerts.
- Every result links to the official agency notice.

## Setup

- Streamable HTTP endpoint `https://app.recallkitchen.com/mcp`, no OAuth.
- Use a free API key in the `X-API-Key` header, or the anonymous free tier with pay-per-call x402 after its quota.
