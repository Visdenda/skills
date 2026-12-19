# Content Health and the refresh loop

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Read Content Health evidence, pick refresh, expand or merge, and run the approval-gated refresh loop without inventing scores or data.

## What Content Health is

Content Health is the persistent inventory of a site's existing and generated pages with
evidence-backed issues and next actions. It is a snapshot, not a black-box SEO score:

- `get_site` `view=content_health` — latest snapshot overview, top priority queue, data
  availability (`na` with reasons when a source is missing), `geoSummary` (observed
  sampling counts and window, not causal), auto budget/cadence state and the last run.
  Returns `na` when no snapshot exists; that is not "no issues".
- `get_site` `view=content_gap` — pages with content-gap issues from the latest snapshot
  (optional `limit` 1-50), with evidence references. Empty means no gap issue in that
  snapshot, not that demand was measured.
- `get_page` `view=content_health` — one URL's issues, evidence, `geoDiagnostics`,
  `recommendation` (action, rationale, refreshPossible, blockedReason) and optimization
  or outcome history.

Every issue carries `evidenceRef`, what is wrong, why it matters and a suggested action.
Missing data is `na` / not evaluated; never turn it into zero, a fabricated keyword volume,
a ranking or a visibility score.

## Runs and writes are console/HTTP

There is no MCP write or run action for Content Health. Snapshot runs, refresh
creation/confirmation and GEO sampling plans live on the console and the HTTP routes under
`/v1/seo/me/sites/:id/content-health` (run, pages, page, refresh, geo-plan, geo-sample,
digest, email preference). Do not invent an MCP action for them. Read the current snapshot
through the views above, then use the existing content tools for work the human confirmed.

A refresh started from Content Health creates a pending content proposal; it does not
publish. To turn a confirmed recommendation into a content proposal you own, use
`manage_content` `action=propose` with `kind=refresh` (or `kind=fix|new_page` when the
evidence supports that), then follow the `content-production` playbook for brief, draft,
checks and approval. Protected fields and sections stay untouched.

## Evidence behind the priority queue

Content Health joins GSC visibility and decay, content gap, cannibalization, page
structure and internal links, index status, audit findings, GEO diagnostics/sampling,
crawler behavior, offer/product page role, author and title/intent. When a source is
missing, read the availability list and name the missing source. Do not rank pages on a
source that was not evaluated.

- A gap or refresh recommendation is a starting point, not a mandate: verify the current
  page's query ownership with `get_gsc` `view=query_coverage` and `get_research`
  `view=workbench` before choosing a new page.
- A near-duplicate or split query is a merge/consolidation or internal-link candidate, not
  a new page.
- `geoDiagnostics` is deterministic SEO/GEO checking plus observed sampled answers; do not
  present it as a citation guarantee or a visibility score.

## Priority, automation and budgets

- Free sites get the baseline snapshot and manual refresh only: no automatic content
  tasks.
- Paid Starter sites run a daily scheduler inside the per-site auto budget: up to 60% of
  monthly credits divided by active sites. When credits run low the cadence stretches or
  pauses; it never silently overspends.
- Low-confidence findings never become automatic tasks. Each page has a 30-day cooldown
  before another automatic refresh cycle, so a low-signal page is not churned.
- Budget and cadence state come from `get_site` `view=content_health`; report the
  state the tool returned, not an assumed schedule.
- Content Health itself is a read; reads, receipts, index watches, rechecks and outcomes
  cost 0 credits. Refresh drafting/generation follows the normal content credits rules
  (fixed processing, platform generation reserve/settle/refund; BYO DataForSEO where
  applicable).

## The refresh loop

1. **Inventory** existing and generated pages from the latest snapshot.
2. **Read per-page evidence** through `get_page` `view=content_health`: issues,
   evidence refs, GSC/decay/gap/cannibalization/structure/index/audit/GEO/crawler/offer/
   author/title-intent. State which sources are `na`.
3. **Choose the action**: refresh an existing page, expand it, merge/consolidate, or
   propose a new page only when no page owns the intent and the outline does not repeat
   an existing page. Follow the priority queue and the recommendation's `blockedReason`.
4. **Brief with protected fields/sections**: keep the protected fields and sections
   intact, one primary change per refresh, record the baseline and hypothesis. Do not
   invent missing business context: read the unified profile first
   (`get_site` `view=profile`) and synthesize or suggest missing fields instead.
5. **Draft or generate**: write the body with `manage_content` `action=draft`, or use
   `action=generate` for platform Workers AI generation (credits reserved, settled and
   refunded on actual usage). External writing is also accepted through `action=draft`.
6. **Deterministic checks**: claim/fact/originality gates plus the 14 draft checks run
   on the draft; re-run with `get_page` `view=content_check` when a body is supplied.
   Duplicate, cannibalism, outline/question/citation coverage failures are stop signals,
   not something to override. `draftMissing=true` means there is no draft to check.
7. **Human approval**: approval and publication are human decisions. Do not approve,
   batch-approve or publish on your own unless the human explicitly instructs you to
   carry out that decision; otherwise leave the proposal pending for review.
8. **Publish or arm verification**: a CMS write uses `manage_task` `action=apply`
   (connection agent-apply switch required); a GitHub PR/export or other code path is
   delivered the same way. On a self-built / no-CMS site, approval after the draft passes
   arms the server-side live probe: once the deployed page matches, the server records
   `published` and `verified` automatically — do not ask for HTML confirmation or call
   `action=mark_published` / `verify` proactively. Manual `action=mark_published` and `verify` are
   fallbacks.
9. **Index watch**: after publication the index watch runs at T+1, T+7 and T+14; report
   the state the tool returns.
10. **Outcome**: T+28 and T+56 outcome windows are machine-measured
    (`get_page` `view=content_outcome`; settle with `manage_task` `action=measure`).
    `observing` and `insufficient` are not failures, and publication is not a ranking
    or traffic result. Use `recheck` to rework the same cycle and `reopen` for a
    supplementary cycle.

## Report

Lead with the issue and its evidence: page, issue, `evidenceRef`, what, why, suggested
action, confidence and window. Separate observation, inference and recommendation. Name
sources that could not be evaluated. If a source is `na`, report `na` and the reason.
Never claim a score, ranking, citation or traffic outcome the tools did not return.
