# Fenn.sh

Fenn.sh checks what ChatGPT, Claude, Gemini, Perplexity and Grok say about a local or service business and turns the gaps into site fixes and new pages. Its official hosted MCP server brings the audit and fix side into Claude, ChatGPT or any MCP client.

## Connection

- Hosted endpoint: `https://api.fenn.sh/mcp`
- Authentication: `Authorization: Bearer <API key>` (key from the Fenn dashboard, Settings → MCP & API)
- Docs and full tool list: https://fenn.sh/mcp
- Website: https://fenn.sh

## What it can do today

- `audit_issues`: AI-search readiness issues on a site, highest impact first
- `suggest_fixes`: the fixes that apply to those issues (proposes, does not write)
- `get_fix_prompt`: a self-contained prompt for one fix, to hand to a developer or AI coding tool
- `list_fix_tasks` / `draft_fix`: pending fixes and drafts
- `execute_fix` and `request_publish` never run directly; they queue the request for a person

Measurement tools (visibility reports, prompt tracking) are listed but currently answer "not measured yet" and point to the dashboard.

Paid plans from $29/month (https://fenn.sh/pricing). The hosted service is proprietary.
