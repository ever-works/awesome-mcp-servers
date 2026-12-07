# The Network Tools

Hosted read-only MCP server for DNS records, MX routing, SPF and DMARC checks, HTTP security headers and ICANN RDAP domain lookups.

## Basic Info

- **Name:** The Network Tools
- **Category:** Cloud & DevOps MCP Servers
- **Source URL:** https://thenetworktools.com/docs/mcp
- **MCP Endpoint:** `https://thenetworktools.com/mcp` (Streamable HTTP, no API key)
- **MCP Registry:** `com.thenetworktools/network-tools`
- **Tags:** `dns`, `network`, `security`, `remote`

## Features

- `dns_lookup`, `mx_lookup`, `spf_check`, `dmarc_check`, `security_headers_check` and `whois_lookup` (RDAP).
- All tools are read-only; the public endpoint is rate-limited to 60 requests per minute per IP.
- An extended JSON-RPC endpoint at `https://thenetworktools.com/api/mcp` exposes 12 tools, adding IP intelligence, SSL certificate, DNSBL reputation, subdomain and latency checks.

## Setup

- Add `https://thenetworktools.com/mcp` as a remote MCP server. No account is needed.
