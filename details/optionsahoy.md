# OptionsAhoy

Free remote MCP server for US equity-compensation tax planning: ISO exercise and AMT planning, NSO and RSU sell-versus-hold, RSU lot ordering, single-stock concentration and protective put pricing, and Section 1202 QSBS checks. Deterministic calculations with federal and state tax tables.

## Basic Info

- **Name:** OptionsAhoy
- **Category:** Finance & Fintech
- **Source URL:** https://github.com/AlvisoOculus/optionsahoy-mcp
- **MCP Endpoint:** `https://optionsahoy.com/mcp`
- **Docs:** https://optionsahoy.com/for-agents
- **Tags:** `finance`, `taxes`, `remote`

## Tools

- `amt_iso_optimize`: multi-year ISO exercise schedules with AMT.
- `nso_calculate` and `rsu_sell_vs_hold`: NSO exercise tax and RSU sell-versus-hold.
- `rsu_lot_optimize` and `equity_funding_plan`: lot ordering and sell schedules for a cash target.
- `concentration_analyze` and `protective_put_price`: single-stock concentration and hedge pricing.
- `qsbs_check`: Section 1202 QSBS qualification.

## Setup

Remote HTTP endpoint `https://optionsahoy.com/mcp`, no authentication. A Dockerfile in the repository runs it over stdio. MIT licensed.
