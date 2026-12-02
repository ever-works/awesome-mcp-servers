# Recall Kitchen

Recall Kitchen is a hosted MCP server for searching government product recall notices. It covers U.S. CPSC, FDA, USDA FSIS, and NHTSA recalls, plus Health Canada / CFIA recalls and safety alerts. Tools support keyword, product name, UPC, and vehicle make/model lookups, and fetching a full notice. Each result links to the official agency notice.

- **Endpoint:** `https://app.recallkitchen.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** No OAuth. A free API key via the `X-API-Key` header, or an anonymous free tier with pay-per-call x402 after the quota
- **Docs:** [Recall Kitchen MCP documentation](https://recallkitchen.com/docs)
- **Go client:** [Recall-Kitchen/rk-mcp](https://github.com/Recall-Kitchen/rk-mcp)
