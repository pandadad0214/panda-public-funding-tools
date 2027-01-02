# Panda Public Funding Tools

[![pandadad0214/panda-public-funding-tools MCP server](https://glama.ai/mcp/servers/pandadad0214/panda-public-funding-tools/badges/score.svg)](https://glama.ai/mcp/servers/pandadad0214/panda-public-funding-tools)

<!-- mcp-name: io.github.pandadad0214/panda-public-funding-tools -->

Give Claude, Cursor or any MCP client 12 public-money, trade and filings tools: grants, contract awards and recompetes, SAM.gov opportunities, SBIR/STTR topics, SEC financials, clinical trials, Federal Register, recalls, VIN decode and EU tenders. Each tool runs one public-data Apify Actor on your own Apify account and is priced per result. Part of the [Panda Federation](https://github.com/pandadad0214/panda-federation-tools) toolkit (48 tools in four focused servers).

> **What it is not:** not a grant-writing agency or hosted SaaS — this is a free, MIT-licensed local Python MCP server (`uvx panda-public-funding-tools`) that queries official public-funding APIs via Apify. **Pricing:** free to install; Apify Actor runs bill per event to your own Apify account ([live list rates](https://pandafederation.com/pricing.html)). **Product page:** [pandafederation.com/mcp/panda-public-funding-tools/](https://pandafederation.com/mcp/panda-public-funding-tools/) · **Try free (no key):** [Free browser Federal Grants Tracker](https://pandafederation.com/tools/us-federal-grants/) · **Free keyless Remote MCP:** `https://mcp.pandafederation.com/mcp`.

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-pandadad0214-panda-public-funding-tools-af2baa9b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-pandadad0214-panda-public-funding-tools-af2baa9b)

[![PyPI](https://img.shields.io/pypi/v/panda-public-funding-tools)](https://pypi.org/project/panda-public-funding-tools/)
[![Latest Release](https://img.shields.io/github/v/release/pandadad0214/panda-public-funding-tools?label=latest%20release)](https://github.com/pandadad0214/panda-public-funding-tools/releases/latest)
[![Umbrella](https://img.shields.io/badge/index-panda--federation--tools-blue)](https://github.com/pandadad0214/panda-federation-tools)
[![Apify Store](https://img.shields.io/badge/Apify_Store-pandadad0214-00a3ff)](https://apify.com/pandadad0214)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

<a href="https://launchmcp.co?utm_source=badge&utm_medium=referral" target="_blank" rel="nofollow noopener noreferrer"><img src="https://launchmcp.co/featured-badge.png?v=1" alt="Featured on Launch MCP" width="200" height="52" /></a>
[![Approved on SaaSHub](https://cdn-b.saashub.com/img/badges/approved-color.png?v=1)](https://www.saashub.com/panda-federation-tools?utm_source=badge&utm_campaign=badge&utm_content=panda-federation-tools&badge_variant=color&badge_kind=approved)
[![Listed on Submit AI Tools](https://submitaitools.org/static_submitaitools/images/submitaitools.png)](https://submitaitools.org/pandadad0214-github-io-panda-federation-tools/)

## Part of [Panda Federation](https://pandafederation.com/)

[![Part of Panda Federation](https://pandafederation.com/assets/badge.svg)](https://pandafederation.com/)

This project is a module of the Panda Federation — public-data tools, MCP servers, and local-first apps in one catalog. See the rest of the work, including books when they publish and the matching free or paid editions of this tool, at the [official site](https://pandafederation.com/).

Follow on X: [@PandaFedHQ](https://x.com/PandaFedHQ)

## How to use this

```bash
uvx panda-public-funding-tools
```

1. **Get a free Apify token** at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) (the free plan includes $5 of monthly credit) and install [uv](https://docs.astral.sh/uv/).
2. **Add the server to your MCP client:** command `uvx`, args `["panda-public-funding-tools"]`, env `APIFY_TOKEN` (Cursor JSON below).
3. **Ask in plain words**, e.g. "Find open federal grants on wildfire sensors and the contracts in that NAICS ending in the next six months." Start with one or two inputs and read the `summary` / `agentSummary` line before widening.

**Try it free in your browser (no signup):** [US Product Recalls Lookup (FDA + CPSC)](https://pandafederation.com/tools/us-product-recalls/) and the [International Public Tenders Explorer](https://pandafederation.com/tools/intl-public-tenders/).

```json
{"mcpServers": {"panda-public-funding-tools": {"command": "uvx", "args": ["panda-public-funding-tools"], "env": {"APIFY_TOKEN": "apify_api_YOUR_TOKEN"}}}}
```

## For AI agents

| Field | Value |
| --- | --- |
| Purpose | Focused MCP server with 12 public-money and filings tools: grants, contract awards and recompetes, SAM.gov opportunities, SBIR/STTR topics, SEC financials, clinical trials, Federal Register, recalls, VIN decode and EU tenders. |
| Use when | A task needs public funding, contract, filing, regulatory or safety-recall data from official government APIs (US federal sources plus EU TED tenders). |
| Do not use when | The task is about papers and citations (use `panda-research-tools`), private-sector leads (`panda-leads-tools`) or site/email safety (`panda-web-security-tools`). |
| Install | `uvx panda-public-funding-tools` (stdio, Python 3.11+) |
| Auth | `APIFY_TOKEN` env var; runs bill to that Apify account. |
| Tools | 12, listed under [Tools](#tools-12) |
| Outputs | JSON rows plus a one-line `summary` / `agentSummary`; Excel/CSV files on the Apify run. |
| Side effects and cost | Starts Apify runs; pay per result; empty runs are not charged per result; `run_max_charge_usd` caps each call. Read-only toward third-party sites. |

## Start-of-year checklist workflow

To prepare a January planning brief, use `federal_register_monitor` for recent rules and upcoming comment deadlines, `eu_ted_tenders` or `sam_gov_opportunities` for open procurement, and `grants_finder` for funding deadlines. For an import review, pair `hts_tariff_lookup` with `product_recall_monitor`; tariff lookup is not legal or customs advice.

Start with one to three items and set `run_max_charge_usd` on each call.

## Recurring check workflow

Before adding a supplier, review its SEC filings (`sec_financials_excel`) if it is a public company, search for product recalls involving the firm (`product_recall_monitor`), and check recent rules (`federal_register_monitor`). Record each source and date; no returned record does not prove that a supplier is risk-free.

Start with one to three items and set `run_max_charge_usd` on each call.

## Other ways to install

From the umbrella package (same tools):

```bash
uvx --from panda-federation-tools panda-public-funding-tools
```

From this repo instead of PyPI:

```bash
uvx --from git+https://github.com/pandadad0214/panda-public-funding-tools panda-public-funding-tools
```

Cursor / Claude / VS Code: command `uvx`, args `["panda-public-funding-tools"]`, env `APIFY_TOKEN`.

Official MCP Registry name for this stdio package: `io.github.pandadad0214/panda-public-funding-tools` ([server.json](server.json)). Registry clients install the PyPI package with `uvx panda-public-funding-tools`. The git command above stays the install path from this repo.

## Use with Gemini CLI

Install this repo as a [Gemini CLI extension](https://geminicli.com/docs/extensions/) (adds the MCP server plus a short `GEMINI.md` context file). Needs [Gemini CLI](https://geminicli.com/), [uv](https://docs.astral.sh/uv/), and a free [Apify token](https://console.apify.com/settings/integrations).

```bash
gemini extensions install https://github.com/pandadad0214/panda-public-funding-tools
```

The extension prompts for `APIFY_TOKEN` on install and launches the server with `uvx panda-public-funding-tools`. Gallery listing is automatic once this public repo carries the `gemini-cli-extension` topic and a root `gemini-extension.json` (crawled daily).

## Tools (12)

- `grants_finder`: Grants.gov by applicant type (nonprofits, small business, tribes, governments) plus NIH and NSF awards
- `federal_contract_finder`
- `sam_gov_opportunities`
- `sbir_sttr_topic_radar`
- `sec_financials_excel`
- `clinical_trial_leads`
- `federal_register_monitor`
- `product_recall_monitor`
- `vin_decoder_recalls`
- `eu_ted_tenders`
- `international_public_tenders`: UK Find a Tender, UK Contracts Finder, Australia AusTender and Canada CanadaBuys tenders in unified OCDS records
- `hts_tariff_lookup`: official USITC Harmonized Tariff Schedule codes and US import duty rates (General, Special FTA, Column 2)

Each tool runs one Apify Actor on your account. Empty runs are not charged per result; every call is capped by `run_max_charge_usd`. Full schemas and prices: [umbrella README](https://github.com/pandadad0214/panda-federation-tools#domain-tool-lists).

## Rate limits, errors, and output shape

- **No double-charge retries:** Inherits `panda-federation-tools` retry behavior—only pre-run failures where no Actor run started (HTTP `429` rate limits and connection errors, up to 2 attempts) are retried, honoring `Retry-After` headers capped at 30s.
- **Fresh runs & free keyless option:** Every tool runs fresh on your `APIFY_TOKEN` (empty runs are not charged per result). For free, keyless, edge-cached lookups (9 tools including USGS Earthquakes), use `https://mcp.pandafederation.com/mcp` (policy & worked examples at `https://mcp.pandafederation.com/metadata.json`).
- **Worked JSON output shape (success):**

```json
{
  "actor": "pandadad0214/us-federal-grants-finder",
  "count": 1,
  "agentSummary": "grants_finder: returned 1 item(s) from pandadad0214/us-federal-grants-finder.",
  "items": [
    {
      "opportunityNumber": "USDA-RD-2026-001",
      "title": "Rural Broadband Technical Assistance",
      "agency": "Department of Agriculture",
      "status": "posted"
    }
  ]
}
```

- **Structured error payload (`isError: true`):**

```json
{
  "error": "Apify rate limit reached. Retry after 12s.",
  "code": "rate_limited",
  "status": 429,
  "retryable": true,
  "retry_after_seconds": 12.0,
  "actor": "pandadad0214/us-federal-grants-finder"
}
```

## Sibling domain servers

- [`panda-research-tools`](https://github.com/pandadad0214/panda-research-tools) — Scholarly integrity and papers: citation checks, literature and PubMed search, academic experts, PDF tables, Wayback Machine snapshots, topic trends.
- [`panda-leads-tools`](https://github.com/pandadad0214/panda-leads-tools) — Public leads and enrichment: NPI providers, podcasts, local businesses, hiring signals, website enrichment, team pages, trucking carriers, IRS nonprofits, building permits, new Florida, Texas, New York and Colorado businesses, H-1B sponsors, French companies.
- [`panda-web-security-tools`](https://github.com/pandadad0214/panda-web-security-tools) — Site, email and agent safety: SPF/DKIM/DMARC audits, AI/SEO readiness, website change monitoring, hidden AI instructions scanner, bulk domain WHOIS/expiry, broken link checker, RSS and Atom feed monitor.

Index / compatibility mega-server: [panda-federation-tools](https://github.com/pandadad0214/panda-federation-tools) (use only when you truly need every tool).

## TDQS standard

New tools join this domain only while the count stays in the 3–15 band. Descriptions follow the checklist in the umbrella repo. See [tdqs-standard](https://github.com/pandadad0214/panda-federation-tools) / project docs.

Built by Panda Federation. MIT licensed.