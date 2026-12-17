# Awesome E-Commerce AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Validate Entries](https://github.com/gmvdotdev/awesome-ecommerce-ai/actions/workflows/validate-pr.yml/badge.svg)](https://github.com/gmvdotdev/awesome-ecommerce-ai/actions/workflows/validate-pr.yml)
[![GMV Directory](https://img.shields.io/badge/Directory-gmv.dev-111827.svg)](https://gmv.dev)

> A curated, affiliate-free directory of verified E-Commerce AI tools, Model Context Protocol (MCP) servers, open Agent Skills (`SKILL.md`), free browser utilities, and open datasets — open to GitHub Pull Requests and synced for review with [gmv.dev](https://gmv.dev) and [`mcp.gmv.dev`](https://gmv.dev/mcp).

Every entry links to a real, publicly verifiable project or documentation page with transparent read/write permission notes, zero affiliate parameters, and zero pay-to-play placements.

## Contents

- [Official & Remote MCP Servers](#official--remote-mcp-servers)
- [Offline & Local Open-Source MCP Servers](#offline--local-open-source-mcp-servers)
- [Open-Source E-Commerce Agent Skills (SKILL.md)](#open-source-e-commerce-agent-skills-skillmd)
- [Free Browser-Only E-Commerce Calculators & Utilities](#free-browser-only-e-commerce-calculators--utilities)
- [Open Datasets, Research Reports & Live Feeds](#open-datasets-research-reports--live-feeds)
- [How to Submit](#how-to-submit)

## Official & Remote MCP Servers

- [Adyen MCP Server](https://github.com/Adyen/adyen-mcp) - Official Adyen MCP server for inspecting payment sessions, webhooks, payout accounts, and checkout APIs (Read & write).
- [AI ToolsHub Seller Intel MCP](https://github.com/xuan666-lab/seller-ai-mcp) - Remote Streamable HTTP MCP server that estimates Shopify AI support bills, compares seller tools and looks up MCP trust records (Read-only).
- [Amazon SP-API MCP](https://github.com/amzn/selling-partner-agentic-toolkit) - Official Amazon Selling Partner agentic toolkit for FBA inventory, orders, and settlement reporting (Read-only).
- [Apify Actors MCP](https://github.com/apify/apify-mcp-server) - Official remote Streamable HTTP MCP server for running e-commerce price scrapers and catalog crawlers (Read-only).
- [commercetools Commerce MCP](https://github.com/commercetools/commerce-mcp) - Official commercetools MCP server for reviewing carts, shipping options, promotions, products, and store orders (Read & write).
- [Contentful MCP Server](https://github.com/contentful/contentful-mcp-server) - Official Contentful MCP server for inspecting localized product copy, content entries, and storefront assets (Read & write).
- [Crossmart MCP](https://github.com/crossmart-io/crossmart) - Remote Streamable HTTP MCP server for managing Crossmart catalogs, listings, and orders from AI agents (Read & write).
- [Easyship Shipping MCP](https://developers.easyship.com/docs/easyship-mcp-server) - Official Easyship MCP server for comparing carrier rates, buying shipping labels, and tracking parcels (Read & write).
- [GMV Directory MCP](https://gmv.dev/mcp) - Free, zero-auth Streamable HTTP MCP server (`https://mcp.gmv.dev`, `dev.gmv/gmv-mcp`) for searching 525+ verified e-commerce AI tools (Read-only).
- [Gorgias MCP](https://github.com/gorgias/mcp-cookbook) - Official Gorgias MCP integration guide for querying support tickets, tags, macros, and customer order threads (Read-only).
- [Klaviyo MCP](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server) - Official Klaviyo remote MCP server connecting AI assistants to campaigns, segments, profiles, and flow metrics (Read & write).
- [MakeBox for Etsy](https://makebox.ai/) - Remote Streamable HTTP Etsy MCP server and studio for SEO listings, product visuals, and approval-gated shop edits (Read & write, approval-gated).
- [Medusa Cloud MCP](https://github.com/medusajs/medusa-mcp-plugin) - Official Medusa plugin exposing Medusa Cloud store orders, products, customers, and API routes to agents (Read-only).
- [PayPal Agent Toolkit MCP](https://github.com/paypal/agent-toolkit) - Official PayPal remote MCP server for creating invoices, tracking orders, processing refunds, and inspecting disputes (Read & write).
- [Perplexity Merchant MCP](https://github.com/perplexityai/modelcontextprotocol) - Official Perplexity MCP server for checking merchant product visibility, research citations, and catalog answers (Read-only).
- [Razorpay MCP Server](https://github.com/razorpay/razorpay-mcp-server) - Official Razorpay MCP server for reconciling payments, settlements, refunds, and merchant order payouts (Read & write).
- [Saleor MCP Server](https://github.com/saleor/saleor-mcp) - Official Saleor GraphQL MCP server for checking warehouse stock allocations, product catalogs, and store orders (Read-only).
- [Ship.com MCP](https://www.ship.com/api/mcp) - Official remote Streamable HTTP MCP server for checking Ship.com orders, comparing carrier rates, and purchasing labels (Read & write).
- [Shopify Dev MCP](https://shopify.dev/docs/api/ai-toolkit) - Official Shopify developer MCP server for validating GraphQL Admin/Storefront queries, Liquid themes, and Functions (Read-only).
- [Shopify Storefront MCP](https://shopify.dev/docs/apps/build/storefront-mcp) - Official per-store Shopify MCP endpoint enabling AI agents to search product catalogs, read policies, and build carts (Read-only).
- [Square MCP Server](https://github.com/square/square-mcp-server) - Official Square MCP server for querying Square catalogs, POS orders, customer profiles, and payments (Read & write).
- [StoreTechScan](https://storetechscan.com/) - Remote Streamable HTTP MCP server and API for inspecting e-commerce tech stacks, Shopify apps, and live product prices (Read-only).
- [Stripe MCP](https://docs.stripe.com/mcp) - Official Stripe remote MCP server for querying revenue, subscriptions, customers, refunds, and disputes (Read & write).
- [Xero MCP Server](https://github.com/XeroAPI/xero-mcp-server) - Official Xero MCP server for reviewing wholesale invoices, credit notes, contacts, and e-commerce accounting records (Read & write).

## Offline & Local Open-Source MCP Servers

- [AdLoop Google Ads & GA4 MCP](https://github.com/kLOsk/adloop) - Open-source local MCP server for auditing Google Ads, GA4, and Microsoft Ads campaigns with dry-run previews (Read & write, approval-gated).
- [Etsy Open API v3 MCP](https://github.com/aserper/etsy-mcp) - Open-source local `stdio` MCP server for managing Etsy shop listings, inventory, shipping profiles, orders, and reviews (Read & write).
- [GA4 E-Commerce MCP](https://github.com/googleanalytics/google-analytics-mcp) - Official Google Analytics local MCP server for querying GA4 e-commerce funnels, cart drop-offs, and conversion metrics (Read-only).
- [GMV Chargeback & Dispute MCP](https://github.com/gmvdotdev/chargeback-dispute-mcp) - Offline zero-network MIT MCP (`dev.gmv/chargeback-dispute-mcp`) for CE 3.0 evidence scoring, Visa/MC playbooks, VAMP risk, and ROI (Read-only).
- [GMV E-Commerce Profit & Growth MCP](https://github.com/gmvdotdev/ecommerce-profit-mcp) - Offline zero-network MIT MCP server (`dev.gmv/ecommerce-profit-mcp`) for BigInt-cent P&L, 2026 FBA fees, ROAS, and RFM (Read-only).
- [GMV E-Commerce Toolkit MCP](https://github.com/gmvdotdev/ecommerce-toolkit-mcp) - Offline zero-network MIT MCP server (`dev.gmv/ecommerce-toolkit-mcp`, Glama Grade A) for GTIN, JSON-LD, feeds, ABC, safe-zones, calendar (Read-only).
- [GMV Email Lifecycle & Klaviyo MCP](https://github.com/gmvdotdev/email-lifecycle-klaviyo-mcp) - Offline zero-network MIT MCP (`dev.gmv/email-lifecycle-klaviyo-mcp`) for RFM cohorts, 102KB Gmail checks, warmup, and flows (Read-only).
- [GMV Google Shopping Feed MCP](https://github.com/gmvdotdev/google-shopping-feed-mcp) - Offline zero-network MIT MCP (`dev.gmv/google-shopping-feed-mcp`) for GMC feed audits, GS1 GTIN checks, titles, and BigInt tROAS (Read-only).
- [GMV Marketplace Listing MCP](https://github.com/gmvdotdev/marketplace-listing-mcp) - Offline zero-network MIT MCP (`dev.gmv/marketplace-listing-mcp`) for 249-byte Amazon SEO, FDA/EPA compliance, VOC, and A+ checks (Read-only).
- [GMV Pricing & Inventory Ops MCP](https://github.com/gmvdotdev/pricing-inventory-ops-mcp) - Offline zero-network MIT MCP (`dev.gmv/pricing-inventory-ops-mcp`) for tariff landed cost, BOGO margin, EOQ, dead stock, and PIM (Read-only).
- [GMV Returns & Fraud Ops MCP](https://github.com/gmvdotdev/returns-fraud-ops-mcp) - Offline zero-network MIT MCP (`dev.gmv/returns-fraud-ops-mcp`) for RMA policy scoring, return-fraud risk, refund impact, and carrier SLA (Read-only).
- [GMV Shopify UCP & Commerce MCP](https://github.com/gmvdotdev/shopify-ucp-commerce-mcp) - Offline zero-network MIT MCP (`dev.gmv/shopify-ucp-commerce-mcp`) for Shopify `/api/ucp/mcp`, JSON-LD, AI robots, and llms.txt audits (Read-only).
- [GMV Storefront CRO & SEO MCP](https://github.com/gmvdotdev/storefront-cro-mcp) - Offline zero-network MIT MCP server (`dev.gmv/storefront-cro-mcp`) auditing Liquid, PDP CRO, Klaviyo 102KB email, SEO, GMC, UTM/PII (Read-only).
- [Keepa Amazon Research MCP](https://github.com/cosjef/keepa_MCP) - Open-source local MCP server fetching Amazon ASIN price history, Buy Box trends, and Keepa sales rank velocity (Read-only).
- [Meta Ads MCP](https://github.com/pipeboard-co/meta-ads-mcp) - Open-source local MCP server pulling Meta Ads campaign ROAS, creative spend, and ad fatigue metrics into coding agents (Read-only).
- [Odoo Warehouse & ERP MCP](https://github.com/erpipe-org/mcp-odoo) - Open-source local MCP server for inspecting Odoo stock levels, low-inventory items, and open purchase orders (Read-only).
- [Printful Print-on-Demand MCP](https://github.com/Purple-Horizons/printful-mcp) - Open-source local MCP server for browsing Printful catalogs, creating mockups, and checking POD fulfillment orders (Read & write).
- [Ryze Shopify Analytics MCP](https://github.com/Ryze-AI-Adgent/shopify-mcp) - Open-source local MCP server for analyzing Shopify orders, refunds, customer cohorts, and SKU performance (Read-only).
- [Shiprocket MCP](https://github.com/bfrs/shiprocket-mcp) - Open-source local MCP server for checking Shiprocket couriers, serviceability, delivery estimates, orders, and tracking (Read-only).
- [ShipStation MCP](https://github.com/shipstation/mcp-shipstation-api) - Official ShipStation local MCP server for comparing carrier rates, inspecting fulfillment batches, and tracking shipments (Read & write).
- [Shopify GraphQL MCP](https://github.com/GeLi2001/shopify-mcp) - Community local MCP server for querying and updating Shopify products, orders, and customers via Admin GraphQL (Read & write).
- [WooCommerce MCP](https://developer.woocommerce.com/docs/features/mcp/) - Official WooCommerce MCP integration exposing products, orders, coupons, and stock levels to AI agents (Read & write).

## Open-Source E-Commerce Agent Skills (SKILL.md)

- [GMV Ad Creative Agent Skills](https://gmv.dev/skills/ad-creatives) - 6 offline MIT Playwright skills for rendering static comparison, anatomy callout, social-proof, and carousel e-commerce ads (Read-only).
- [GMV E-Commerce Skills Collection (v1.5.0)](https://github.com/gmvdotdev/skills) - 44 MIT-licensed, strictly read-only `SKILL.md` skills for Claude Code, Codex CLI, Cursor, Gemini CLI, and Shopify Sidekick (Read-only).
- [GMV Listing & Amazon A+ Agent Skills](https://gmv.dev/skills/listing-aplus) - Offline MIT skills for Amazon A+ comparison modules, PDP spec dimension cards, catalog SEO, and Google/Meta Shopping feed QA (Read-only).
- [GMV Product Studio Photography Skills](https://gmv.dev/skills/product-studio) - 7 MIT studio photography skills (clean packshot shadow plus 6 BYOK image styles with offline `--dry-run` preview) (Read-only).
- [GMV Promo Video Reel Skills](https://gmv.dev/skills/promo-videos) - 11 MIT vertical promo and kinetic motion video skills (unboxing, PAS, launch, price-drop, founder hook, creator reaction) (Read-only).
- [GMV Store Ops & Lifecycle Agent Skills](https://gmv.dev/skills/store-ops) - Offline MIT skills for profit audits, ROAS analysis, ABC inventory, RFM win-back campaigns, and abandoned cart lifecycle flows (Read-only).
- [GMV Storefront UI & CRO Agent Skills](https://gmv.dev/skills/storefront) - Offline MIT skills generating Shopify Liquid checkout trust/urgency kits and PDP bundle modules with mobile/desktop preview (Read-only).
- [Shopify Sidekick Read-Only Prompts](https://gmv.dev/sidekick-prompts) - Free library of read-only Shopify Sidekick prompt templates for analytics, inventory, lifecycle email, and merchandising audits (Read-only).

## Free Browser-Only E-Commerce Calculators & Utilities

- [2026–2027 E-Commerce Retail Calendar](https://gmv.dev/free-tools/ecommerce-calendar) - Interactive peak-season retail and promotional drop calendar with `.ics` export and no login required.
- [Google & Meta Shopping Feed QA](https://gmv.dev/free-tools/shopping-feed-qa) - Browser-only Google Merchant Center and Meta Commerce feed auditor with bulk GS1 GTIN barcode validation.
- [Inventory ABC & Reorder Calculator](https://gmv.dev/free-tools/inventory-abc-calculator) - Client-side SKU ABC classification, safety stock, and reorder point planner from CSV exports.
- [Product Schema & Rich Snippets Checker](https://gmv.dev/free-tools/product-schema-checker) - Instant Product JSON-LD structured data validator checking Google Merchant listing eligibility in the browser.
- [RFM Customer Segment Calculator](https://gmv.dev/free-tools/rfm-segment-calculator) - Local browser Recency-Frequency-Monetary cohort scorer for identifying VIP, loyal, and at-risk shoppers.
- [Short-Form Video Ad ROAS & Break-Even CPA Calculator](https://www.spokesx.com/tools/short-form-video-ad-roas-calculator) - Browser-only DTC e-commerce and TikTok Shop video ad ROAS, break-even CPA, creative fatigue refresh, and CSV/JSON UTM calculator (Read-only).
- [TikTok, Reels & Shorts Safe-Zone Previewer](https://gmv.dev/free-tools/tiktok-safe-zone) - Interactive 9:16 vertical video and static ad overlay checker preventing UI obstruction on TikTok, Reels, and Shorts.

## Open Datasets, Research Reports & Live Feeds

- [DTC Product Pack (CC0-1.0)](https://github.com/gmvdotdev/dtc-product-pack) - 12 public-domain `1200×1200` transparent RGBA synthetic DTC product PNGs and structured `manifest.json` for ad and layout testing.
- [E-Commerce AI Ecosystem Changelog](https://gmv.dev/changelog) - Chronological log of verified pricing shifts, new MCP servers, and platform updates across e-commerce AI.
- [E-Commerce AI Ecosystem Changelog RSS](https://gmv.dev/changelog.xml) - Machine-readable RSS 2.0 feed of GMV e-commerce AI ecosystem updates.
- [E-Commerce AI Pricing Index (CC-BY-4.0)](https://gmv.dev/reports/ecommerce-ai-pricing-index) - Live open dataset (HTML, CSV, JSON) benchmarking public pricing tiers across verified e-commerce AI tools.
- [E-Commerce MCP & Agent Skills Landscape (CC-BY-4.0)](https://gmv.dev/reports/ecommerce-mcp-and-agent-skills-landscape) - Live open dataset (HTML, CSV, JSON) tracking e-commerce MCP servers, Agent Skills, licenses, and platform coverage.
- [E-Commerce Platform AI Ecosystem Comparison (CC-BY-4.0)](https://gmv.dev/reports/ecommerce-platform-ai-ecosystem-comparison) - Open benchmark dataset comparing AI tool, MCP, and skill ecosystems across Shopify, WooCommerce, Amazon, Etsy, and TikTok Shop.
- [GMV E-Commerce AI Open Datasets (CC-BY-4.0)](https://github.com/gmvdotdev/ecommerce-ai-open-data) - Versioned CC-BY-4.0 JSON and CSV snapshots of 489+ verified e-commerce AI tools, MCPs, skills, and pricing tiers with SHA-256 checksums.
- [GMV LLM Directory Index (llms.txt)](https://gmv.dev/llms.txt) - Structured plain-text directory map of GMV tasks, tools, skills, free calculators, and datasets for LLM assistants.
- [GMV Unified E-Commerce Data Schema (MIT)](https://gmv.dev/schema) - Open v1.0 merchant CSV/JSON schema standardizing orders, line items, ad spend, inventory, and product catalog fields.
- [Layout Guard (MIT)](https://github.com/gmvdotdev/layout-guard) - Zero-dependency universal ESM library for detecting DOM collisions, text overflow, and vertical ad safe-zone breaches.
- [Theme Engine (MIT)](https://github.com/gmvdotdev/theme-engine) - Zero-dependency universal ESM OKLab/OKLCH perceptual color ramp generator and WCAG contrast resolver.

## How to Submit

Want to add an e-commerce AI tool, MCP server, Agent Skill (`SKILL.md`), free merchant utility, or open dataset?

1. **Pull Request (Recommended):** Read [CONTRIBUTING.md](CONTRIBUTING.md), add one entry in alphabetical order to `README.md`, and open a Pull Request. Automated CI checks URL cleanliness, deduplication, formatting, and live reachability.
2. **GitHub Issue:** Don't want to edit Markdown? Open a [Submit Entry issue](https://github.com/gmvdotdev/awesome-ecommerce-ai/issues/new?template=submit-entry.yml).
3. **Web Form:** Submit directly at [gmv.dev/submit](https://gmv.dev/submit).

Merged entries are also queued for editorial verification on [gmv.dev](https://gmv.dev/mcps) and the live [`mcp.gmv.dev`](https://gmv.dev/mcp) catalog.

**100% Free & White-Hat:** We never charge to list, never require GitHub stars, never ask for reciprocal backlinks or badges, and never accept affiliate links.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, GMV has waived all copyright and related or neighboring rights to this work under [CC0 1.0 Universal](LICENSE).
