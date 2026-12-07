# PinnFeed

PinnFeed is an API for Pinnacle sports odds, prematch and live. Its hosted MCP server lets an AI assistant search events and read prices with the no-vig fair price and margin on every outcome, spot the biggest recent price drops and pull closing odds for closing-line analysis.

## Connection

- Hosted endpoint: `https://pinnfeed.io/mcp`
- Transport: Streamable HTTP
- Authentication: a PinnFeed API key as `Authorization: Bearer <key>` (or `x-api-key`; `?key=` for clients that cannot send headers)
- Claude Code: `claude mcp add --transport http pinnfeed https://pinnfeed.io/mcp --header "Authorization: Bearer YOUR_KEY"`
- Setup documentation: https://pinnfeed.io/docs/mcp
- Client configs (MIT): https://github.com/pinnfeed/pinnfeed-mcp

## What it can do

8 read-only tools:

- `get_account`: plan, sports, rate limit, daily quota and data delay
- `list_sports`: sports with live and prematch event counts
- `search_events`: find events by sport, team or league text
- `get_live_odds` and `get_prematch_odds`: decimal and American prices, no-vig fair odds, margin and max stake
- `get_event`: one event with every market
- `get_drops`: biggest price drops in the last 1 to 60 minutes
- `get_closing_odds`: the last prematch price before kickoff (Builder plan and above)

Markets: moneyline/1X2, handicaps and totals.

## Pricing

Free plan: 2 sports, data 30 seconds late, 1,000 requests a day, no card. Paid plans are real time: https://pinnfeed.io/pricing

For adults (18+). PinnFeed is not affiliated with Pinnacle.
