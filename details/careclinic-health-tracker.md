# CareClinic Health Tracker

Official remote MCP server for CareClinic: lets an assistant read your medication schedule and recent symptom, mood and sleep activity, build insights, and prepare log entries you confirm in the app.

## Basic Info

- **Name:** CareClinic Health Tracker
- **Category:** Health & Wellness
- **Source URL:** https://github.com/tandemloop/careclinic_mcp
- **Website:** https://careclinic.io/careclinic-mcp/
- **MCP Endpoint:** `https://mcp.careclinic.io/mcp` (Streamable HTTP, OAuth 2.0)
- **Tags:** `health`, `wellness`, `remote`, `oauth`

## Features

- Today's medication and supplement schedule with doses and status.
- Recent symptom, mood, medication and sleep activity, with notes and internal IDs left out.
- Observational insights: basic counts on free accounts, detailed reports on paid plans.
- Symptom, mood and sleep entries are prepared as a preview and written only after you confirm them.

## Setup

- Add `https://mcp.careclinic.io/mcp` as a custom connector and sign in with your CareClinic account. No package or API key is needed.
