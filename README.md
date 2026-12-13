# DataForSEO MCP pricing: is the server free, what does one call cost, and how far does $1 stretch before the $50 top-up?

The MCP server is free. What you pay for is the data your assistant pulls, billed per endpoint at DataForSEO's standard pay-as-you-go rates: $0.0006 for a page of 10 Google results in the Standard queue, or $0.60 per 1,000 pages; about $0.024 for 100 keyword ideas from Labs; $0.024 plus $0.000036 per row for backlinks. A new account comes with $1 of credit, enough for roughly 40 of those 100-keyword Labs requests or 500 Live SERP calls. After the trial, the minimum top-up is $50 and the balance never expires.

What follows separates the free part from the metered part, puts the current endpoint rates in one table, and covers five places where a bill climbs faster than the price list suggests. It also explains why the setup guide you found last month may describe a server that no longer exists.

> **Short version.** Spend the $1 first to price your own workload, then decide whether the $50 top-up is worth it. If you already know you'll be querying this weekly, top up once, set a daily cap on the endpoints you actually use, and run batch jobs through the Standard queue.
> 👉 [Start with the $1 trial credit on DataForSEO](https://try.dataforseo.com/cash20)

## The price list, since there are no plans to compare

DataForSEO doesn't sell monthly plans, seats, or tiers. The product is a set of metered API endpoints, and the MCP server is a thin front end on top of them. So instead of a plan comparison, here is what your assistant's requests actually cost. Every row below has been cross-checked against DataForSEO's own pricing pages and recent third-party write-ups.

| Data / endpoint | Billing unit | Unit price | Typical request | Start here |
| --- | --- | --- | --- | --- |
| Google SERP, Standard queue | Per page of 10 results | $0.0006 ($0.60 per 1,000) | 500 rank checks: about $0.30 | [Open an account](https://try.dataforseo.com/cash20) |
| Google SERP, Priority queue | Per page of 10 results | $0.0012 ($1.20 per 1,000) | 500 checks with a 2-minute delivery target: about $0.60 | [Open an account](https://try.dataforseo.com/cash20) |
| Google SERP, Live | Per page of 10 results | $0.002 ($2.00 per 1,000) | One query, top 10: $0.002 | [Open an account](https://try.dataforseo.com/cash20) |
| DataForSEO Labs | $0.012 per task + $0.00012 per item | 100 keyword ideas: about $0.024 | 200 suggestions: about $0.036 | [Open an account](https://try.dataforseo.com/cash20) |
| Backlinks | $0.024 per request + $0.000036 per row | 1,000 rows: about $0.06 | Backlink summary, ~2 s turnaround | [Open an account](https://try.dataforseo.com/cash20) |
| LLM Mentions (AI Optimization) | $0.10 per task + $0.001 per row | 100 rows: about $0.20 | Brand mentions in AI answers | [Open an account](https://try.dataforseo.com/cash20) |
| OnPage content parsing | Per call | $0.00015 | Parse one page as Markdown: $0.00015 | [Open an account](https://try.dataforseo.com/cash20) |

One caution about the Keywords Data family: DataForSEO's pricing page lists rates "from $0.0012 per task," while a recent review documents Google Ads search volume at $0.06 per task for up to 1,000 keywords. Those are different endpoints inside the same API, so don't budget off the "from" figure alone. If search volume is the reason you're connecting, price that specific endpoint before you commit.

## Does the MCP connection itself cost anything?

No. The server is open source under Apache-2.0, the code lives in DataForSEO's own GitHub repository, and the company's MCP page states the position plainly: pay for data, not for seats. There is no MCP surcharge, no per-connection fee, and no separate subscription to unlock it. Hosting it yourself costs nothing beyond your own compute, and the hosted version bills the same endpoint rates as a direct API call.

You have two ways to connect:

- **Hosted:** point your client at `mcp.dataforseo.com/v3/mcp` and sign in with OAuth.
- **Local:** run `npx -y dataforseo-mcp-server` on Node.js 18 or newer, or the `dataforseo/mcp` Docker image on port 3000, using your API login and password (or a Base64 Basic auth header).

Client setup, in the places most people trip:

- **Claude:** Customize → Connectors → Add custom connector → paste the hosted URL → approve the authorisation request. The first tool call in a chat also asks for approval, which is a good moment to check the assistant picked a sensible endpoint.
- **Claude Code:** `claude mcp add` with the remote URL and a Base64 Basic auth header, if you'd rather not use OAuth.
- **ChatGPT:** turn on developer mode, add a plugin using the MCP URL, choose OAuth. The web version of ChatGPT needs a Pro, Enterprise, or Edu plan for this.
- **Cursor:** Settings → Tools & MCPs → add a custom MCP with `url` pointing at the hosted server. Cursor caps active tools at 40, which matters if you self-host and switch every module on.
- **Codex:** DataForSEO publishes an official plugin you add through `codex plugin marketplace add dataforseo/codex-plugins`.

👉 [Connect the free MCP server to a DataForSEO account](https://try.dataforseo.com/cash20)

## What $1 buys, and what the $50 minimum actually commits you to

The $1 trial credit needs no card and can be spent through the MCP server like any other balance. At current rates it covers about 40 Labs requests of 100 keywords each, or 500 Live SERP calls. That is enough to price your real workload: run the queries you'd actually run in a week, then read the dashboard and multiply.

A third-party reviewer who logged 30 days of production work across nine APIs spent $34.42 in total, with AI Optimization at $17.05 and Labs at $9.44 accounting for most of it. Treat that as a scale reference from someone else's workload, not a forecast for yours. The point is that a serious month of mixed research can land under the $50 minimum.

Money facts worth knowing before you pay:

- **Minimum top-up:** $50, charged once, not recurring.
- **Expiry:** the balance never expires. Unused credit sits there for months or years.
- **Refunds:** only a first-time credit purchase can be refunded, within 30 days.
- **Rate limit:** the docs allow up to 10,000 API calls per minute, which is far more headroom than an agent needs.
- **Daily caps:** you can set a spending limit for the whole account, or for a single API or endpoint. Once the cap is hit, tasks return error **40203** until the next UTC day. A looping agent stops instead of draining the balance.

Set the cap before you let anything run unattended. That single setting is the difference between a $3 experiment and a $300 surprise.

👉 [Top up the $50 balance once you've priced your workload](https://try.dataforseo.com/cash20)

## Five ways the bill runs hotter than the price list suggests

**1. Failed tasks are still billed.** In one published test of 22 Live calls, six came back with an "Internal SE Server Error" and each was charged the full $0.002. If your agent retries automatically on errors, a broken endpoint can burn credit in a loop. Cap the retries in your prompt or your code.

**2. Search operators cost five times the base price.** A `site:` query is billed at 5× the normal SERP rate, so a bulk site-restricted crawl is not the cheap operation it looks like. The same reviewer used OnPage content parsing at $0.00015 per page to discover internal links instead, which came out far cheaper than the equivalent operator query.

**3. Live mode is the expensive, slow option.** At $0.002 per query it costs over three times the Standard queue, and the third-party latency test measured a median of 4.9 seconds on successful Live requests, against 1.5 seconds for SerpApi on the same queries that morning. Queues are cheaper, but their order isn't guaranteed: in the same test, most Standard tasks finished ahead of Priority ones, and three tasks were still queued after ten minutes against a documented 45-minute target. Pay for Priority only when a result genuinely has to land within a couple of minutes.

**4. The default response format hides your spend.** Responses come back in DataForSEO's AI-optimised format: trimmed JSON with empty fields removed, and endpoints that take a `depth` or `limit` parameter default to **10 results** unless you ask for more. That format does not include a cost field, so nothing in the conversation tells you what a call just cost. Asking the assistant to set `noAiMode` to true returns the standard format with the cost included, at the price of a much larger response.

**5. The model picks the endpoint, and it can pick an oversized one.** With the current four-tool server, the assistant reads the docs and decides which endpoint to call. It may choose a pricier endpoint or a smaller result set than you intended, so name the data and the count in your prompt ("top 20 keyword ideas for this seed in the UK"). Watch response size too: a published backlink test had 33 backlinks return roughly 59,000 characters. Keep `limit` at 10 to 20, use `mode: one_per_domain` on backlinks, and ask for a summary by domain.

Two more soft spots from that backlink test: "broken" and "lost" link flags lagged behind reality, with 33 links flagged as broken still returning 200 when checked by hand, and DataForSEO's rank and spam score are third-party estimates rather than Google numbers. Verify before you email anyone or file a disavow.

## How many tools does the server have right now? It depends on which version you're reading about

DataForSEO's current MCP server exposes **four tools**: `docs_index`, `docs_list_sections`, and `docs_search`, which let the model read the official API documentation, plus `api_request`, which fires an authenticated request at whichever endpoint it selected.

Earlier versions worked differently. A test published in early November 2026 recorded a handshake returning server version 2.9.14 with 89 tools spread across Labs, backlinks, AI optimization, SERP, Keywords Data, OnPage, domain analytics and more. By late November, DataForSEO's documentation described the four-tool design. The old multi-tool server still runs, but it is no longer updated, and a number of help-centre articles and third-party posts still describe it.

What this means in practice: follow the current documentation rather than a tutorial from October. The hosted endpoint is `mcp.dataforseo.com/v3/mcp`, and the GitHub README matches it. If you self-host, switching modules off keeps the tool list short enough for Cursor's 40-tool ceiling.

Worth adding: DataForSEO's own MCP page lists seven APIs (SERP, Keywords, Labs, Backlinks, On-Page, Business Data, Domain Analytics), while its AI Optimization endpoints, including LLM Mentions and LLM Responses, are reachable through the API as well. The official page is behind the product here, not ahead of it.

## What the same money buys elsewhere

All figures below are published prices, checked against vendor pages and recent reviews. No links, no codes.

| Provider | What you pay | Where it fits |
| --- | --- | --- |
| DataForSEO | Pay as you go, $1 trial credit, $50 minimum top-up, balance never expires; $0.60 per 1,000 Standard SERPs, $2.00 per 1,000 Live | Raw data at the lowest per-call price, fed into your own agent or pipeline |
| SerpApi | $25/month for 1,000 searches, 250 free searches monthly, ~1.5 s median in the same latency test | Single-query SERP work where speed matters more than breadth |
| Ahrefs | Lite at $129/month and up; MCP access tied to plan level, consumes the plan's API units | You want curated metrics and a UI, not raw JSON |
| Semrush | Requires Semrush One, SEO Classic, or a Trends API subscription with at least 50,000 units per month | Teams already standardised on Semrush reporting |
| SE Ranking | MCP listed in every plan; wallet from $50 for 250,000 credits | All-in-one rank tracking plus a bit of MCP access |

The honest split: Ahrefs and Semrush sell finished metrics and an interface to read them in. DataForSEO sells the raw material and lets your assistant do the interpretation. If you want a number you can paste into a client deck without checking, the subscription tools are less work. If you want a thousand numbers for under a dollar and an LLM to sort them, this is the cheaper route.

## Which way to go

- **You want to know whether this works at all:** spend the $1, keep `limit` low, and run the exact queries you'd run in a real week. No card needed.
- **You'll query this weekly or daily:** top up $50, set a daily cap per endpoint, use the Standard queue for anything that can wait, and save outputs to files so you don't pay twice for the same data.
- **You need a sub-two-second answer per search:** the latency numbers favour SerpApi for that specific job.
- **You already pay for Ahrefs or Semrush:** use the MCP access bundled with what you have before adding a second data source.

Before you pay, confirm three things on DataForSEO's pricing pages: the current rate for the specific endpoint you'll hammer, the daily limit you've set in the dashboard, and the refund window, which applies to a first credit purchase within 30 days and not to later top-ups. Rates do change. The $100 monthly minimum on the Backlinks API was scrapped on 1 July 2026, which is what made one-off link checks viable for small sites in the first place.

👉 [Open the DataForSEO account and spend the $1 before you top up](https://try.dataforseo.com/cash20)
