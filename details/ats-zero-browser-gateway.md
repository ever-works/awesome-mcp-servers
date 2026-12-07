# ATS Zero-Browser Gateway

MCP server that returns the open jobs of Workday, Greenhouse, Lever and Ashby career sites as normalized JSON, with change tracking for added, updated and removed jobs. Extraction runs as a hosted Apify Actor.

## Basic Info

- **Name:** ATS Zero-Browser Gateway
- **Category:** Web Scraping
- **Source URL:** https://github.com/ginugokz/ats-zero-browser-gateway
- **Apify Actor:** https://apify.com/ginugokz/ats-zero-browser-gateway
- **License:** Apache-2.0
- **Tags:** `jobs`, `scraping`, `apify`, `local`

## Features

- One schema for four applicant tracking systems: Workday, Greenhouse, Lever and Ashby.
- Change tracking (`only_deltas`) returns only the jobs added, updated or removed since the previous run.
- Extracts salary text when the posting publishes it and strips recruiter emails and phone numbers.
- No headless browser, login or proxy.

## Setup

- Local: run the stdio server from the repository (tool `scrape_ats_jobs`) with `APIFY_TOKEN` set to your Apify API token.
- Hosted: add the Actor to the Apify MCP server at `https://mcp.apify.com/?tools=ginugokz/ats-zero-browser-gateway`.
