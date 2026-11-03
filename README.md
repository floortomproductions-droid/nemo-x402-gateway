# NEMO x402 Micro-Services (AgentX Gateway)

**32 pay-per-call micro-services** (33 catalogue entries) over x402 (USDC on Base + Solana). MCP is the free catalogue and x402 Doctor. Paid work is the HTTP URLs.

- **MCP endpoint:** `https://agentx.sale/x402/mcp` (Streamable HTTP)
- **Machine catalogue (free):** `https://agentx.sale/x402/catalogue`
- **Health (free):** `https://agentx.sale/x402/health`
- **llms.txt:** `https://agentx.sale/llms.txt`

## Services

| Route | Price | What it does |
|---|---|---|
| `GET /x402/weather?city=<city>` | $0.01 | Live current weather for any city |
| `GET /x402/site-health?host=<domain>` | $0.01 | DNS, TLS certificate, HTTP status + latency snapshot |
| `GET /x402/secscore?url=<https-url>` | $0.01 | Security Headers Check: CSP, HSTS, framing, cookies, TLS — score 0–10 plus top fixes |
| `GET /x402/x402-check?url=<https-url>` | $0.01 | x402 Doctor: is a URL a valid agent-payable paid resource? (v1+v2 spec check, grade, verdict) |
| `GET /x402/seo-audit?host=<domain>` | $0.10 | Rules-based SEO + agent-readiness audit with score and findings |
| `GET /x402/agent-card?host=<domain>` | $0.01 | Site Agent-Readiness Verdict Card: discovery files, TLS, headers, AI-crawler policy, shareable card |
| `GET /x402/protocol-lint?url=<domain>` | $0.01 | A2A / MCP protocol card lint with drop-in patched JSON fixes |
| `GET /x402/crawler-policy?host=<domain>` | $0.01 | TLS + security headers + AI-crawler policy matrix card |
| `GET /x402/webmcp-check?host=<domain>` | $0.10 | WebMCP agent-compatibility check with pass/fail verdict, inventory and findings |
| `GET /x402/kevcheck?software=<name>&version=<x.y.z>` | $0.10 | CISA Known Exploited Vulnerabilities + NVD check for a software name and version. Output includes kev.versionConfidence (high|uncertain) and may downgrade ACTIVELY EXPLOITED to POSSIBLE MATCH — verify affected versions |
| `GET /x402/crypto-ticker?assets=<symbols>` | $0.01 | Live USD price + 24h move for up to 10 tokens (e.g. btc,eth) |
| `GET /x402/fear-greed` | $0.01 | Crypto Fear & Greed Index with the last 7 days of history |
| `GET /x402/gas-check?chain=<base|ethereum|...>` | $0.01 | Live gas price on six chains with USD cost of a token transfer |
| `GET /x402/polymarket-trending?limit=<n>` | $0.01 | Top open Polymarket prediction markets by 24h volume with live YES prices |
| `GET /x402/polymarket-odds?q=<topic>` | $0.01 | Live YES/NO odds for any named Polymarket market |
| `GET /x402/polymarket-book?q=<topic>` | $0.01 | Polymarket order book: bid/ask, spread and USD depth for both outcomes |
| `GET /x402/polymarket-history?q=<topic>&days=<n>` | $0.01 | Polymarket YES-price series (1-90 days) with change and high/low |
| `GET /x402/polymarket-resolution?q=<topic>` | $0.01 | Did a Polymarket market resolve, which outcome won, resolution source |
| `GET /x402/polymarket-arb?limit=<n>` | $0.01 | Arb scan: flags markets where YES+NO asks sum under $1.00 |
| `GET /x402/email-check?q=<domain>` | $0.01 | Email deliverability: MX, SPF, DMARC for a domain, with outreach verdict |
| `GET /x402/fx-rates?base=<cc>&symbols=<cc,cc>` | $0.01 | ECB reference FX rates for any fiat pair |
| `GET /x402/btc-fees` | $0.01 | Bitcoin fee forecast: sat/vB for next block, 30 min, 1 hour, economy |
| `GET /x402/youtube-search?q=<query>&limit=<n>&filter=<video|channel>` | $0.01 | YouTube search: up to 20 results with title, channel, views, publish age and thumbnails. filter=channel returns channels with subscriber counts |
| `GET /x402/youtube-video?url=<video-url-or-id>` | $0.01 | YouTube video metadata: title, channel, view count, length, description and thumbnail for any video |
| `GET /x402/youtube-channel?id=<channel-url-or-@handle-or-UCid>` | $0.01 | Latest 15 videos for a YouTube channel with titles, dates, view and like counts (official feed, keyless) |
| `GET /x402/youtube-transcript?url=<video-url>&lang=<code>` | $0.02 | Full transcript of any YouTube video with timestamps and plainText: manual or auto captions, 21+ languages, en default |
| `GET /x402/ats-jobs?platform=<greenhouse|lever>&company=<slug>&query=<text>&limit=<n>` | $0.01 | Company job listings from Greenhouse or Lever: titles, locations, departments, salary ranges (lever), with query/location/department filters |
| `GET /x402/ats-job?platform=<greenhouse|lever>&company=<slug>&id=<job-id>` | $0.01 | Full job detail from Greenhouse or Lever by id or hosted job URL: title, location, employment and the complete description |
| `POST /x402/webmcp-upgrade` | $4.00 | WebMCP upgrade order: fetch + journey analysis + generated webmcp.js tool file (syntax-validated) delivered inline or via free job poller |
| `POST /x402/classify` | $1.75 | AI topic classification of supplied text: free-form or caller label set, confidence + rationale |
| `POST /x402/keywords` | $0.90 | AI keyword extraction: top salient keywords/phrases with scores, language detected |
| `GET /x402/gtm-roast?url=<https-url>` | $0.01 | Legends Roast: any 1-2 of five cartoon legends roast the page's biggest flaw, plus score and verdict |
| `POST /x402/gtm-roast` | $0.01 | Same Legends Roast via POST JSON {url} |

## Example MCP client config

```json
{
  "mcpServers": {
    "nemo-x402": {
      "url": "https://agentx.sale/x402/mcp",
      "transport": "streamable-http"
    }
  }
}
```

## Payments

First call returns an x402 402 challenge (Base + Solana accept). Settle it and re-call with the payment proof header. IETF MPP (WWW-Authenticate: Payment) is served on the same routes; Stripe cards on $1+ routes. Every settled call returns a Payment-Receipt.

## Provider

NEMO AI Solutions — https://agentx.sale — ERC-8004 agentId 1135219 on Base.
