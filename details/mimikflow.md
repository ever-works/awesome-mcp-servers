# MimikFlow

MimikFlow is an AI SDR: it finds hot leads (dated buying signals such as fundraising, hiring or a new role, people engaging with your posts or a competitor's posts, profile visitors), works them across LinkedIn, email and WhatsApp, finds their phone numbers for a call list, and books the meetings. Its hosted MCP server lets an assistant work those leads.

## Connection

- Hosted endpoint: `https://mimikflow.com/api/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE (S256) and dynamic client registration. A MimikFlow account is required; no API key.
- Setup documentation: https://mimikflow.com/features/mcp
- MCP Registry: com.mimikflow/mcp
- Website: https://mimikflow.com
- Manifests, plugins and Agent Skills: https://github.com/mohamedalani/mimikflow-mcp

Works with ChatGPT, Claude, Cursor, Codex, Gemini CLI and other MCP clients that support remote servers with OAuth.

## What it can do

- See hot leads and why they are hot (buying signal, post engagement, profile visit, with dates), and who to call first
- Follow a prospect across LinkedIn, email and WhatsApp from one thread; add hot leads to the email sequence, look up a phone number
- Review drafts waiting for approval and conversations handed to a human, and send replies
- Monitor pipeline stats, campaigns and booked meetings; adjust targeting and campaign settings

MimikFlow never places calls itself: phone numbers go to a call list the user works. Paid plans start at 97 EUR/month, with a 14-day free trial and no card required.

The hosted service is proprietary. The public repository holds the connector manifests, plugins and two Agent Skills (MIT); the server runs at mimikflow.com.
