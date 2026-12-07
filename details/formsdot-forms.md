# forms. (formsdot)

forms. fills official U.S. government forms (IRS, USCIS, U.S. Department of State) from a short conversation in ChatGPT, Claude or any MCP client. It uses the official PDF, writes each answer to the mapped field, asks instead of guessing when something is missing, and returns a private review link.

## Connection

- Hosted endpoint: `https://app.formsdot.com/mcp`
- Transport: Streamable HTTP
- Authentication: none
- Website: https://formsdot.com
- Setup and metadata: https://github.com/benjammartin/formsdot-mcp
- MCP Registry: io.github.benjammartin/forms

## What it can do

- `list_forms`: list the forms it can fill now, optionally filtered by a form number or a few words
- `get_form`: return every question needed for one form, grouped by section, with answer types and conditions
- `fill_form`: fill the official PDF from the answers and return a private review URL

Forms available today: W-9, W-4, 1040 (2025), DS-82, 4868, 8821, 8822, SS-4, W-7 and AR-11.

The preview is free. Downloading a filled PDF costs $4.90 per form, with no subscription. The user prints, signs and files the form themselves. forms. is not affiliated with any government agency.

The hosted service is proprietary. The public repository holds setup instructions and MCP metadata; the server runs at app.formsdot.com.
