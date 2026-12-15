# Contributing to Awesome E-Commerce AI

Thank you for contributing! Every approved entry in `gmvdotdev/awesome-ecommerce-ai` is reviewed for inclusion in both [gmv.dev](https://gmv.dev) and the live read-only [`mcp.gmv.dev`](https://gmv.dev/mcp) catalog.

**100% Free — Zero Gimmicks:** Listing is completely free ($0). We **never** require GitHub stars, reciprocal backlinks, "featured on" badges, or paid fast-track fees to review or merge a pull request.

---

## Submission Rules

1. **One entry per Pull Request:** Submit a single tool, MCP server, Agent Skill, utility, or dataset per PR so each entry can be verified independently.
2. **Alphabetical order:** Insert your entry in strict alphabetical order within the most appropriate section of `README.md`.
3. **Exact line format:**
   ```markdown
   - [Project Name](https://canonical-url.example) - Concise factual 1-line description (Read-only).
   ```
4. **Concise factual descriptions (`<= 160` characters):** Keep the text after ` - ` under 160 characters. Describe what the tool actually does without marketing hype, superlatives, or emoji spam.
5. **Strict E-Commerce-Native Scope Gate:** Entries must be **built specifically for e-commerce** — storefronts, marketplaces, product catalogs, orders, inventory, fulfillment, shopping feeds, PDP/checkout CRO, retail media, or merchant analytics (e.g., Shopify, WooCommerce, Amazon, Etsy, TikTok Shop, BigCommerce, Medusa, Klaviyo, Gorgias).
   - **Out of scope (will be closed politely):** Horizontal B2B SaaS, generic CRM/lead-scoring tools, general-purpose email verifiers, generic web scrapers without dedicated commerce schemas, or broad horizontal productivity MCPs that merely mention "retail" or "merchants" as one of many use cases.

---

## Supply-Chain & Accuracy Rules

To protect merchants and AI agent users from broken or unsafe setups, every submission must follow these rules:

- **Never list unverified `npx` commands:** Do not fabricate `npx -y <package>` commands or include unverified package identifiers. Link to the official documentation or source repository where installation is documented.
- **Declare accurate transport & permissions:** In your PR description (and briefly in the entry text for MCPs/Skills), clearly state:
  - **Transport:** e.g., `Remote Streamable HTTP`, `Local stdio`, `CLI / SKILL.md`, or `Browser-only`;
  - **Permissions:** `Read-only`, `Read & write (approval-gated)`, or `Read & write`. Never label a write-capable server as read-only.
- **Provide a public pricing URL if commercial:** Include the exact public pricing URL and starting tiers in your PR description (or state the OSI/CC license if open source).
- **Zero affiliate, referral, or UTM links:** Only clean canonical `https://` URLs are allowed. Links containing `utm_*`, `ref=`, `aff=`, `via=`, `partner=`, URL shorteners, or `http://` fail CI automatically.
- **Live, reachable URLs:** Every URL must resolve cleanly over HTTPS (no 404s, dead domains, or parked pages).

---

## Prefer Not to Open a PR?

- Open a structured [**Submit Entry** GitHub Issue](https://github.com/gmvdotdev/awesome-ecommerce-ai/issues/new?template=submit-entry.yml); or
- Submit via our web form at [**gmv.dev/submit**](https://gmv.dev/submit).

## Security & Corrections

- To report outdated pricing, inaccurate permissions, or dead links, open an issue or email `hello@gmv.dev`.
- For private security vulnerabilities, **do not** disclose publicly — email `hello@gmv.dev`.
