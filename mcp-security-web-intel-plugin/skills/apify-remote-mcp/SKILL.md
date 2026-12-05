---
name: apify-remote-mcp
description: Connect and route structured live web-intelligence tasks to 10 hosted pure-HTTP Apify Streamable HTTP MCP servers (ATS career jobs, B2B domain enrichment, Shopify store intel, llms.txt SEO/GEO audits, mobile app stores, Google News/RSS, Polymarket/Kalshi odds, SEC EDGAR filings, Substack/podcasts, browser extensions). Use when a task requires live web, market, or regulatory data via MCP.
---

# Apify Web Intelligence Remote MCP Servers

Use the 10 hosted Streamable HTTP MCP servers in `.mcp.json` (`salmon_chaparral` on Apify, registered on Official MCP Registry as `io.github.CraftCamp1/*`) with Apify OAuth 2.1 or Bearer token auth (`$0` start, Pay-Per-Event on returned results only).

## When to Use

- User asks for live company job openings across Greenhouse, Lever, Ashby, or Workable
- User asks to enrich B2B domains (MX/SPF/DMARC, emails, 70+ tech stack signals)
- User asks to audit Shopify storefronts, apps, pixels, or product catalogs
- User asks to check `llms.txt`, `robots.txt` AI crawlers, sitemaps, or technical SEO/GEO readiness
- User asks for live Polymarket/Kalshi odds, SEC EDGAR 10-K/XBRL/Form 4/Form D filings, App Store/Google Play reviews, Google News/RSS Markdown, Substack/podcast contacts, or browser extension reviews

## Hosted Server Directory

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

## Connect in Claude Code or IDE Clients

```bash
claude mcp add --transport http seo-llms-auditor "https://mcp.apify.com/?actors=salmon_chaparral/seo-llms-auditor"
npx -y github:CraftCamp1/apify-mcp-servers --config vscode seo-llms-auditor
npx -y github:CraftCamp1/apify-mcp-servers --config cline seo-llms-auditor
```

Interactive 6-client config generator & 4-framework starters (LangChain, CrewAI, n8n, OpenAI Agents SDK): https://craftcamp1.github.io/apify-mcp-servers/
