# TheCrawler

Open-source (AGPL-3.0) web crawler and extractor with an MCP server: crawl pages to markdown, search and crawl, crawl sitemaps, and run structured extraction with validated contracts, plus PDF and DOCX parsing and JSON-LD and microdata extraction.

## Basic Info

- **Name:** TheCrawler
- **Category:** Web Scraping
- **Source URL:** https://github.com/manchittlab/TheCrawler
- **Tags:** `web-scraping`, `crawler`, `extraction`, `markdown`, `typescript`

## Tools

- `crawl` and `crawl_markdown`: crawl a page, optionally returning markdown.
- `search_and_crawl`: search the web and crawl the results.
- `crawl_sitemap`: crawl the pages of a sitemap.
- `extract_structured`: structured extraction with built-in contracts and optional OpenAI-compatible LLM extraction.

## Setup

Build from the `engine/` folder of the repository and run `node dist/mcp.js`. Also available as a pay-per-page actor on Apify.
