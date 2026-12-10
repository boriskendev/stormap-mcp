# Stormap MCP server

A remote [MCP](https://modelcontextprotocol.io) server with research tools for AI agents. Connect it once and your agent can:

- **Check before paying**: before an agent pays an x402 / pay-per-call endpoint, an unfamiliar seller or a wallet, get `ok_to_pay`, `caution` or `dont_pay` with reasons (live payment terms, real-USDC check, marketplace payment history, payment-address match, price vs. similar tools, seller domain age).
- **Check an email address or domain**: is it real and legitimate? Mail servers, SPF/DMARC, disposable or role address, website live, domain age.
- **Run a first-pass vendor security review**: SOC 2 / ISO 27001 claims, whether the vendor trains AI on customer data (with the exact quote), subprocessors, DPA, data residency.
- **See what changed** on a company's pricing, terms, privacy and subprocessor pages, and when.
- **Check if an online store is ready for AI shopping agents** (ChatGPT Instant Checkout / ACP, Google AI Mode / UCP).
- **Research a company from its domain**: what it does, key pages, prices, tech stack.
- Audit how visible a site is to AI assistants, and read any page as clean Markdown.

Everything is built from the target's own public website, respects `robots.txt`, and never returns personal data about individuals.

- **MCP endpoint:** `https://stormap.ai/mcp` (Streamable HTTP, no install)
- **Docs, API keys and plans:** https://stormap.ai/developers
- **Official MCP Registry:** `io.github.boriskendev/stormap`
- **Glama:** [![Stormap MCP connector](https://glama.ai/mcp/connectors/io.github.boriskendev/stormap/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.boriskendev/stormap)

## Connect

**Claude Code**

```bash
claude mcp add --transport http stormap https://stormap.ai/mcp
```

**Claude (web / desktop):** Settings → Connectors → Add custom connector → `https://stormap.ai/mcp`

**Cursor, VS Code, Windsurf and other MCP clients**

```json
{
  "mcpServers": {
    "stormap": { "url": "https://stormap.ai/mcp" }
  }
}
```

Works without a key (free daily limit). Add `"headers": { "Authorization": "Bearer smk_..." }` with a free key from https://stormap.ai/developers for higher limits.

## Run as a local stdio server

For clients that only support local (stdio) servers, this repository contains a small stdio MCP server (`src/index.js`, Node 18+, no dependencies). It speaks MCP over stdin/stdout and answers each request by calling the hosted server at https://stormap.ai/mcp, where the tools run, so the tool list is always current.

```bash
git clone https://github.com/boriskendev/stormap-mcp && cd stormap-mcp
node src/index.js
```

Client config:

```json
{
  "mcpServers": {
    "stormap": { "command": "node", "args": ["/path/to/stormap-mcp/src/index.js"], "env": { "STORMAP_API_KEY": "" } }
  }
}
```

Or with Docker:

```bash
docker build -t stormap-mcp .
docker run -i --rm stormap-mcp
```

## Tools

| Tool | What it does | Pay-per-call (x402) |
|---|---|---|
| `check_before_paying` | Should your agent pay this endpoint, seller or wallet? Verdict (`ok_to_pay` / `caution` / `dont_pay` / `no_payment_needed`) from the endpoint's live 402 terms, its Coinbase x402 Bazaar listing (paying wallets in 30 days, listed payment address), real-USDC check, price vs. typical prices for similar tools, and seller domain age/website. Read-only, never pays | $0.01 |
| `email_domain_check` | Is an email address or domain real and legitimate? Verdict with reasons: syntax, role address, disposable/free provider, MX / null MX, mail provider, SPF, DMARC, website live, domain age (RDAP). No mailbox probing | $0.01 |
| `find_best_api` | Which paid API should your agent call? Describe the need ("web search", "verify an email", "pdf to text") and get the top x402 endpoints ranked by repeat paid use (calls per wallet, so one-off sampling bots count little), recency and price, each checked live, with URL, price and why | $0.01 |
| `brainstorm_ideas` | Scored ideas for any topic, goal or problem: 3-5 ideas each scored on three criteria that fit the kind of brainstorm, sorted best first, optional sub-ideas under the top 3, and a link that opens the result as an interactive bubble map | $0.01 |
| `package_check` | Is this npm or PyPI package safe to install? Exists or made-up name (AI-suggested packages), malicious-package reports, known vulnerabilities for the version with the fixed version, deprecated/yanked, age, install scripts, downloads, typosquat look-alikes. Verdict with reasons | $0.01 |
| `why_is_it_moving` | Why is this US stock moving? Ranked catalysts from the last 48h of SEC filings (8-K events in plain English, press-release headline, offerings/dilution, insider buys and sells from Form 4, 5%+ stakes) plus same-day trading halts, each with time and filing link. Facts only | $0.01 |
| `trading_halts` | US trading halts now and earlier today (Nasdaq, NYSE, NYSE American): reason in plain English, halt and resume times, status. Refreshed every minute | $0.01 |
| `x402_market_report` | What paid agent tools cost and who sells the most: typical price paying wallets accept, price distribution, top sellers by distinct paying wallets (30 days), new listings already being paid. Per category or the whole Coinbase x402 Bazaar, refreshed hourly | $0.01 |
| `vendor_trust_profile` | Vendor security & privacy profile from a domain: claimed certifications, AI-training stance with quote, subprocessors, DPA, residency, security features, transparency score | $0.01 |
| `company_changes` | Change history for pricing, terms, privacy and subprocessor pages (prices added/removed, free plan/trial changes, subprocessors added/removed) | $0.01 |
| `agentic_commerce_readiness` | Is a store ready for AI shopping agents? Bot access, Product structured data, policies, catalog, UCP/ACP discovery; score + fixes | $0.01 |
| `company_profile` | Company profile from a domain: what it does, key pages, socials, pricing signals, tech stack, role contact emails, prices with the date they were seen | $0.01 |
| `read_url` | Any public page as clean, LLM-ready Markdown with metadata | $0.01 |
| `ai_visibility_score` | 0-100 score for how well ChatGPT, Claude, Perplexity and Gemini can find and cite a page, with fixes | $0.01 |
| `check_ai_crawler_access` | Which AI crawlers a site's robots.txt allows or blocks | — |
| `generate_llms_txt` | Generate an llms.txt for a site | — |
| `generate_ai_robots_txt` | Generate robots.txt rules for AI crawlers | — |
| `search_guides` / `get_guide` | Search and read practical guides on building with AI agents | — |

## Examples

> "Before you pay https://api.example.com/v1/search, check it."

The agent calls `check_before_paying` and gets a verdict with reasons, for example `dont_pay` because a $1.77 endpoint costs about 350× the typical price for similar tools and only one wallet has ever paid it, or `ok_to_pay` because hundreds of different wallets paid it in the last 30 days and its live payment address matches its marketplace listing.

> "Do a quick security review of notion.com and tell me if they train AI on our data."

The agent calls `vendor_trust_profile` and gets back structured JSON: certifications claimed (SOC 2 Type II, ISO 27001/27017/27018/27701, HIPAA…), the AI-training statement with a link to the page it came from, subprocessor list, DPA link and a transparency score.

## Pricing

- **No key:** free daily limit per IP.
- **Free key:** 500 calls/month. **Developer:** $9/month (2,000 calls). **Pro:** $29/month (15,000 calls).
- **Pay per call, no account:** agents with a USDC wallet on Base can pay per request with [x402](https://x402.org). Index: https://stormap.ai/x402/v1. Try it from a browser wallet: https://stormap.ai/developers/pay/

## Other ways to call it

- REST API + OpenAPI spec: https://stormap.ai/developers/openapi.json
- Server card: https://stormap.ai/.well-known/mcp.json
- llms.txt: https://stormap.ai/llms.txt

## Notes

- Tools read server-rendered HTML; pages that only render with JavaScript may return partial results (noted in the output).
- Certifications are what vendors claim publicly, not verified audit reports.
- This repository holds documentation and the registry manifest. The server is hosted at stormap.ai.

## License

Documentation in this repository is MIT licensed.
