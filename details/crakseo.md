# CrakSEO

Hosted SEO MCP servers for keyword research, live Google results, backlinks, rank tracking, site audits, local SEO, AI search visibility, Search Console and URL indexing, plus agent skills that connect them.

## Basic Info

- **Name:** CrakSEO
- **Category:** SEO
- **Source URL:** https://docs.crakseo.com/seo-mcp/connect
- **Website:** https://crakseo.com
- **MCP Endpoint:** `https://crakseo.com/mcp/seo` (Streamable HTTP), plus one endpoint per tool family
- **Skills:** https://github.com/CrakSEO/skills
- **Plugins:** https://github.com/CrakSEO/crakseo-mcp-plugins
- **Tags:** `seo`, `keywords`, `backlinks`, `remote`

## Features

- Separate endpoints under `https://crakseo.com/mcp/`: `seo`, `serp-api`, `keyword-research`, `backlinks`, `rank-tracker`, `site-audit`, `local-seo`, `ai-visibility`, `url-indexing` and `search-console`.
- One open agent skill per endpoint tells the agent to connect the matching server instead of scraping.

## Setup

- Add an endpoint such as `https://crakseo.com/mcp/seo` as a remote MCP server, or install the skills with `npx skills add CrakSEO/skills`.
