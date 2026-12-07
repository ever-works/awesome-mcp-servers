# Secret MCP

Local MCP server that searches recent GDWEB design references and turns each result into its own implementation-ready design specification through MCP sampling.

## Basic Info

- **Name:** Secret MCP
- **Category:** Design Tools
- **Source URL:** https://github.com/yyeongjin/secret_mcp
- **npm:** `secret-design-mcp`
- **MCP Registry:** `io.github.yyeongjin/secret-mcp`
- **License:** MIT
- **Tags:** `design`, `frontend`, `local`, `stdio`

## Features

- Searches GDWEB for recent web design references.
- Sends one MCP sampling request per reference, so images and notes from different works never share a context.
- Writes one `DESIGN_INDEX` file per reference with layouts, navigation, pixel coordinates, colors, components and responsive notes traced to the screenshots.
- A separate local web app lets you review one work at a time with its source evidence.

## Setup

- Run `npx -y secret-design-mcp` as a local stdio server. It relies on the client's MCP sampling support.
