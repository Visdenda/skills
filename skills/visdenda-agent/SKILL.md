---
name: visdenda-agent
description: "Analyze and operate a site's SEO with Search Console, crawl evidence, a unified site profile, Content Health and a GEO citation ledger: declining pages, low-CTR queries, cannibalization, indexing gaps, technical findings, internal-link and topic gaps, which pages to refresh or expand, CMS write capability, AI-crawler blind spots, fixed GEO prompts, and which prompts make AI answers mention or cite the site. Use when the user asks why organic traffic changed, what to fix or refresh first, why a page is not indexed, how pages should link, what can be edited on the site, whether AI assistants can read it, which keywords are tracked, which prompts earn AI citations, when drafting, refreshing or generating content in the site's style, or when setting up a site profile or credit budget. Requires a scoped Visdenda API key."
license: CC-BY-4.0
compatibility: Requires an MCP client with Streamable HTTP and a Bearer token.
metadata:
  version: "2026-12-23.4"
---

# visdenda-agent

> Let an AI agent read Visdenda's judgment layer, drill into the evidence, fix the site,
> and verify the fix. Full endpoint reference: https://visdenda.com/docs/api (live from
> https://visdenda.com/openapi.json). MCP alternative: https://visdenda.com/docs/mcp (same key, read-only by
> default; write tools need explicit confirmation).

## When to use

The user's own site needs SEO analysis, a fix decision, or a verified outcome: search
performance, indexing, technical findings, content decay, Content Health and refresh
priorities, AI-crawler visibility, GEO citations, or a competitor gap. It also covers content
production: drafting, refreshing or generating an article in the site's writing style,
setting up or synthesizing the unified site profile, and planning next month's content. Tie
the answer to evidence, not a checklist.

## Do not use

- Do not use it on a site the key cannot access. Competitors are read-only comparison
  targets (`get_competitor`), not owned sites; every write tool rejects them.
- Do not run a paid research or platform-credit call before the user accepts the estimate.
- Do not claim a ranking factor, citation rate, Content Health score or traffic outcome the
  tool did not return.
- Do not approve, batch-approve, apply or publish a Task/piece of content on your own unless
  the human explicitly instructs you to carry out that decision. Approval and publication are
  human decisions; you propose, brief, draft, generate and prepare.

## Auth

- Header: `Authorization: Bearer <YOUR_API_KEY>` (admin-issued; plaintext shown once).
- Tool → scope: `get_agent_skill` and `search_docs` need any authenticated key. `audit:read` covers
  `get_workspace`, `get_site`, `get_page`, `get_gsc`, `get_audit`, `get_geo_ledger` and
  `inspect_url` (`get_research` `view=workbench` also needs it). `sites:read` covers
  `get_competitor`; `research:read` covers `get_research`; `keywords:read` covers
  `get_keywords`; `rules:read` covers `get_rule`. Writes: `sites:write` for `manage_site`
  and `manage_competitor`; `audits:write` for `manage_audit`, `manage_task`,
  `manage_geo` and `manage_content`; `keywords:write` for `manage_keywords` (implies read);
  `research:write` for `run_research` and `run_geo_sample`. Each tool description names its
  scope; do not infer per-action scopes.
- The free face (`ai-crawler-readiness`) needs no key.
- Missing key and insufficient scope both answer 401 (protocol `-32002`); add the missing
  scope to the key (or issue a new key) before retrying.
- Tool names in this skill are the published Visdenda MCP tool names. If your client
  namespaces MCP tools by server, call them with that server's exact prefix (for example
  `visdenda:get_workspace` — whatever `<server>:<tool>` name the client exposes) rather
  than guessing.

## Start here

