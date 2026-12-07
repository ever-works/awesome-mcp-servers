# BeachFinder

Read-only remote MCP server for finding beaches, lakes and swimming spots worldwide, with current planning conditions, activity searches and source-backed BeachFinder links.

## Basic Info

- **Name:** BeachFinder
- **Category:** Travel Transportation
- **Source URL:** https://github.com/troulin-a11y/BeachFinder-mcp
- **Website:** https://getbeachfinder.com/ai-search
- **MCP Endpoint:** `https://getbeachfinder.com/mcp` (Streamable HTTP)
- **MCP Registry:** `com.getbeachfinder/beachfinder`
- **Tags:** `travel`, `weather`, `remote`, `hosted`

## Features

- Searches about 184,900 beaches, lakes and swimming spots by destination or by a location the user agrees to share.
- Compares water and air temperature, wind, UV, waves and currents where coverage exists.
- Finds spots for surf, diving, snorkeling, rivers, whitewater and vanlife, plus local activity providers and travel guides.
- Each result carries its sources, freshness, a confidence label and a link to the BeachFinder page; responses also include a separate equipment shop suggestion.
- It never labels swimming as safe: official closures, beach flags and lifeguards take priority.

## Setup

- Add `https://getbeachfinder.com/mcp` as a remote MCP server or custom connector. The public read-only tools need no account or API key.
- The public repository holds directory metadata and documentation; the server is hosted by BeachFinder.
