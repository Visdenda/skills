# Triage a site before touching anything

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Pick the one question that matters, read the judgment layer, then drill.

## Ask one question first

Do not start from a tool. Start from the user's question:

- "Why did traffic change?" → search performance and update timing.
- "What should I fix first?" → audit findings ranked by traffic.
- "Why is this page not indexed?" → index status and crawl evidence.
- "Are AI assistants using the site?" → AI crawler and GEO citation ledger data.
- "What content should we refresh or expand?" → Content Health snapshot and refresh queue.
- "What is the competitor doing?" → competitor changes and gaps.

If the request mixes questions, answer the highest-revenue one first and say what you deferred.

## Read the judgment layer

1. `get_workspace` with `view=sites` — find the site, see attention order and resolve a domain
   to its `siteId`. If the key owns no sites, `manage_site` `action=add` → `action=verify`
   (Google-bound sites skip manual verification) → `manage_audit` `action=run` first.
2. `get_workspace` with `view=insights` — the front door. It returns ranked, evidence-backed
   insights and, separately, the types it could not evaluate.
3. Pick at most one primary insight type to pursue. For each insight keep:
   - `target` (page or query),
   - `evidence` numbers and window,
   - `impact.atStake` and `impact.method`,
   - `suggestedAction.kind` / `verifyWith`.

## Insight lifecycle

Insights are recomputed on every read; they are not a task board and a code change does not
"resolve" one. Close an insight with evidence, in this order:

1. Fix or change the page, then verify with the action's `verifyWith` (`manage_audit`
   `action=verify`, a fresh index read, or the same GSC window).
2. Record `manage_site` `action=worklog` with `outcome: "passed"`, a lifecycle `state`
   (`committed` → `deployed` → `verified`) and `affectedUrls`.
3. Re-read the insight. Gone means resolved; the worklog entry is the evidence record.
4. Still there after a verified fix → reopen it: confirm the deploy is actually live, that the
   comparison window has moved, and that the evidence changed. A commit hash alone proves
   nothing about production.

## Stale or failed audit evidence

`get_workspace` `view=insights` reports `sources[]` with `status` `ok` / `stale` / `na` and a
reason. If the audit source is stale or `na`, do not draw technical conclusions from it:
read `get_site` `view=status`, run `manage_audit` `action=run`, and poll `get_audit`
`view=job`. A failed run is not a clean site, and findings from a run that started before
your change cannot verify that change.

## Business context

Read `get_site` with `view=profile` before ranking "revenue" pages. Unified Site Profile is
the only profile path; it carries `state` (missing/suggested/confirmed), `fields`
(source/locked/skipped), `pendingSuggestion` and `synthesis`. If the business model,
offers or key/revenue pages are missing, synthesize or complete the profile with
`manage_site` `action=profile_synthesize` (first synthesis is free once site page content exists (or after the first completed audit); manual regeneration needs `confirm:true` + configured credits) or
`action=profile` (`sites:write`; human-locked fields are rejected), and apply/dismiss a
pending suggestion with `action=profile_suggestion`. Treat unconfirmed fields as
suggestions until a human confirms them in the console; never treat an agent write as live
context or as a fact about revenue.

## Drill only where the insight points

- Audit fail → `get_workspace` with `view=opportunities` (ranked) or `get_audit` `view=findings`,
  then `view=finding`.
- GSC decline / CTR / cannibalization → `get_page` `view=report` or `get_gsc` `view=queries`
  (filter to the affected query/page before paging).
- Index gap → `get_page` `view=report`; use `inspect_url` `view=findings` with `diff:true` for a live canonical/robots check, and `inspect_url` `view=body` (`url`, optional `maxChars`/`includeJsonLd`) when the question is what the page actually serves. Report a truncated body or missing JSON-LD field as bounded/`na`, not zero.
- Crawler gap → `get_site` with `view=crawler_gaps` for the path list and agents.
- Content refresh/expansion → `get_site` with `view=content_health` / `view=content_gap`,
  then `get_page` `view=content_health`; read the `content-health` reference.
- Portfolio-level → `get_site` with `view=status` for runs, changes and GSC snapshot together.
- Read wide once, then filter locally: one `get_gsc` / `get_workspace` call beats several calls
  of the same view in parallel or a per-site/per-page loop. For several pages, `get_gsc`
  `view=query_coverage` takes `pages` (up to 10) in one matrix read.

## Stop conditions

- No completed audit run → do not diagnose technical causes; run an audit first.
- GSC not bound or not evaluated → say so; do not convert missing data into "no problem".
- Coverage insufficient or a source truncated → qualify the conclusion.
- The user asked for a fix, not a report → finish with the action and its verification,
  not with a longer list.

## Hand-off

End with: what you observed, what you infer, what you recommend, how you will verify.
Keep the distinction visible. A well-scoped "not evaluated" is more useful than a confident guess.