| Situation | First call |
| --- | --- |
| No site chosen, or only a domain | `get_workspace` with `view=sites` — attention order; resolve the domain to a `siteId`. |
| Key owns no sites | `manage_site` `action=add` → `action=verify` (Google-bound sites skip manual verification) → `manage_audit` `action=run`. |
| Is this site ready, and what data does it have? | `get_site` with `view=readiness` — verification plus Search Console / GA4 / collector / DataForSEO connection. Read it before research, audits or writes. |
| Business model, audience, competitors, key pages or writing style unknown | `get_site` with `view=profile` — the unified site profile only path: profile (business, offers/prices, audiences, positioning, writing tone/styleStructure/audience/do-don't/citationPolicy/exemplarUrls, visual, authors, publishing) plus `state` (missing/suggested/confirmed), `fields` (source/locked/skipped), `pendingSuggestion`, `synthesis` (state, lastRunAt, lastError, freeFirstSynthesisAvailable, regenerationCredits), setup and siteTypes. Writes need `sites:write`: `action=profile` (merge-patch; human-locked fields rejected), `action=profile_synthesize` (first synthesis is free once site page content exists (or after the first completed audit); manual regeneration needs `confirm:true` + configured credits, `overwriteConfirmed`/`force` with user approval), `action=profile_suggestion` (`suggestionAction=apply|dismiss` pending suggestion; locked fields stay untouched), `action=profile_market_enrichment` (optional DataForSEO: preview estimate then confirm; platform credits or BYO key; writes an unconfirmed pending suggestion only and is never part of default free synthesis). `view=profile_suggest` is deterministic writing-style sampling from ≤4 own pages (no LLM, read-only). A missing profile (or one without brand direction/writing rules) keeps competitor brand fit unknown, caps content-brief confidence and adds a brief risk when a competitor source is off-brand. |
| Run history or a delta | `get_site` with `view=status` — runs, changes and GSC in one read. |
| Resuming earlier work | `get_site` with `view=handoff` — latest worklog note, fix Re-checks, audit/GEO runs and their evidence refs. It is account+site scoped, so a rotated or deleted key does not erase it. Then read `view=worklog` for the full log. |
| What happened across tasks, receipts, fixes and audits | `get_workspace` with `view=events` — account-level Loop Event log; use `since`/`cursor` for increments and re-read the linked resource before acting. |
| Where is the proof of a write or outcome? | `get_workspace` with `view=receipts` — publish (CMS), verify (live Re-check) and measure (Outcome) receipts; `receiptId` for one detail. The console Receipts page shows the same unified list. |
| An API error, scope or quota is unclear | `search_docs` (`q`) — search Visdenda's own docs (cited excerpts, source URLs) before asking a human. |
| Which keywords am I tracking? | `get_keywords` (`siteId`, `limit`/`offset`) — the site's keyword rows with the `tracked` flag plus cached volume, difficulty and CPC. Zero vendor cost; no paid call. |
| What did this query rank last time? | `get_research` with `view=serp` (`siteId`, optional `queries`) — the latest stored SERP snapshot per query with rank/URL/title/features and `fetchedAt`/`expired`. Zero vendor cost; buy a fresh snapshot with `run_research` `tool=serp` only when it is missing or too old. |
| Where a finished research run is stored | `get_research` with `view=reports` — paid SERP/keyword runs are stored per `siteId` and readable from the console's Pages → Keywords → Research views, scoped to the account and pageable; read the same stored SERP rows per query with `view=serp` before paying for a refresh; paid `tool=metrics` runs of any size land there as a Keyword metrics report (10+ terms is a batch, smaller paid lookups are lookup reports); cache-hit-only runs do not create a duplicate report, and a lookup never adds candidates to the keyword set. Read rows with `view=report` (filters: minVolume/maxKd/intent/include/exclude/seed; `format=csv` for the full filtered document). |
| Which page should I write or fix next? | `get_research` with `view=workbench` (`siteId`, optional `reportId`, `window=28|90`) — joins the latest keyword report with GSC query×page rows and returns one row per keyword: current page, position, impressions, action (improve existing / create page / monitor / consolidate), deterministic score and reason. Without GSC it returns `coldStart: true` rows ranked by volume × KD × intent. Needs both `research:read` and `audit:read`; zero vendor cost. |
| What changed since the last research run? | `get_research` with `view=compare` (`reportId` + `baselineReportId`) — added/removed/changed keyword or SERP rows. |
| Who is competing on these queries, and can I add them? | `get_competitor` with `view=discovery` — candidates from the latest keyword compare plus the site's stored research SERP snapshots (`sources`/`sampleUrls` say which evidence); promote one with `manage_competitor` `action=add_target` (`siteId` + bare `domain`, preview then `confirm:true` + idempotency key), or add several at once with `action=discover_add` (`siteId` accepts a site id, bare domain or site name; same preview/confirm contract, capped by the per-site competitor limit). |
| Which competitor topic should we write next? | `get_competitor` with `view=opportunities` — topic clusters ranked by a 0–100 priority from coverage, demand evidence, brand fit (deterministic direction + writing-tone rules from the site profile), differentiation and effort, each with `nextAction` (create_brief / refresh / consolidate / watch). Read `readiness.blockers` first; if the site profile is missing or has no brand direction/writing rules, read `get_site` `view=profile` and synthesize/suggest it with `manage_site` `action=profile_synthesize`/`action=profile` before treating fit as a ranking input. Check `fit.verdict` (aligned / review / off_brand / unknown), `fit.matched`, `fit.tone` and `fit.reasons`: off-brand clusters are down-ranked but shown; do not turn them into briefs or pages without a brand-fit reason. Items with neither coverage nor demand are `scored=false` and must not be shown as zero-priority. Unverified demand keeps a low baseline, not zero demand. `view=gaps` is only the page-level near-duplicate check. |
| Which competitor articles should I learn from? | `get_competitor` with `view=articles` (analyzed pages with core keyword/angle/word count) or `view=topics`; batch-analyze up to 5 uncovered pages with `manage_competitor` `action=analyze_gaps`, then `action=consensus`/`action=score_draft` for coverage evidence. |
| Which pages should we refresh or expand next? | `get_site` with `view=content_health` — latest snapshot overview, top queue, data availability/`na`, `geoSummary`, auto budget/cadence/last run — and `view=content_gap` (content-gap pages, optional `limit` 1-50); then `get_page` with `view=content_health` (`url`) for issues/evidence/`geoDiagnostics`/`recommendation`/history. Every issue carries `evidenceRef`, what, why and `suggestedAction`; missing data is `na`/not evaluated, never zero or fabricated. There is no MCP write or run action for Content Health: runs, refresh confirmation and the GEO plan are console/HTTP (`/v1/seo/me/sites/:id/content-health/...`). Free sites get baseline/manual refresh only; paid sites run daily inside a per-site auto budget of 60% of monthly credits divided by active sites, low-confidence findings never auto-task, and each page has a 30-day cooldown. Load the `content-health` reference for the loop. |
| Drafting, refreshing, generating or rewriting an article | `get_site` with `view=profile` for unified business and writing context (offers, audiences, pillars, key pages, writing tone/structure/audience/do-don't/citation policy; missing profile keeps brief confidence below high — synthesize or complete with `manage_site` `action=profile_synthesize`/`action=profile`; `state=missing` never blocks reads). `get_site` with `view=profile_suggest` returns deterministic writing-style metrics from up to 4 own-site pages (maps to writing.tone/writing.styleStructure). Check Content Health first with `get_site` `view=content_health`/`view=content_gap` and `get_page` `view=content_health`. Then read the content proposal, latest brief and draft with `get_page` `view=content`; its text shows outline, queries, brief risks/acceptance and approval staleness; pass `includeDraftBody:true` to embed the draft markdown in text (and structured). Load the `content-production` reference before writing. |
| Where do I turn a keyword decision into a content proposal? | `manage_content` `action=propose` (`kind=fix|new_page|refresh`; targetSlug/title/outline/targetQueries, optional sourceRef; a competitor page uses `{kind:"competitor", ref:"<competitorSiteId>:<urlKey>"}`) → `action=brief` with `confirm:true` to generate (without confirm it reads the latest brief; preview via `run_research` is the cost estimate) → `action=draft` (deterministic checks/claim-fact/originality gates) or `action=generate` (platform Workers AI generation with reserved/settled/refunded credits). `action=batch_approve` validates up to 50 proposals item by item; approval and publication are human decisions, so call it only when the human explicitly instructs you to carry out that decision. Drive lifecycle decisions with `manage_task` (`taskId=content:<id>`: approve/reject/apply/mark_published/verify/recheck/reopen/measure) and only when the human has decided. `recheck` returns a verified content Task to draft and reruns the draft checks in the same cycle while the original publish date, T+1/7/14 index watch and T+28/56 outcome windows stay unchanged. `apply` previews/publishes to the site's CMS connection (mode draft or live, agent-apply switch required); `measure` settles the T+28/T+56 Outcome windows; `reopen` opens the next cycle (including a supplementary cycle from verified). A Now attention item can be started as a task with `manage_task` `action=start` (pass siteId + the inbox item id). After changing a brief or draft on an approved Task, re-approve before mark_published — stale approval returns 409. On a self-built / no-CMS site, approval arms the server-side live probe: once the deployed page matches, the server records `published` + `verified` automatically — do not ask the human to confirm deployment/HTML or call mark_published or `verify` proactively; read `liveProbe` in the task detail and act only on attention/expiry (stale approval → re-approve; mismatch → check deploy/content and verify manually; expired). Manual mark_published or `verify` remain fallback. |
| Check a draft before human review | `get_page` with `view=content_check` — deterministic duplicate, cannibalism, outline, question and citation checks plus claim/fact/originality gates on the latest draft or a supplied body; no write. Text gives pass count plus non-pass kind/detail/evidence; `meta_length` is only evaluated when a meta description is supplied (CMS publish path). `draftMissing=true` means no draft exists yet. |
| What is planned for this month? | `get_site` with `view=content_plan` (optional `month=YYYY-MM`) — clusters, orders, content proposals and existing/new page counts in bounded text rows and structured plan; a projection, not an approval. |
| Did a published article move the needle? | `get_page` with `view=content_outcome` (`proposalId`) — T+28/56 machine windows and control pages when available; read-only. `measure=page_demand` reads page impressions; `measure=query_landing` reads query landing-page competition (leader/non-leader share) with the `cannibalization` block (query, baseline, both windows, reduction, reason) — report that evidence, never recompute from page impressions. `observing`/missing/`insufficient` (no data or unpaid) is not failure. |
| Is this a new page or a refresh of an existing one? | `get_research` `view=workbench` gives the per-keyword action (improve existing / create page / monitor / consolidate), then `get_gsc` `view=query_coverage` shows the URL Google already associates with the intent. Read the `content-health` and `content-production` references before opening a content proposal. |
| Is the site indexed, and can I trigger a check? | `get_site` `view=index` returns the latest job + daily quota + sitemap rows. `manage_site` `action=index` (`source=sitemap|audit|urls`) runs one job. Daily auto-sync is configured in the console only (paid Starter active slot with bound GSC required); there is no MCP action for it. |
| How much an account called, its credit balance and limits | `get_workspace` with `view=usage` — plan/quota plus the unified credit balance (available/reserved/total/buckets/nextExpiryAt/autoBudget) and research/GEO vendor spend marked BYO-or-platform; spend by site and by tool and the per-call budget. Includes both BYO-key and platform-funded spend. |
| Which AI answers mention or cite the site | `get_geo_ledger` — fixed prompts × engines × samples; every rate carries its denominator. `view=prompt_sources` lists the third-party pages/domains cited per prompt (the placement target list); drill into one with `view=citing` (`url` or `domain`, same window/set) to see which prompts, engines and models cited it. `run_geo_sample` previews calls + `estimatedCostUsd`/`estimatedCostBasis`, supports a BYO DataForSEO key (0 credits) or platform credits (vendor cost × 500) with `maxCostUsd`/`maxCredits`/`usePlatformCredits`, and `profile=economy|balanced|thorough` trades cost for model tier; each answer records its model. |
| Setting up or changing what gets measured | `manage_geo` `action=create_set|add_prompts|archive_prompt|update_set` — edit the fixed prompt set under `audits:write`; each action previews until `confirm:true` with an idempotency key. |
| Generating images, exporting code or delivering approved content | `get_page` `view=content_assets|delivery_attempts` and `get_site` `view=content_delivery|content_measurement|content_quality_feedback` read assets, delivery history/health and site measurement. `manage_content` `action=image_generate|image_regenerate` previews then generates images (credits reserved/settled/refunded; charts need real `chartData`); `action=export_code` returns deterministic files/bundle for an approved proposal (never publishes); `action=deliver` delivers one approved proposal via site defaults or explicit `cms|github_pr`, and `action=batch_deliver` queues up to 25 (poll `get_site` `view=content_delivery`). `manage_site` `action=delivery_defaults` sets the site's auto-delivery flag/channel/mode. Approval and publication remain human decisions; preview first and use `confirm:true` + idempotency key. |
| Sharing a report, receipt or GSC view | Console: Runs → Share or Receipts → Share (or the REST sharing endpoints in `/docs/api`); sharing is not exposed as an MCP tool. Read proofs with `get_workspace` `view=receipts`. |

## Before any site work

A site that is not in this account, or not verified, has nothing to optimize — conclusions
drawn on it are unfounded. Check first, stop early, and send the human to the console.

1. Resolve the domain (`siteId` bare host on site tools, or `get_workspace` `view=sites` with `domain=`). If the site is not
   listed, stop: `manage_site` `action=add`, then `action=verify`. Do not substitute a
   different site, and never research a site that was not added.
2. Read `get_site` `view=readiness`. Research, audits and writes require
   `verifyStatus: verified`; unverified calls terminate with `SITE_NOT_VERIFIED` and a
   `nextActions` list — relay it, do not retry blindly.
3. Connect what the question needs, in the console, before spending credits: Search Console
   for clicks/impressions and inspection, GA4 for sessions and conversion, the collector probe
   for AI-crawler hits, and for paid research/GEO either a connected BYO DataForSEO key (0
   credits) or platform credits at vendor cost × 500 (`get_research` `view=estimate` reports
   `needsCredentials` and the funding mode).
4. When a source is missing, say which one is missing and that the number is unknown — not
   zero — then stop the part of the task that depends on it. Continue only with the sources
   that are connected.
5. Before ranking competitor opportunities, prioritizing Content Health, or drafting a brief,
   read `get_site` `view=profile`. Unified Site Profile is the only profile path: read
   `state`, `fields` (source/locked/skipped), `pendingSuggestion`, `synthesis` and setup/
   siteTypes. A missing profile leaves competitor fit unknown, adds a brief risk and caps
   brief confidence below high. Synthesize or complete it with `manage_site`
   `action=profile_synthesize` (first synthesis is free once site page content exists (or after the first completed audit);
   manual regeneration needs `confirm:true` + configured credits and user approval) or
   `action=profile` merge-patch (requires `sites:write`; human-locked fields are rejected and
   stay untouched). Apply or dismiss a pending suggestion with `action=profile_suggestion`.
   Optional DataForSEO market enrichment is `action=profile_market_enrichment` (preview
   estimate then confirm; platform credits or BYO; writes an unconfirmed suggestion only and
   is never part of the default free synthesis). If the connection lacks `sites:write`, ask
   the human to reconnect with the Sites Act scope or issue a key that has it; do not retry
   the write or substitute a different tool. `view=profile_suggest` samples deterministic
   writing-style metrics from ≤4 own pages (no LLM, read-only).
6. Check the plan and credit wallet before a metered action: `get_workspace` `view=usage`
   reports plan/quota, unified credit balance and auto budget. Never confirm a metered call
   without the user's approval of the estimate.
7. Content Health is read-only through MCP: `get_site` `view=content_health`/`view=content_gap`
   and `get_page` `view=content_health` show the latest snapshot, but runs, refresh
   confirmation and GEO plans are console/HTTP only. Do not invent an action for them.

## Plans, credits and cost

- **Free**: 1 site, 100 one-time credits valid 30 days, no automatic tasks.
- **Starter**: $39/month, 1 site, 2,000 credits/month, 7-day trial with 500 trial credits.
  Extra sites self-serve: 2–3 sites +$24/site/month, 4–6 +$19/site/month, 7–10 +$14/site/month,
  each site adding 1,200 credits/month; above 10 sites is manual/hidden. There are no
  legacy multi-tier plans and no hidden white-label or bulk-client delivery surface.
- **Unified credit wallet**: one account wallet meters all metered work. A site's first audit
  covers 1,000 pages free, then 1 credit per 10 successful pages; competitor sampling costs 2
  credits per 10 successful pages; JS rendering is 2×. Paid research, GEO sampling, content
  generation, image generation and market enrichment use a BYO DataForSEO key (0 credits) or
  platform credits at vendor cost × 500. Content fixed processing/image model and profile
  regeneration pricing is configured server-side (check the preview). Credit packs are not
  available. Reads, receipts, outcome settlement, index watch and rechecks cost 0 credits.
- `get_workspace` `view=usage` is the source of truth for balance, buckets, next expiry and
  auto budget; it reports both BYO and platform-funded spend, so never present usage as
  BYO-funded only.

## Work shape

Choose the smallest surface that answers the question; do not walk the whole tool list.

- **One fact, one page or one query** → one tool call. Name the call, report the result, stop.
- **A whole question about one site** → `get_workspace` with `view=insights`, then drill only with
  the chosen insight's `suggestedAction`.
- **One page's full evidence** → `get_page` with `view=evidence` (the default pack) or
  `view=context` for a browser-extension capture (`ctx_` id).
  **Several pages of one site** → `get_workspace` with `view=opportunities`, then
  `get_page` `view=evidence` for the pages you keep.
- **What the page actually serves** → `inspect_url` with `view=body` and `url` (optional
  `siteId`, `maxChars`, `includeJsonLd`): one server-side fetch returns length-capped body
  text and whitelisted JSON-LD fields. Do not substitute a manual curl or WebFetch; truncated
  text is a bounded window, not the whole page, and an absent field is `na`, not zero.
- **Content Health and the refresh loop** → inventory existing and generated pages, read
  per-page evidence (GSC/decay/gap/cannibalization/structure/index/audit/GEO/crawler/offer/
  author/title-intent), choose refresh, expand, merge or a confirmed new page, then brief
  with protected fields/sections → draft or platform generate → deterministic checks/claim/
  fact/originality/14 draft checks → human approval → CMS/GitHub PR/export or, on a no-CMS
  site, the approval-armed live probe → T+1/7/14 index watch → T+28/56 outcome. Every issue
  carries `evidenceRef`, what, why and `suggestedAction`; missing data is `na`/not
  evaluated, never zero or fabricated. Free sites get baseline/manual refresh only; paid
  sites run daily inside the per-site auto budget (60% of monthly credits divided by active
  sites); low-confidence findings never auto-task; 30-day cooldown per page. MCP is read-only
  for Content Health (runs, refresh and GEO plan are console/HTTP); read the `content-health`
  reference before acting.
- **GEO evidence** → `get_geo_ledger` for a window (optional `setId`); if no prompt set exists,
  create one with `manage_geo` `action=create_set` before sampling. Start a sample with
  `run_geo_sample` only after the free preview (`calls`, `estimatedCostUsd`,
  `estimatedCostBasis`) is accepted; runs are capped at 120 calls, omitted fields inherit
  the set's saved defaults, and `profile=economy|balanced|thorough` trades cost for model
  tier while every answer records its actual model. `models` can pin a curated model per
  engine; a rejected pin fails that engine rather than switching silently. `country` localizes
  web search on ChatGPT/Claude/Perplexity; Gemini uses the vendor default region. BYO
  DataForSEO key costs 0 credits; platform credits cost vendor cost × 500 and respect
  `maxCostUsd`/`maxCredits`/`usePlatformCredits`. When a rate needs a source,
  `get_geo_ledger` `view=answers` returns the raw answer and the URLs it annotated, and
  `view=citing` (`url` or `domain`) returns every answer in the same window and set that
  cited that page, with prompt, engine, model and the matched URLs. `view=prompt_sources`
  groups the same window by prompt and lists the top third-party pages/domains the answers
  cited (with distinct totals before the slice), which is the placement worklist when a
  prompt has samples but no site citation. Citations are the URLs the answer annotated, not
  retrieval candidates; rates are per answer, not a visibility score.
- **Resuming a site** → `get_site` with `view=handoff` (default 7 days): the latest worklog
  note, fix Re-checks, audit/GEO runs and their evidence refs. If it reports artifacts without
  a note, read them before changing anything. When your round ends, write a `manage_site`
  `action=worklog` entry with evidence. Handoff is account+site scoped: a rotated or deleted
  key does not erase it, only the account or site leaving does.
- **Keyword research → page decision** → estimate with `get_research` `view=estimate`
  (same args as the run; `tool=keywords|metrics|serp`; cost range, not a single point), run
  `run_research` `tool=keywords` with `match` and the quality filters (including
  `minRelevance`, default 45), then `get_research` `view=workbench` to map each keyword to
  improve existing / create page / monitor / consolidate, with the page and GSC position;
  without GSC it returns `coldStart` rows ranked by volume × KD × intent. Filter rows with
  `view=report` (minVolume/maxKd/intent/include/exclude/seed) or export `format=csv`; compare
  two runs with `view=compare`. `confirm:true` does not need a hand-written
  idempotencyKey — the preview returns one. Paid runs use a BYO DataForSEO key (0 credits) or
  platform credits (vendor cost × 500); preview the funding mode first.
- **Competitor → content plan** → `get_competitor` `view=opportunities` first (topic clusters,
  priority, readiness blockers, coverage/demand/brand fit verdict+tone+reasons/differentiation,
  nextAction; skip or re-angle off_brand clusters instead of piling up keywords), then
  `view=discovery` (keyword compare + stored research SERP),
  `manage_competitor` `action=add_target`, `action=analyze_gaps` /
  `view=articles`; use `action=consensus` and `action=score_draft` for coverage evidence, then
  `manage_content` `action=propose` (pass the competitor `sourceRef`), `action=brief` and
  `action=draft`; check the draft with `get_page` `view=content_check`. The lifecycle then
  runs through `manage_task` (`taskId=proposal:<id>` or `content:<id>`) — only after the
  human decides.
- **Task and Now lifecycle** → one write entry: `manage_task` with a `taskId` in
  `<source>:<id>` form or a Now attention item id (`insight:*`, `opportunity:*`,
  `audit:<ruleId>:<pageUrl>`, with siteId). `start` converts a Now item into its task;
  `done/snooze/dismiss/reopen/verify` triage attention items directly. Actions:
  `approve|reject|mark_applied|mark_published|apply|verify|run|retry|cancel|dismiss|resolve|revert|reopen|recheck|start|done|snooze|measure`.
  Creation stays on the domain tools where useful (`manage_audit` `action=propose`,
  `manage_content` `action=propose|queue_tasks|queue_link_tasks`, `manage_competitor`
  `action=create_action`); do not look for a separate approve, apply, run or verify tool.
  Content work orders (consolidate/monitor) and link tasks are Task sources; `get_tasks`
  requires `view=list` (or `view=detail` with taskId). Approval, batch approval and publication
  remain human decisions.
- **Several sites** → `get_workspace` with `view=opportunities` and 1-10 `siteIds`; do not loop
  `get_workspace` `view=insights` once per site.
- **Beyond the tools** (hundreds of URLs, scheduled work) → use the REST API described by
  `/openapi.json` with bounded concurrency, a checkpoint file and one stable output file.
  Do not burn context looping tool calls. Content Health runs/refresh and GEO plans are
  console/HTTP actions, not MCP tools.

## Task routing

Load the matching reference before the first task-specific call; do not load all
12. In MCP, read one with `resources/read` on
`visdenda://skills/visdenda-agent/references/<slug>.md`, or call `get_agent_skill` with
`{"reference":"<slug>"}` when the client only exposes tools. The web links below
work in a browser.

| Task | Read this reference first | First call |
| --- | --- | --- |
| New site, or one with no history yet | [Triage a site before touching anything](references/triage.md) | `get_workspace` (`view=sites`), then `get_workspace` (`view=insights`) |
| Traffic moved, or the user asks why | [Search performance and opportunity analysis](references/gsc-performance.md) | `get_gsc` (`view=weekly_report`) or `get_workspace` (`view=insights`) |
| What to fix first | [Prioritize, report and hand back](references/prioritization-and-reporting.md) | `get_workspace` (`view=opportunities`) |
| Audit details, findings, or a fix to verify | [Technical audit: from finding to verified fix](references/technical-audit.md) | `get_audit` (`view=findings`) |
| Internal links or topic clusters | [Internal links and topic clusters](references/internal-links.md) | `get_page` (`view=links`) |
| Which pages to refresh or expand, and how the refresh loop works | [Content Health and the refresh loop](references/content-health.md) | `get_site` (`view=content_health`), `get_site` (`view=content_gap`), then `get_page` (`view=content_health`) |
| Draft, refresh, generate or plan content | [Plan, brief, draft and check content](references/content-production.md) | `get_site` (`view=profile`), then `get_page` (`view=content`) |
| A fix must be applied through a CMS, or the user asks what can be edited | [Platform-aware fixes and CMS write paths](references/cms-platforms.md) | `get_site` (`view=cms`) |
| A page is not indexed | [Indexing and crawler gaps](references/indexing-and-crawl.md) | `get_page` (`view=report`) |
| AI assistants, robots, llms.txt or GEO citations | [AI search: crawlers, referrals, GEO citations and content signals](references/ai-search.md) | `get_site` (`view=ai`), `get_site` (`view=crawler_gaps`) or `get_geo_ledger` |
| Competitor gap or SERP question | [Competitors and SERP research](references/competitors-and-serp.md) | `get_site` (`view=profile`), then `get_competitor` (`view=opportunities`) |
| Field meanings, `na`, contracts, credits or quotas | [Data contracts: freshness, missing data and quotas](references/data-contracts.md) | `get_page` (`view=report`) |

## Budget

- Prefer bundled reads over per-dimension calls: `get_workspace` (`view=insights`),
  `get_workspace` (`view=opportunities`), `get_page` (`view=evidence`),
  `get_site` (`view=status`), `get_gsc` (`view=weekly_report`),
  `get_page` (`view=report`), `get_keywords` (the tracked set before enrichment),
  `get_site` (`view=content_health`), `get_page` (`view=content_health`).
- Read wide once, then filter locally: don't fan out the same view in parallel or loop
  site by site / page by page. Pass 1-10 `siteIds` to `get_workspace`
  (`view=opportunities`), a larger `limit` before paging, and `pages` (up to 10) to
  `get_gsc` (`view=query_coverage`) instead of looping `page`.
- `get_research` `view=serp` is zero-cost: read the stored snapshot before buying a fresh
  `run_research` `tool=serp`. A stored row is a dated measurement, not a live rank.
- Never fan out the same view; one network call per question unless the first is
  inconclusive; stop when the question is answered.
- Reads, receipts, outcome settlement, index watch and rechecks cost 0 credits. Metered work:
  audits after the site's first 1,000 pages (1 credit/10 successful pages), competitor
  sampling (2 credits/10 successful pages), JS rendering 2×, and paid research/GEO/content
  generation/image/market enrichment (BYO key 0 credits or platform credits at vendor cost
  × 500). Check `get_workspace` `view=usage` and preview every paid call before confirming;
  never let a plan or preview exceed the user's stated cap (`maxCostUsd`, `maxCredits`).
- GSC live reads share one daily cap; when it runs out, use archived data or mark the type not
  evaluated. `get_gsc` `view=queries`/`pages` return a window, not the whole table: filter
  first, page with `offset`, and read `matched`/`hasMore`/`coverage`; `view=export` writes the
  filtered window to a 7-day URL instead of putting thousands of rows in context.
- `get_research` `view=workbench` is one GSC matrix read for the whole keyword report; do not
  call it once per keyword. Filter the report (`minVolume`/`maxKd`/`intent`/`seed`) before
  paging, and use `format=csv` when the caller needs the full document rather than context rows.
- `get_gsc` `view=quick_wins` is zero-cost (position 5-20); use it before buying SERP data
  for the same queries.
- `get_workspace` `view=opportunities` pages the same ranking with `offset`; `total`/`hasMore`
  say whether the first page is the whole backlog.
- After two failed reads of the same source, report the gap instead of retrying: name the source
  and what was not evaluated.
- Hand a human the `consoleUrl` (the console workspace for this result) or the `artifactUrl`
  (a 30-day read-only page with the same summary and evidence) instead of re-describing the result.

## Verify loop

1. `get_audit` with `view=findings` (or `view=finding`) → take the `findingStateId`.
2. `inspect_url` with `view=findings`, `siteId` and `diff:true` → read-only pre-check; diffs against the last run.
   For a body or JSON-LD claim, `inspect_url` `view=body` (`url`, optional `maxChars`/
   `includeJsonLd`) reads what the server fetched instead of a manual page grab; truncation and
   absent fields are reported, not filled in.
3. `manage_audit` with `action=verify` and that id → commits the rule Re-check; a pass proves the
   rule now passes. Add
   `expect` (1–5 fields: `title`, `meta_description`, `canonical`, `h1`, `meta_robots`) to have
   the console read those fields from the same live fetch; `implementationVerified` reports
   whether every declared value matched. A field match is not a ranking result. This action
   only takes `findingStateId`; Re-check an applied fix Task with `manage_task`
   `action=verify` and `taskId=proposal:<id>`.
4. `get_audit` with `view=compare` → when the change is broad or spans pages/templates.
5. Outcome → read the outcome window: 28-day baseline vs 14 days from the change day +3 (after GSC
   settles), with control pages when available. The `effect-verify` endpoint returns the
   month-vs-prior-month outcome read and no-conclusion when either month has no rows.
6. `manage_site` with `action=worklog` → append what changed and cite the run/finding/page
   evidence, so the next round can read it with `get_site` (`view=worklog`) instead of
   re-deriving it. Set the lifecycle honestly: `state=committed` + `commit` for a repo change,
   `state=deployed` + `deployedAt` once it is live, `state=verified` only after a live Re-check;
   add `affectedUrls` so the next round can re-check directly. Omitted lifecycle means unknown,
   not deployed. For a CMS write, also cite the CMS receipt: `get_workspace` (`view=receipts`,
   `receiptId` for one detail) returns applied fields, live state, regression watch and
   share status — proof of the write, not a ranking result. The console Receipts page shows
   the same publish/verify/measure receipts.

A code change does not resolve an insight: fix → Re-check with the action's `verifyWith` →
worklog (`outcome: "passed"`, `state: "verified"`, `affectedUrls`) → re-read `get_workspace`
`view=insights`. If it still fires, reopen it and check whether the deploy is live and the
window moved; a commit hash is not production evidence. When the insight sources report
`stale`/`na` or the latest run failed, run an audit before drawing technical conclusions —
a failed run is not a clean site.

A rule pass is not a traffic or ranking result; never present it as one.

A null `findingStateId` means no open state, so there is nothing to verify; report the finding
closed instead of re-running the check.

A full audit is a job, not a read loop. `manage_audit` `action=run` returns `runId`; when it is queued, the
same response also carries `queuePosition` and `queueEtaSeconds`. Poll `get_audit` with
`view=job` (`siteId` + `runId`) for status, progress, queue position/ETA, terminal counts and
`reportUrl`. Do not start a second run to check the first.

## Example

"What should I fix first on example.com?"

1. `get_workspace` `view=insights` → take one `declining_page` insight; read its `evidence`,
   window and `impact` first.
2. `get_page` `view=report` → search, audit, index and AI-fetch facts behind it.
3. If the cause is on the page, `inspect_url` `view=body` with its `url` → the served body and
   whitelisted JSON-LD from the server's fetch, not a copy-pasted page source.
4. Before naming a cause, rule out seasonality, tracking changes and recent page changes;
   never attribute a decline to a Search update without evidence.
5. Report observation → inference → recommendation → verification.

## Task loop

- `manage_audit` `action=propose` — when a change needs a human decision, write a pending
  fix Task (id prefix `proposal:<id>`) with a title, summary, rationale and 1–20 changes. It
  needs `audits:write` and never edits the site.
- `manage_task` is the only write entry for a task's lifecycle: pass `taskId`
  (`proposal:<id>`, `content:<id>`, etc.) and an action from the task's `actions[]`
  (`approve|reject|mark_applied|mark_published|apply|verify|run|retry|cancel|dismiss|resolve|revert|reopen|recheck|start|done|snooze|measure`).
  Every write previews until `confirm:true` with a unique idempotency key (8-128 chars).
  Approval authorizes the change, not execution. **Human approval boundary**: do not call
  `manage_task` with approve/batch_approve/mark_applied/mark_published/apply or any publish
  action on your own unless the human explicitly instructed that decision; otherwise leave
  the item pending and tell the human what to decide. When the human decides, carry it out
  with the matching action.
- `manage_task` `action=apply` on a fix Task is a CMS write and needs the site's agent-apply
  switch, which is off by default; check `get_site` `view=cms` first. When it is off, apply
  fails — leave the change as a pending Task (or `action=mark_applied` after a human executes it)
  instead of retrying. On a self-built / no-CMS site, approval arms the live probe described
  in Content production; manual `action=mark_published`/`verify` remain fallbacks.
- `get_tasks` (`view=list` is required; `filter=needs_you` for pending decisions,
  `filter=history` for decided ones; `view=detail` for the task evidence and note) — read the
  decision, including any rejection note, before proposing again. Expired Tasks say expired;
  an identical pending Task is deduplicated. The row's `actions[]` is exactly what
  `manage_task` accepts. Content work orders and link tasks are listed here too.

## Content production

Writing, refreshing, generating or planning content has its own playbook: read
[content-production](references/content-production.md) and
[content-health](references/content-health.md) before the first content proposal. In short:
`get_site` `view=profile` is the only profile path (unified business and writing context;
`state=missing` never blocks reads; synthesize with `action=profile_synthesize` — first
synthesis is free once site page content exists (or after the first completed audit), manual regeneration needs `confirm:true`
plus configured credits; apply/dismiss pending suggestions with `action=profile_suggestion`;
`view=profile_suggest` samples deterministic writing metrics from ≤4 own pages without an
LLM). Content Health reads (`view=content_health`, `view=content_gap`,
`get_page` `view=content_health`) show evidence-backed refresh priorities; runs and refresh
confirmation are console/HTTP. `get_page` `view=content` returns the content proposal,
latest brief and draft; `get_page` `view=content_check` returns the deterministic draft
gate; `get_site` `view=content_plan` projects the month; `get_page` `view=content_outcome`
reads T+28/56 machine windows. The brief does not embed the style profile: the profile guides
the agent writing the body, while brief acceptance stays deterministic.

Content lifecycle: creating a content proposal claims its source, so read `get_workspace`
`view=content` (every accessible site, or one with `siteId`), `get_site` `view=content_health`
and `lifecycle.doNotRepropose` before proposing and never re-propose a claimed or closed
intent — for a cannibalization query that means no new work item while its Task is
`observing` or `closed`. The agent proposes, briefs, drafts and generates with
`manage_content`; approval and publication are human decisions, and lifecycle actions
(approve, reject, apply, mark_published, verify, recheck, reopen, measure) run through
`manage_task` (`taskId=proposal:<id>` or `content:<id>`) only when the human has decided.
`action=propose` accepts kind fix, new_page or refresh; `action=brief` generates a brief
with `confirm:true`; `action=draft` appends a checked draft; `action=generate` runs
platform Workers AI generation (credits reserved, settled on actual usage and refunded on
failure); `action=batch_approve` validates and approves up to 50 proposals item by item and
is a human decision. Drafts pass claim/fact/originality gates plus the 14 draft checks.
`apply` publishes an approved content Task to the CMS connection (mode draft|live;
connection agent-apply switch required); `measure` settles the T+28/T+56 Outcome windows;
`reopen` opens the next cycle from closed or verified; `recheck` reworks the same cycle.
Publish is not verified: `implementation` comes from a machine Re-check, and the T+28/T+56
Outcome is a machine fact — report its stage, dueAt and dataThrough, never claim success.
When `measure=query_landing`, report the query, qualifying pages baseline→window,
leader/non-leader share, reduction and reason from the `cannibalization` block; never
recompute the verdict from page impressions and never call partial/captured success
yourself. `insufficient` means no data or unpaid access, not failure.

If the human says a fix already shipped outside a Task, ask them to record it in the console
(or dismiss the source) instead of proposing again. For a self-built / no-CMS site, approving
the content Task after the draft gate passes arms a server-side live probe: once the deployed
page matches (title with brand-suffix tolerance, canonical, and the refresh draft marker),
the server records `published` and `verified` automatically, starts the T+1/7/14 index watch
and runs the independent verify. Do not ask the human to confirm deployment/HTML or call
mark_published or `verify` proactively; read `liveProbe` in the task detail and act only if
it reports attention (stale approval → re-approve; mismatch → check deploy/content and verify
manually; expired). Manual mark_published or `verify` remain fallback.

To rework a verified content Task within the same cycle, use `manage_task`
`action=recheck` (`taskId=content:<id>`; preview, then `confirm:true` + idempotency key)
instead of re-proposing the same slug or reopening: it returns to draft in the same cycle and
reruns the draft checks on the latest draft while the original `publishedAt`, index watch
and outcome windows stay unchanged; then approve → apply/mark_published → verify the same
task (only when the human has decided). To settle the outcome windows use `manage_task`
`action=measure`; to start a supplementary next cycle from verified or closed use
`manage_task` `action=reopen` (cycle+1 on the same Task).

## Images, code export and delivery

- Images: `manage_content` `action=image_generate` (siteId + kind; optional proposalId/prompt/
  model/aspectRatio/chartData) previews the credit estimate without confirm, then generates with
  `confirm:true` + idempotency key; real/existing assets are reused without charge, charts
  require real `chartData`, screenshots are refused rather than fabricated. `action=image_regenerate`
  takes `imageId` and keeps the image's kind/proposal binding. Read them with `get_page`
  `view=content_assets`; read credits/safety/status from the image row.
- Code export: `manage_content` `action=export_code` (siteId, proposalId, optional
  `existingFile {path?, content}` for refresh) runs the same approval/stale/draft/gate checks
  as GitHub PR delivery and returns deterministic files, validation, bundle and artifact with
  `published:false`; it does not push or open a PR. Use `manage_site` `action=delivery_defaults`
  to set autoDeliveryOnApproval/defaultDeliveryChannel/defaultPublishMode, and
  `manage_content` `action=deliver` (siteId, proposalId, optional channel/mode) to deliver one
  approved proposal through the site default or explicit `cms|github_pr`; CMS delivery honors
  the connection's agent-apply switch and records a delivery attempt. `action=batch_deliver`
  queues up to 25 proposals with per-item results; poll `get_site` `view=content_delivery`
  (defaults + 7/14/28/30-day health + recent jobs) and inspect one proposal with `get_page`
  `view=delivery_attempts`. Site-level outcome reads are `get_site` `view=content_measurement`
  and `view=content_quality_feedback`. Never approve/publish on the agent's own initiative.

## Sharing and receipts

- Read proofs with `get_workspace` `view=receipts` (one with `receiptId`).
- Sharing links (audit report links, receipt shares, GSC interactive links) are created and
  revoked from the console (Runs report header / Receipts) or the REST API (`/docs/api`);
  sharing is not exposed as an MCP tool. Do not promise hidden white-label or
  client-delivery workflows: they are not on the console or MCP surface.
- The console Receipts page lists publish/verify/measure proofs; receipts are proof of a
  write or measurement, not a ranking or traffic outcome.

## References

- [Triage a site before touching anything](https://visdenda.com/skills/visdenda-agent/references/triage.md) — Pick the one question that matters, read the judgment layer, then drill.
- [Search performance and opportunity analysis](https://visdenda.com/skills/visdenda-agent/references/gsc-performance.md) — Windows, declines, CTR gaps and cannibalization without inventing causality.
- [Technical audit: from finding to verified fix](https://visdenda.com/skills/visdenda-agent/references/technical-audit.md) — Explain the finding, fix the page, re-check the rule, then decide what else changes.
- [Internal links and topic clusters](https://visdenda.com/skills/visdenda-agent/references/internal-links.md) — Read the crawl snapshot, fix reachability and anchors, then re-run the audit.
- [Content Health and the refresh loop](https://visdenda.com/skills/visdenda-agent/references/content-health.md) — Read Content Health evidence, pick refresh, expand or merge, and run the approval-gated refresh loop without inventing scores or data.
- [Plan, brief, draft and check content](https://visdenda.com/skills/visdenda-agent/references/content-production.md) — Read Content Health and the unified profile, confirm coverage, then brief → draft/generate → check with deterministic gates and a human approval gate.
- [Platform-aware fixes and CMS write paths](https://visdenda.com/skills/visdenda-agent/references/cms-platforms.md) — Read the write path before proposing; only ship fields the platform can write.
- [Indexing and crawler gaps](https://visdenda.com/skills/visdenda-agent/references/indexing-and-crawl.md) — Unknown is not missing; a blocked or 404 path is a concrete task.
- [AI search: crawlers, referrals, GEO citations and content signals](https://visdenda.com/skills/visdenda-agent/references/ai-search.md) — Read what AI bots actually did and which fixed prompts cite the site; do not treat an empty sample as absence.
- [Competitors and SERP research](https://visdenda.com/skills/visdenda-agent/references/competitors-and-serp.md) — Rank competitor topic clusters by demand, coverage and brand fit (direction + writing tone); turn the winners into content proposals or work orders, not copycat pages.
- [Prioritize, report and hand back](https://visdenda.com/skills/visdenda-agent/references/prioritization-and-reporting.md) — Use server-side ranks and evidence; separate observation, inference and recommendation.
- [Data contracts: freshness, missing data and quotas](https://visdenda.com/skills/visdenda-agent/references/data-contracts.md) — What each source can and cannot prove; how to avoid turning absence into zero.

## Non-negotiables

- Fails before passes; attach `evidenceKey` (audit) or the insight `id` and `evidence`.
- `na`, empty and `notEvaluated` are results, not zeros. Name the unavailable source. Content
  Health issues carry `evidenceRef`, what, why and `suggestedAction`; never fabricate a
  score, volume, ranking or citation.
- Human approval boundary: propose, brief, draft, generate and prepare, but do not approve,
  batch-approve, apply or publish on your own unless the human explicitly instructs you to
  carry out that decision. A human confirmation of deployment is not required on a no-CMS
  site once the live probe is armed.
- A `positionDelta` on a row with `confidence=low` (fewer than 20 impressions in either
  window) is noise; never report it as a ranking change. Use `view=query_coverage` to tell a
  landing-page transition from a position move.
- `inspect_url` `view=facts` counts headings from the DOM (`extraction: "dom"`) and returns
  `warnings` when raw HTML contains heading-like markup outside the DOM (sample attributes,
  comments, scripts, templates). Do not recount headings with a regex or report the raw
  occurrence count as the heading count.
- Worklog lifecycle is evidence: `committed` is not deployed, and `verified` requires a live
  Re-check. A worklog entry never overrides the current insight or finding state.
- A `view=body` result is a bounded read: report `maxChars` truncation and missing JSON-LD
  fields rather than filling them in or inventing fields the tool did not return.
- Use the server's ranking; if you re-rank, state the formula and inputs.
- Writes need confirmation, a unique idempotency key (8-128 chars), and the smallest scope.
- Respect 429 and `Retry-After`; failed reads do not count against the quota.
- Do not advertise hidden white-label or bulk-client delivery surfaces; plans are Free and
  Starter and credits are a unified wallet.
