# Competitors and SERP research

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Rank competitor topic clusters by demand, coverage and brand fit (direction + writing tone); turn the winners into content proposals or work orders, not copycat pages.

## Start from the parent site, then drill into a competitor

Load the skill once with `get_agent_skill` if you have not already. Competitor sites
hang off a parent owned site; a key can only read sites granted to it. For `get_competitor`
`view=brief`, pass your own parent site id. For `view=changes`, `view=feed` and
`view=gaps`, pass either a competitor site id (one target) or your own site id (all visible
competitors under it, optionally narrowed with `competitorDomain`). If the key cannot see a
target, say so; never substitute a different domain.

- `get_competitor` `view=opportunities` — topic clusters ranked by priority (0–100) from
  coverage, demand evidence, brand fit (deterministic direction + writing-tone rules from the
  site profile), differentiation and effort. Read this before picking single pages:
  `fit.verdict` (aligned / review / off_brand / unknown), `fit.matched`, `fit.tone` and
  `fit.reasons` explain brand alignment; off-brand clusters are down-ranked, not hidden, so
  do not turn them into briefs or pages without a brand-fit reason. `coverageState` says
  whether the topic is absent, thin, partial, a near-duplicate or already owned; `nextAction`
  says create_brief, refresh, consolidate or watch. `readiness.blockers` names missing baseline/profile/demand inputs; items missing both
  coverage and demand are `scored=false` and must not be presented as 0-priority. A missing
  GSC/keyword/SERP row is reported as unverified and keeps a baseline, not zero.
  - If `readiness.blockers` includes the site profile, read `get_site` `view=profile`
    (the only profile path: state/fields/pendingSuggestion/synthesis) and synthesize or
    complete it before treating fit as a ranking input: `manage_site`
    `action=profile_synthesize` (first synthesis is free once site page content exists (or after the first completed audit);
    manual regeneration needs `confirm:true` + configured credits), `action=profile`
    merge-patch (human-locked fields rejected), or `action=profile_suggestion` to
    apply/dismiss a pending suggestion; needs `sites:write` and previews until confirm +
    idempotency key. Fit unknown reweights the priority (demand 45%, gap 35%,
    differentiation 20%) and is not zero fit. If the connection lacks `sites:write`, tell
    the human to reconnect with the Sites Act scope or issue a key that has it.
  - Before picking a cluster, cross-check `get_research` `view=workbench` (`siteId`,
    `window=28`) for terms with search volume but no own ranking page: that demand never
    appears here as an opportunity, so a GSC-only cluster is not the whole demand picture.
    Competitor publishing pace is not demand; a busy competitor says nothing about search
    volume.
- `get_competitor` `view=brief` — deterministic 30-day brief: new page counts, coverage,
  themes, top gaps and publishing pace. Use it for pace and recent changes, then
  `view=opportunities` for the decision.
- `get_competitor` `view=feed` — dated detected pages with covered/partial/gap matching
  against your latest audit signatures, plus excerpts and triage.
- `get_competitor` `view=changes` — new/removed/lastmod/content changes in a day window.
- `get_competitor` `view=gaps` — page-level near-duplicate gaps, most related first. This is
  not a demand ranking; use `view=opportunities` for "what should we write next".
