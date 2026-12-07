# Juncts

Juncts is one inbox for LinkedIn, WhatsApp, Instagram, X and Telegram DMs. Its hosted MCP server lets an assistant read, search, label, draft and send messages at an access level the user sets.

## Connection

- Hosted endpoint: `https://juncts.com/api/connectors/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth with PKCE. A Juncts account is required.
- Setup documentation: https://juncts.com/docs/mcp-setup
- MCP Registry: com.juncts/inbox
- Website: https://juncts.com/mcp?utm_source=ever-works&utm_medium=directory&utm_campaign=mcp-dirs

The endpoint relays to the user's open Juncts tab, so Juncts must be open in a desktop Chromium browser with the Juncts extension installed.

## Access levels

- Read: list, read and search conversations
- Drafts: also save replies for the user to review
- Organize: also label, archive, snooze and star
- Full: also send messages, delete conversations and answer invitations

Cloud connections are off until the user opts in, and the user picks a level when authorizing. The account-wide limit starts at Full and can be lowered in Settings.

## Pricing

14-day free trial, no card required, then from $7.99 a month. The hosted service is proprietary.
