# GMapsScraper MCP

MCP server for gmapsscraper.io that searches Google Maps and returns business data such as names, addresses, phone numbers, emails, websites, ratings and categories.

## Basic Info

- **Name:** GMapsScraper MCP
- **Category:** Web Scraping
- **Source URL:** https://github.com/gmapsscraper/gmapsscraper-mcp
- **Website:** https://gmapsscraper.io
- **npm:** `@gmapsscraper/mcp`
- **License:** MIT
- **Tags:** `google-maps`, `scraping`, `local`

## Features

- `scrape_google_maps` runs a search and waits for the results; `start_scrape_job` and `get_scrape_results` run it in the background.
- `get_credits` shows the remaining balance. Each scrape costs 2 credits, and the free tier has 10.

## Setup

- Run `npx -y @gmapsscraper/mcp` as a stdio server with `GMAPSSCRAPER_API_KEY` set to a key from the gmapsscraper.io dashboard.
