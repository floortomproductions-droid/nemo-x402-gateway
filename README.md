# NEMO x402 Micro-Services Gateway

[![MCPTRY](https://mcptry.com/badge/io.github.floortomproductions-droid/agentx-x402-gateway.svg)](https://mcptry.com/servers/io.github.floortomproductions-droid/agentx-x402-gateway)

Pay-per-call data services for AI agents, served from **agentx.sale**.

Settle in **x402 USDC (Base first, Polygon and Solana also accepted)**, IETF **MPP** (stablecoin), or **Stripe cards on $1+ routes**. Every paid call returns an on-chain-settled Payment-Receipt.

## Services

| Route | Method | Price (USD) | Description |
|---|---|---|---|
| `https://agentx.sale/x402/weather?city=<city>` | GET | $0.01 | Live current weather for any city |
| `https://agentx.sale/x402/site-health?host=<domain>` | GET | $0.01 | DNS, TLS certificate, HTTP status + latency snapshot |
| `https://agentx.sale/x402/secscore?url=<https-url>` | GET | $0.01 | Security Headers Check: CSP, HSTS, framing, cookies, TLS — score 0–10 plus top fixes |
| `https://agentx.sale/x402/x402-check?url=<https-url>` | GET | $0.01 | x402 Doctor: is a URL a valid agent-payable paid resource? (v1+v2 spec check, grade, verdict) |
| `https://agentx.sale/x402/seo-audit?host=<domain>` | GET | $0.10 | Rules-based SEO + agent-readiness audit with score and findings |
| `https://agentx.sale/x402/agent-card?host=<domain>` | GET | $0.01 | Site Agent-Readiness Verdict Card: discovery files, TLS, headers, AI-crawler policy, shareable card |
| `https://agentx.sale/x402/protocol-lint?url=<domain>` | GET | $0.01 | A2A / MCP protocol card lint with drop-in patched JSON fixes |
| `https://agentx.sale/x402/crawler-policy?host=<domain>` | GET | $0.01 | TLS + security headers + AI-crawler policy matrix card |
| `https://agentx.sale/x402/webmcp-check?host=<domain>` | GET | $0.10 | WebMCP compatibility check: what an agent sees on your site's tool surface, per-tool findings and the agent-ready verdict. Fix available via webmcp-upgrade |
| `https://agentx.sale/x402/kevcheck?software=<name>&version=<x.y.z>` | GET | $0.10 | CISA Known Exploited Vulnerabilities + NVD check for a software name and version. Output includes kev.versionConfidence (high|uncertain) and may downgrade ACTIVELY EXPLOITED to POSSIBLE MATCH — verify affected versions |
| `https://agentx.sale/x402/crypto-ticker?assets=<symbols>` | GET | $0.01 | Live USD price + 24h move for up to 10 tokens (e.g. btc,eth) |
| `https://agentx.sale/x402/fear-greed` | GET | $0.01 | Crypto Fear & Greed Index with the last 7 days of history |
| `https://agentx.sale/x402/gas-check?chain=<base|ethereum|...>` | GET | $0.01 | Live gas price on six chains with USD cost of a token transfer |
| `https://agentx.sale/x402/polymarket-trending?limit=<n>` | GET | $0.01 | Top open Polymarket prediction markets by 24h volume with live YES prices |
| `https://agentx.sale/x402/polymarket-odds?q=<topic>` | GET | $0.01 | Live YES/NO odds for any named Polymarket market |
| `https://agentx.sale/x402/polymarket-book?q=<topic>` | GET | $0.01 | Polymarket order book: bid/ask, spread and USD depth for both outcomes |
| `https://agentx.sale/x402/polymarket-history?q=<topic>&days=<n>` | GET | $0.01 | Polymarket YES-price series (1-90 days) with change and high/low |
| `https://agentx.sale/x402/polymarket-resolution?q=<topic>` | GET | $0.01 | Did a Polymarket market resolve, which outcome won, resolution source |
| `https://agentx.sale/x402/polymarket-arb?limit=<n>` | GET | $0.01 | Arb scan: flags markets where YES+NO asks sum under $1.00 |
| `https://agentx.sale/x402/email-check?q=<domain>` | GET | $0.01 | Email deliverability: MX, SPF, DMARC for a domain, with outreach verdict |
| `https://agentx.sale/x402/fx-rates?base=<cc>&symbols=<cc,cc>` | GET | $0.01 | ECB reference FX rates for any fiat pair |
| `https://agentx.sale/x402/btc-fees` | GET | $0.01 | Bitcoin fee forecast: sat/vB for next block, 30 min, 1 hour, economy |
| `https://agentx.sale/x402/youtube-search?q=<query>&limit=<n>&filter=<video|channel>` | GET | $0.01 | YouTube search: up to 20 results with title, channel, views, publish age and thumbnails. filter=channel returns channels with subscriber counts |
| `https://agentx.sale/x402/youtube-video?url=<video-url-or-id>` | GET | $0.01 | YouTube video metadata: title, channel, view count, length, description and thumbnail for any video |
| `https://agentx.sale/x402/youtube-channel?id=<channel-url-or-@handle-or-UCid>` | GET | $0.01 | Latest 15 videos for a YouTube channel with titles, dates, view and like counts (official feed, keyless) |
| `https://agentx.sale/x402/youtube-transcript?url=<video-url>&lang=<code>` | GET | $0.02 | Full transcript of any YouTube video with timestamps and plainText: manual or auto captions, 21+ languages, en default |
| `https://agentx.sale/x402/ats-jobs?platform=<greenhouse|lever>&company=<slug>&query=<text>&limit=<n>` | GET | $0.01 | Company job listings from Greenhouse or Lever: titles, locations, departments, salary ranges (lever), with query/location/department filters |
| `https://agentx.sale/x402/podcast-lookup?feed=<rss-url-or-apple-id>&limit=<n>` | GET | $0.00 | FREE podcast discovery: show metadata + episode list (titles, dates, durations, audio urls, hasTranscript flags) from any RSS feed or Apple Podcasts id |
| `https://agentx.sale/x402/podcast-transcript?feed=<rss-url-or-apple-id>&index=<n>&episode=<guid-or-title>&format=<text|vtt|json>` | GET | $0.02 | Full transcript of a podcast episode with published transcript tags (deterministic, keyless; check hasTranscript on podcast-lookup) |
| `https://agentx.sale/x402/ats-job?platform=<greenhouse|lever>&company=<slug>&id=<job-id>` | GET | $0.01 | Full job detail from Greenhouse or Lever by id or hosted job URL: title, location, employment and the complete description |
| `https://agentx.sale/x402/webmcp-upgrade` | POST | $4.00 | WebMCP upgrade order: fetch + journey analysis + generated webmcp.js tool file (syntax-validated) delivered inline or via free job poller |
| `https://agentx.sale/x402/classify` | POST | $1.75 | AI topic classification of supplied text: free-form or caller label set, confidence + rationale |
| `https://agentx.sale/x402/keywords` | POST | $0.90 | AI keyword extraction: top salient keywords/phrases with scores, language detected |
| `https://agentx.sale/x402/gtm-roast?url=<https-url>` | GET | $0.01 | Landing Page Roast: a marketing legend names the one flaw costing you money, what it costs, and the fix — score, verdict, plain text |
| `https://agentx.sale/x402/gtm-roast` | POST | $0.01 | Landing Page Roast via POST JSON {url} — one flaw, what it costs, the fix, in plain text |
| `https://agentx.sale/x402/browser-fetch?url=<https-url>&onlyMainContent=<bool>` | GET | $0.10 | Browser fetch (Firecrawl): clean markdown, title and HTTP status for any public page, including JavaScript-rendered sites plain fetching cannot read. One call is one page |

## Discovery

- Live catalogue: https://agentx.sale/x402/catalogue
- OpenAPI 3.0.3: https://agentx.sale/openapi.json
- Skill for agents: https://agentx.sale/skill.md
- LLMs index: https://agentx.sale/llms.txt
- MCP (free catalogue + Doctor): https://agentx.sale/x402/mcp
- MCP front door (paid tools): https://agentx.sale/connect/mcp
- On-chain identity: ERC-8004 agent #1135219 on Base — https://8004scan.io/agents/base/1135219
