# MCP Security & Web Intelligence Plugin

Provides two production-ready skills and pre-wired Streamable HTTP MCP configurations:

1. **`mcp-config-guard`**: Audits `.cursor/mcp.json`, `.vscode/mcp.json`, `.mcp.json`, `claude_desktop_config.json`, `mcp.yaml`, `AGENTS.md`, and `.cursorrules` across 16 static security rules (`MCP001`-`MCP016`) using `npx -y github:CraftCamp1/mcp-config-guard .` and `CraftCamp1/mcp-config-guard@v1`.
2. **`apify-remote-mcp`**: Connects Claude Code and IDE agents to 10 hosted pure-HTTP Apify Streamable HTTP MCP servers (`https://mcp.apify.com/?actors=salmon_chaparral/<slug>`).

## Hosted Streamable HTTP MCP Servers (10)

| Server Slug | Capability | Tools | Endpoint |
| :--- | :--- | :--- | :--- |
| `ats-career-jobs-mcp` | Career Site ATS Jobs Scraper (Greenhouse, Lever, Ashby, Workable) | `extract_company_jobs, detect_company_ats, search_jobs_across_companies` | `https://mcp.apify.com/?actors=salmon_chaparral/ats-career-jobs-mcp` |
| `domain-contact-tech-enricher` | B2B Domain Contact, DNS MX/SPF/DMARC & Tech-Stack Enricher | `enrich_domain, verify_email_hygiene, detect_tech_stack` | `https://mcp.apify.com/?actors=salmon_chaparral/domain-contact-tech-enricher` |
| `shopify-store-intel` | Shopify Store Leads, 120+ App/Pixel Detector & Product Catalog API | `profile_shopify_store, detect_shopify_apps, extract_shopify_products` | `https://mcp.apify.com/?actors=salmon_chaparral/shopify-store-intel` |
| `seo-llms-auditor` | llms.txt, robots.txt AI Crawler & Technical SEO/GEO/AEO Auditor | `audit_page_seo, audit_ai_readiness, extract_sitemap_urls` | `https://mcp.apify.com/?actors=salmon_chaparral/seo-llms-auditor` |
| `mobile-app-store-intel` | Apple App Store & Google Play Reviews, Charts & ASO Intelligence | `search_mobile_apps, get_app_profile, get_app_reviews, get_app_store_charts` | `https://mcp.apify.com/?actors=salmon_chaparral/mobile-app-store-intel` |
| `news-rss-article-mcp` | Google News, RSS/Atom Feeds, Hacker News & Full-Text Markdown | `search_google_news, read_rss_feeds, search_hacker_news, extract_article_markdown` | `https://mcp.apify.com/?actors=salmon_chaparral/news-rss-article-mcp` |
| `prediction-markets-mcp` | Polymarket, Kalshi, Manifold & Metaculus Live Odds & L2 Orderbooks | `search_prediction_markets, get_market_orderbook, compare_cross_venue_odds, get_top_movers_and_volume` | `https://mcp.apify.com/?actors=salmon_chaparral/prediction-markets-mcp` |
| `sec-edgar-filings-mcp` | SEC EDGAR 10-K/10-Q/8-K Filings, XBRL Financials, Form 4 & Form D | `get_company_filings, get_xbrl_financials, get_insider_form4_trades, search_formd_funding, search_sec_filings_fulltext` | `https://mcp.apify.com/?actors=salmon_chaparral/sec-edgar-filings-mcp` |
| `substack-podcast-intel` | Substack Newsletters & Apple Podcasts Charts, Reviews & Host Emails | `search_substack_publications, get_substack_posts, search_podcasts_with_contacts, get_podcast_reviews_and_charts` | `https://mcp.apify.com/?actors=salmon_chaparral/substack-podcast-intel` |
| `extension-plugin-intel` | Chrome Web Store, Firefox AMO, VS Code & WordPress Plugin Intelligence | `search_extensions_plugins, get_extension_details, get_extension_reviews, compare_niche_opportunities` | `https://mcp.apify.com/?actors=salmon_chaparral/extension-plugin-intel` |

## Quick Security Audit

```bash
npx -y github:CraftCamp1/mcp-config-guard .
```