- `get_competitor` `view=rank` and `view=discovery` — the latest keyword compare plus the
  site's stored research SERP snapshots: positions per keyword, candidate domains
  (each candidate's `sources`/`sampleUrls` say which evidence it came from), and capped
  stored SERP evidence (top URLs, PAA questions, features). `view=discovery` works from
  `run_research` `tool=serp` snapshots even before any tracked keyword or compare run.

## Full closed loop: observe → measure → attribute → act → verify → account

1. **Observe**: `get_competitor` `view=opportunities` first, then `view=brief` and
   `view=feed` (and `view=changes` if you need the dated event list). If the feed is empty
   because no signatures exist, say the baseline is missing rather than claiming there are no
   gaps. If `coverageState=unknown`, say the own baseline is not ready; do not call it absent.
2. **Measure SERP**: run `run_research` `tool=serp` for the queries you care about (paid,
   real destination URLs). Competitor rank comparison (`view=rank`) is captured by a
   competitor rank check in the console or REST API; MCP reads existing runs only. Paid
   calls use a connected BYO DataForSEO key (0 credits) or platform credits at vendor cost
   × 500; before any paid call, `get_research` `view=estimate` reports the cost range and
   funding mode, then wait for confirmation and reuse cached results. Then read
   `get_competitor` `view=rank` and `view=discovery`; discovery also reads stored research
   SERP snapshots, so a new site can find candidates before it has tracked keywords.
   Promote a candidate with `manage_competitor` `action=add_target`
   (`siteId` + bare `domain`; preview, then confirm:true + idempotencyKey), or add several
   discovered candidates at once with `action=discover_add` (same preview/confirm contract;
   `siteId` can be the site id, bare domain or site name; capped by the per-site limit).
3. **Attribute gaps**: read `get_competitor` `view=opportunities` (cluster score, coverage,
   demand, brand fit verdict/tone/reasons and why) and the rank rows' SERP evidence. A new
   competitor page is an observation, not an inference; map it to a query, intent and funnel
   stage you already serve or want to serve, and check that the topic fits your brand direction
   and writing rules rather than piling up keywords. Decide whether it is a missing page, a
   weaker page or a different format; off-brand pages are "say so", not a work item.
   `view=gaps` only answers "is there a near-duplicate own page"; it is not a demand ranking.
   Use `get_page` `view=report` / `get_gsc` `view=queries` on the
   affected own page, and `get_competitor` `view=article` for a cached analysis or
   `view=articles` to list analyzed competitor pages (core keyword, angle, word count). For a
   page that matters, `manage_competitor` `action=analyze_article` fetches and indexes it;
   `action=analyze_gaps` batch-analyzes up to 5 uncovered pages. When you already hold a
   competitor article's markdown (or a URL outside the sitemap), `action=add_article` writes
   the ledger row + content artifact and queues the same analysis job without fetching;
   poll it with `get_competitor` `view=job`. `action=consensus` and
   `action=score_draft` work from that cached evidence and never buy SERP data. If the
   competitor page is thin or off-strategy, say so instead of manufacturing a work item.
4. **Create work**: `manage_competitor` `action=create_action` with explicit
   `siteId` (owned parent), `competitorSiteId`, `competitorUrl`, optional `ownUrl`,
   `actionType` and `keywordIds`. The brief is built deterministically from observed evidence;
   do not pass generated fix prose. For a page you will write, use `manage_content`
   `action=propose` (`kind=fix|new_page|refresh`; targetSlug/title/outline/targetQueries;
   optional sourceRef), then `action=brief`; draft with `action=draft` or generate with
   `action=generate`; check the draft with `get_page` `view=content_check`. A refresh
   candidate may also come from Content Health (`get_site` `view=content_health` or
   `view=content_gap`; read-only through MCP). The lifecycle runs through `manage_task` as a
   human decision: approval and publication belong to the human; the agent proposes, briefs,
   drafts and prepares. CMS writes for audit findings go through `manage_task` `action=apply`
   and `action=verify` — they are a different loop.
5. **Verify**: `manage_task` `action=verify` (`taskId=competitor:<id>`, with optional
   `ownUrl`/`executionRef`/`verificationNote`) re-runs the deterministic coverage
   check for a task. It reports covered/partial/gap, and target_missing or fetch_failed as
   explicit failures — never treat those as success. `get_tasks` (`view=list`) with
   `source=competitor_action` lists the queue (with `limit`) and `view=detail` accepts a
   `taskId` for one detail; use it for status, priority,
   acceptance criteria and verification history. Task lifecycle writes are on `manage_task`
   (`run`/`dismiss`/`verify`); creation stays on `manage_competitor` `action=create_action`;
   the read view does not change state.
6. **Account for it**: `get_workspace` `view=events` records the loop (what ran, what changed),
   and `get_workspace` `view=receipts` (console Receipts page) holds the CMS/verification
   receipt proof when a fix was applied. Report what you observed, the decision and its
   evidence, and the cost/credits spent (BYO key or platform credits shown by the tool).
   Verification is the only proof that a gap closed; a SERP snapshot is a measurement with a
   date, not a rank tracker.

## Paid research boundary

`get_research` `view=estimate` first, then `run_research` `tool=keywords`,
`tool=metrics` or `tool=serp`. Paid calls use a connected BYO DataForSEO key (0 credits,
fair-use limits) or platform credits at vendor cost × 500; the preview reports the funding
mode and `maxCredits`/`usePlatformCredits` can cap the spend. Before any paid SERP call,
read the latest stored snapshot with `get_research` `view=serp` (zero vendor cost); buy
only when it is missing or too old. The estimate returns a cost range (vendor task fee
floor, limit ceiling), not a single point. Pass `siteId` for
`keywords`/`serp` when the credential is site-scoped; an account-level key with one verified
site defaults to it. Every run returns a `reportId` and row-level text; `confirm:true` runs
without a hand-written idempotencyKey (the preview returns one). Filter report rows with
`get_research` `view=report` (minVolume/maxKd/intent/include/exclude/seed) or export
`format=csv`; compare two runs with `view=compare`. For the decision itself, use
`get_research` `view=workbench`: it joins the keyword report with GSC query×page rows and
returns the page, position, action and deterministic score per keyword (needs `audit:read`).
Without GSC it returns `coldStart: true` rows ranked by volume × KD × intent (create_page /
monitor), not an empty answer. SERP rows carry the real destination URL and domain, not the
Google redirect (old snapshots are resolved on read; `urlUnresolved` marks a failed decode).
Show the estimate and wait for confirmation; a snapshot is not a rank tracker.
`get_competitor` `view=topics` clusters analyzed articles by shared keywords and
`get_competitor` `view=inspirations` lists saved articles (with `limit`/`offset`/`status`);
saving inspiration is not publishing.

## Report

- What changed and when, with the competitor page URL and which own page/query it affects.
- Whether the owned site has a gap and the smallest page change that closes it.
- What the compare run and stored SERP evidence showed, with the run date.
- Verification result and receipt/event (CMS receipt, Verification receipt, Outcome) read from
  `get_workspace` `view=receipts` (console Receipts page), or the explicit next action if none ran.
- Cost/credits spent and whether it was BYO-key or platform credits, if any.
