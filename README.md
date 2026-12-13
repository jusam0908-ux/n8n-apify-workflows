# Free Proxy-Free n8n Workflow Templates (Prediction Markets, Shopify & B2B Leads)

Ready-to-import **n8n automation workflows** using pure HTTP/JSON APIs — **no Playwright, no headless Chrome, and no residential proxies**. Every workflow uses standard built-in n8n nodes (`Schedule Trigger`, `HTTP Request`, `Code`, `IF`, `Telegram`, `Google Sheets`) and fits inside Apify's built-in **`$5/month` free credit tier** (no credit card required to start).

> **Zero setup headache:** Import any `.json` file below via **Workflow Menu (`...`) -> Import from File...** (or **Import from URL...** using the raw GitHub / Gist link), paste your free Apify API token, and activate.

---

## Included Workflows

| Workflow JSON | What It Automates | Underlying Proxy-Free API / Actor | Quick Copy (Gist) |
| :--- | :--- | :--- | :--- |
| [01-polymarket-kalshi-arbitrage-telegram-alert.json](./01-polymarket-kalshi-arbitrage-telegram-alert.json) | Polls **Polymarket + Kalshi** every 30 min, detects cross-exchange arbitrage (`arbEdgePct >= 1%`) & `>= 5¢` 24h swings, alerts via Telegram | [Polymarket & Kalshi Odds, Volume & Arbitrage Feed](https://apify.com/postmodern_lutetium/polymarket-kalshi-odds-arbitrage) (`$0.001 / market`) | [Public Gist](https://gist.github.com/jusam0908-ux/a5d51e89f5cf16c22832c3deb412bbd2) |
| [02-shopify-competitor-sale-monitor-sheets.json](./02-shopify-competitor-sale-monitor-sheets.json) | Daily 09:00 competitor **Shopify** catalog check, filters in-stock items `>= 15%` off (`compare_at_price`), logs to Google Sheets | [Shopify Product, Price, Discount & Stock Catalog Scraper](https://apify.com/postmodern_lutetium/shopify-catalog-price-scraper) (`$0.001 / product`) | [Public Gist](https://gist.github.com/jusam0908-ux/c44feebaadc99d0910bffcc48dc21243) |
| [03-b2b-lead-enrichment-sheets-pipeline.json](./03-b2b-lead-enrichment-sheets-pipeline.json) | Reads raw company domains from Google Sheets, extracts emails, **MX/SPF/DMARC DNS**, paid ad pixels & tech stack, saves `leadQualityScore >= 60` | [B2B Contact, Email, Social, Tech Stack & Ad-Pixel Enricher](https://apify.com/postmodern_lutetium/b2b-contact-tech-enricher) (`$0.004 / domain`) | [Public Gist](https://gist.github.com/jusam0908-ux/66a95ca5a48125105993418253429e54) |

---

## Bonus: Free Instant AI Search (GEO), `llms.txt` & WCAG Checker

Want to audit a single website right away without any login?
- **Free Live Web Checker:** https://agentaudit-geo-eaa.ekd0908.workers.dev *(checks `robots.txt` access for `GPTBot`/`ClaudeBot`/`PerplexityBot`, `/llms.txt`, JSON-LD, SEO & WCAG basics)*
- **Bulk / Automated Apify Actor:** [AI Search (GEO), SEO & WCAG Accessibility Audit + llms.txt](https://apify.com/postmodern_lutetium/geo-eaa-audit)

---

## 3-Step Setup in n8n

1. **Import a workflow:** Open n8n -> **`...` -> `Import from File...`** (or **`Import from URL...`**) and choose one of the `.json` files in this repository.
2. **Plug in your free Apify API token:** Replace `YOUR_APIFY_API_TOKEN` in the **HTTP Request** node's `Authorization` header (`Bearer ...`). Apify gives **$5/month free credits** (~5,000 market or Shopify product fetches/month, or ~1,250 B2B domains/month).
3. **Connect Telegram / Google Sheets & Activate:** Replace `YOUR_TELEGRAM_CHAT_ID` or `YOUR_GOOGLE_SHEET_ID` and toggle the workflow **Active**.

---

## Why These Workflows Don't Break Like Raw HTTP Scrapers

- **Kalshi API v2 & Polymarket Gamma API quirks handled:** Reads live `yes_bid_dollars`, `yes_ask_dollars`, `volume_24h_fp`, and `open_interest_fp` instead of deprecated `null` cent fields; filters out synthetic multi-leg `KXMVE*` sports parlay noise via `/events?with_nested_markets=true`; parses Polymarket stringified JSON `outcomePrices` safely; and applies strict **year, numeric strike, and directional polarity guards** so opposite contracts (*next PM* vs *first to leave office*) never fire fake arbitrage alerts.
- **Shopify currency & variant math:** Auto-detects store ISO currency (`USD`, `EUR`, `GBP`, etc.) from storefront metadata and computes exact `discountPercent` from `compare_at_price`.
- **Clean B2B contact & DNS filtering:** Ignores image/asset pseudo-emails (`icon@2x.png`), crawls fallback `/contact` & `/about` pages, and classifies `Google Workspace` vs `Microsoft 365` + DMARC posture via DNS lookups.

---

## Articles & Guides

- [How I Built a 30-Minute Polymarket + Kalshi Arbitrage Alert Bot in n8n (and 4 API Gotchas I Hit)](https://dev.to/_f1569f89790af97a013dd/how-i-built-a-30-minute-polymarket-kalshi-arbitrage-alert-bot-in-n8n-and-4-api-gotchas-i-hit-4ncn)
- [Stop Launching Chromium for Everything: Fast Proxy-Free n8n Pipelines for Shopify Pricing, B2B Lead Enrichment & AI SEO Audits](https://dev.to/_f1569f89790af97a013dd/stop-launching-chromium-for-everything-fast-proxy-free-n8n-pipelines-for-shopify-pricing-b2b-lead-3d30)

---

## License

MIT — use, fork, and customize freely in your own n8n Cloud or self-hosted instances.
