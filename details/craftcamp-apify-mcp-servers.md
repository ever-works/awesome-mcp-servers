# CraftCamp Apify Web Intelligence MCP Servers

A suite of five hosted, stateless Streamable HTTP MCP servers running on Apify (16 read-only tools total), listed on the Official MCP Registry (`io.github.CraftCamp1/*`), with a zero-dependency Node.js stdio bridge for stdio-only clients.

## Connection

- Bundled endpoint (all 5 servers): `https://mcp.apify.com/?tools=salmon_chaparral/ats-career-jobs-mcp,salmon_chaparral/domain-contact-tech-enricher,salmon_chaparral/shopify-store-intel,salmon_chaparral/seo-llms-auditor,salmon_chaparral/mobile-app-store-intel`
- Individual endpoints:
  - Multi-ATS Career Jobs: `https://mcp.apify.com/?tools=salmon_chaparral/ats-career-jobs-mcp`
  - Domain Contact & Tech Stack Enricher: `https://mcp.apify.com/?tools=salmon_chaparral/domain-contact-tech-enricher`
  - Shopify Store Intel: `https://mcp.apify.com/?tools=salmon_chaparral/shopify-store-intel`
  - Technical SEO & `llms.txt` AI Auditor: `https://mcp.apify.com/?tools=salmon_chaparral/seo-llms-auditor`
  - Mobile App Store Intel (iOS & Android): `https://mcp.apify.com/?tools=salmon_chaparral/mobile-app-store-intel`
- Transport: Streamable HTTP (or local stdio via `npx -y github:CraftCamp1/apify-mcp-servers all`)
- Authentication: Apify OAuth or `Authorization: Bearer <APIFY_TOKEN>`
- Docs & directory hub: https://craftcamp1.github.io/apify-mcp-servers/
- Repository: https://github.com/CraftCamp1/apify-mcp-servers

## What it can do

- **Multi-ATS Career Jobs MCP** (`extract_company_jobs`, `detect_company_ats`, `search_jobs_across_companies`): Extract normalized open roles from Greenhouse, Lever, Ashby, SmartRecruiters, Workable, Recruitee, Teamtailor, and JSON-LD career pages.
- **Domain Contact & Tech Stack Enricher** (`enrich_domain`, `verify_email_hygiene`, `detect_tech_stack`): Crawl company contact pages, check DNS/MX/SPF/DMARC deliverability, and detect 70+ web technologies.
- **Shopify Store Intel** (`profile_shopify_store`, `detect_shopify_apps`, `extract_shopify_products`): Verify Shopify storefronts, detect 120+ installed apps/pixels, analyze catalog pricing/stock, and export products.
- **Technical SEO & `llms.txt` AI Auditor** (`audit_page_seo`, `audit_ai_readiness`, `extract_sitemap_urls`): Run technical SEO scoring, check `robots.txt` AI crawler directives (`GPTBot`, `ClaudeBot`, `PerplexityBot`), validate `/llms.txt`, and parse recursive sitemaps.
- **Mobile App Store Intel** (`search_mobile_apps`, `get_app_profile`, `get_app_reviews`, `get_app_store_charts`): Search iOS App Store and Google Play, fetch app metadata, filter paginated user reviews, and pull Apple App Store charts by country.

## Pricing

Runs on the user's own Apify account with Pay-Per-Event billing on successful results only (Apify's free plan includes $5/month in platform credits). Current rates are listed on each Apify Store Actor page.
