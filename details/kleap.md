# Kleap

MCP server and CLI that let an AI agent create, edit and publish live websites on Kleap, with hosting, a database, forms, analytics and domains included.

## Basic Info

- **Name:** Kleap
- **Category:** Website Builder
- **Source URL:** https://github.com/kleaphq/cli
- **Website:** https://kleap.co/mcp
- **MCP Endpoint:** `https://kleap.co/api/mcp` (Streamable HTTP)
- **License:** MIT
- **Tags:** `website-builder`, `hosting`, `deployment`, `cli`, `remote`

## Features

- Create a site from a description, or write and edit its files directly, then publish it to a live URL.
- A site is reported as published only once the new version is actually serving.
- Read and write rows in the site's Postgres database, read form submissions, analytics and Search Console data.
- Search, connect or start buying domains (the user completes any payment).

## Setup

- Remote: add `https://kleap.co/api/mcp` to an MCP client.
- Local: `npx -y kleap-cli auth login`, then run `kleap mcp` as a stdio server, or use the same package as a CLI from a shell agent.
