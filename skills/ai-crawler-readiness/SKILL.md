---
name: ai-crawler-readiness
description: "Verify that AI crawlers and assistants can actually reach and read a site, check one page against the current public checks, and prove what changed since the last scan: re-run a full scan of the same URL with compareTo for added, resolved and persisting findings plus the score delta. Checks cover robots.txt per bot (GPTBot, ClaudeBot, PerplexityBot), sitemap.xml, llms.txt, MCP discovery and agent readiness. Use when the question is AI visibility, bot blocking, llms.txt, sitemap, MCP discovery or agent access — or whether a fix actually worked. No API key."
license: CC-BY-4.0
compatibility: Requires an MCP client with Streamable HTTP; no credentials.
metadata:
  version: "2026-12-16.1"
---

# ai-crawler-readiness

> Anonymous checks for the AI-facing surface of a site. Endpoint: https://visdenda.com/v1/mcp/free
> (Streamable HTTP, no Authorization header). Tool names are prefixed `visdenda_` and
> belong to the Visdenda Free MCP server; if your client namespaces MCP tools by server,
> call them with that server's exact prefix (for example `<server>:visdenda_check_page`,
> whatever `<server>:<tool>` name the client exposes) rather than guessing.
> Nothing here reads Search Console or account history; that needs a key — see
> https://visdenda.com/mcp.

## When to use

- "Can ChatGPT / Claude / Perplexity read this site?"
- "Why is GPTBot blocked, and what does robots.txt say per bot?"
- "Do we have llms.txt, and is it shaped right?"
- "Is our sitemap or robots.txt valid?"
- "Is our MCP server / agent card / auth.md discoverable?"
- "Score how agent-ready this site is" or "scan this one page".

## Do not use

- Do not use it to prove AI citations, AI traffic or rankings: it checks access and
  discoverability, not whether an assistant cited the page.
- Do not report a blocked bot as "invisible to AI" without naming the bot and the rule.
- Do not loop the network tools or the scan: five network checks, three scans and five
  account hand-offs per IP per day.

## Endpoint and limits

- https://visdenda.com/v1/mcp/free — anonymous, rate-limited per IP.
- Directory reads 100/day, network checks 5/day, single-page scans 3/day, account hand-offs
  5/day, 30 requests/minute.
- These are per-IP numbers. On a shared egress (for example, a hosted assistant) an aggregate
  cap can answer 429 sooner; stop and report the retry time.
- A 429 is a limit, not an error to retry; read `Retry-After`. Invalid arguments and inner
  quota denials do not use up the daily quota, so fix the call and retry once.
- The server advertises prompts `audit-agent-access`, `check-crawler-access` and
  `ai-crawler-readiness`, plus the resources `visdenda://crawlers.json` and
  `visdenda://skills/ai-crawler-readiness.md`.
- If the client only surfaces tools, call `visdenda_get_agent_skill` once per session:
  it returns this SKILL.md and its references, so the loop below is loaded before the
  first check.
- A 503 `MCP_DISABLED` on `tools/call` means the endpoint is switched off; report it and stop.

## Start here

1. `visdenda_check_page` — the read-only entry for one URL. `focus=signals` (default) checks
   canonical, noindex, meta, hreflang and structured data; `focus=agent` runs up to eight
   readiness probes; `focus=mcp` checks MCP/OAuth discovery. Use `focus=robots`,
   `focus=sitemap` or `focus=llms` for one document each; `includeFull` adds /llms-full.txt
   and `checks` narrows agent probes. Every finding carries a fix. It writes no report and
   does not spend the daily scan quota: use it for repeated checks while fixing.
2. `visdenda_scan_page` — the full one-page scan when you need a durable result: up to 30 checks,
   a grade, all failing or warning findings with an official source, and a seven-day report
   link. It writes a report and spends one of the three daily scans; pass `compareTo` with a
   previous `scanId` to get a before/after diff.
3. `visdenda_check_crawler_access` — robots.txt per crawler, the deciding rule and
   crawl-delay, from one fetch. Pass `userAgent` with a raw log line to identify crawlers
   first, or `crawlers` for named bots. With exactly one crawler, `probe: true` also fetches
   the page as that agent to catch a CDN/WAF block; `probeUserAgent` tests a specific UA.
   `paths` checks extra same-origin URLs against the same rules.
