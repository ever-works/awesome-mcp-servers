## Overview

Keenable is a web search engine built for AI agents. This MCP server gives an
agent live web search and page fetch as tools.

## Connection

- Hosted endpoint: `https://api.keenable.ai/mcp` (Streamable HTTP)
- Auth: send an API key in the `X-API-Key` header (`KEENABLE_API_KEY`) for your own rate limits; keyless use is also possible
- Keyless endpoint: `https://api.keenable.ai/mcp-public`
- stdio bridge for clients that need a command: `npx -y @keenable/mcp`
- Docs: https://docs.keenable.ai/mcp-server

## Tools

- `search_web_pages`: live web search with site, exclude-domain and date filters
- `fetch_page_content`: read up to 20 URLs as clean markdown

## License

The repository is MIT licensed.