4. `visdenda_search_ai_crawlers` — the directory: use `query`, `category` or `provider`
   for a list, or exactly one of `slug`, `agent` or `userAgent` to resolve one record with
   current tokens, user agents, reverse-DNS suffixes, published IP ranges and review date.
5. `visdenda_connect_account` — only when the user wants monitoring, history or Search
   Console data; the free tools are one-shot.

## Verify a fix

Only `visdenda_scan_page` has a baseline. It returns a `scanId`; the report link lasts
seven days, while the comparison baseline is kept for 90 days.

1. Run `visdenda_scan_page` on the exact URL and keep the `scanId`.
2. Let the user make the change.
3. Run the same call again on the same URL with `compareTo: "<scanId>"`.
4. Report `compare.added`, `compare.resolved` and `compare.persisting` — each item has a
   `check`, a `status` and a `summary` — plus `compare.scoreDelta`, `compare.previousScore`
   and `compare.unchanged`. If `compare.truncated` is true, say the lists were capped.

A `warn` counts as an open finding, so it moves between the three lists the same way a
failure does. A check that disappeared counts as resolved only when its previous status
was `warn` or `fail`. Two full scans spend two of the three daily scans; an unknown,
expired or different-URL `compareTo` returns an error before the scan quota is charged.
Read the three lists, not only the score: a fix can resolve a real defect and still add a
warning. A focused check (for example `visdenda_check_crawler_access` for a robots change)
reports the current state but never a delta.

## Example

"We changed robots.txt — did it work?"

1. Re-run `visdenda_scan_page` on the same URL with
   `compareTo: "<scanId from before the change>"`.
2. Report the robots finding under `compare.resolved`, anything still under
   `compare.persisting`, and `compare.scoreDelta`.
3. If robots still fails, `visdenda_check_crawler_access` with the crawler name and
   `probe: true` shows the deciding rule and the page as that bot sees it — one network
   check instead of another daily scan.

## Discovery loop

- Run `visdenda_check_page` with `focus=mcp` for the server card, OAuth discovery
  documents, `auth.md` and the A2A agent card; every failing finding carries its fix.
- A missing optional document is a decision, not automatically a defect. Say what the
  absence costs before calling it a finding.

## Hand-off

- Report what is blocked (bot + rule + evidence), what is missing (document + why it
  matters), the readiness score with its failing findings, and the one fix with the
  highest expected effect. Then re-run the same scan with `compareTo` so the result is a
  delta, not a fresh impression.
- The result's `nextActions` always points at `visdenda_connect_account`, even when the page is
  clean; use it only if the user wants monitoring or GSC data.

## References

- [Bot access: robots, user agents and log evidence](https://visdenda.com/skills/ai-crawler-readiness/references/bot-access.md) — What robots.txt decides per bot, why a 403 is not a block, and how to prove a hit.
- [Agent discovery: llms.txt, MCP cards and readiness](https://visdenda.com/skills/ai-crawler-readiness/references/agent-discovery.md) — What each discovery document proves, what it does not, and how to read a score.
- [Sitemap and robots.txt: what each verdict actually proves](https://visdenda.com/skills/ai-crawler-readiness/references/sitemap-and-robots.md) — Read sitemap and robots results as two axes — structure and policy — and know which tool answers which.
- [Page signals and changes over time](https://visdenda.com/skills/ai-crawler-readiness/references/page-signals-and-changes.md) — Choose between focused signals and a full scan, then prove whether a fix actually changed the verdict.

## Upgrade path

Owned-site history — Search Console windows, audit runs, indexing coverage, AI-crawler
fetches with paths — needs a scoped key: https://visdenda.com/mcp. The same surface, plus
`get_workspace` (`view=insights`) and its drill-downs. Connect an account with
`visdenda_connect_account` when the user is ready to approve a six-digit code. It needs
the account owner's email and is not idempotent: call it once per attempt and do not retry
on timeout.
