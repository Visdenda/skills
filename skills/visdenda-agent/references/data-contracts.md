# Data contracts: freshness, missing data and quotas

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: What each source can and cannot prove; how to avoid turning absence into zero.

## Source semantics

- **GSC**: final data lags about 3 days. Live reads need a paid plan and the daily live-read
  budget; otherwise use `get_gsc` with `view=monthly` for an archived month. Archived data is monthly,
  not daily. Average position is impressions-weighted: a row with fewer than 20 impressions in
  either compared window is `confidence=low` (marked `· low sample`), and its
  `positionDelta` is noise, not a ranking change. Exports carry the same fields.
- **Audit**: findings belong to a completed run. `pass`/`warn`/`fail`/`na` are different;
  `na` means the rule could not be evaluated on that page. `evidenceKey` points to stored evidence.
  Insights report the audit source as `ok`, `stale` or `na` with a reason: a stale or failed
  run cannot support a technical conclusion or verify a change made after it started.
- **Index**: a verdict may be indexed, partial, not-indexed, excluded or unknown. Unknown is
  "not checked / check failed", never "missing".
- **Probe / AI traffic**: only sites with the probe installed have data. No probe → `na`,
  not zero. Counts are lower bounds when the read reports truncation.
- **GA4**: sessions/engagement may be a 7-day snapshot even when the request is 28/30 days.
  Read the returned source and window.
- **Content Health**: the latest snapshot of existing and generated pages; every issue
  carries `evidenceRef`, what, why and `suggestedAction`, plus data availability. Missing
  data is `na`/not evaluated, never zero or fabricated; `geoSummary`/`geoDiagnostics` are
  observed sampling evidence, not causal or a visibility score. Free sites get baseline/
  manual refresh only; paid sites run daily within 60% of monthly credits divided by active
  sites, low-confidence findings never auto-task, 30-day cooldown per page.
- **Profile**: Unified Site Profile is the only profile path; `synthesis` reports state/
  lastRunAt/lastError/freeFirstSynthesisAvailable/regenerationCredits and `fields` marks
  source/locked/skipped. Human-locked fields are never overwritten by an agent patch.
- **Index**: a verdict may be indexed, partial, not-indexed, excluded or unknown. Unknown is
  "not checked / check failed", never "missing". Daily auto-sync is console-only (paid
  Starter active slot + bound GSC); there is no MCP field or action for it.
- **Receipts**: publish/verify/measure proofs are read with `get_workspace` `view=receipts`
  (console Receipts page); they are proof of a write or measurement, not a ranking outcome.

## Missing data rules

- `na` + reason is a valid answer. Report it verbatim; do not substitute zero, an empty array
  or a guess.
- An empty insight list means no rule fired, not that the site is healthy. Always read
  `notEvaluated` and `sources`.
- If one source is unavailable, continue with the others and label the gap. Do not fail the
  whole analysis because GSC or the probe is missing.
- Truncated results are lower bounds. Say "at least N" when `truncated` is true.

## Quotas and cost

- Read tools are free in credits but rate-limited; respect `429` and `Retry-After`.
- Plans are Free (1 site, 100 one-time credits/30d, no auto tasks) and Starter ($39/mo, 1
  site, 2,000 credits/mo, 7-day trial 500 credits; extra sites tiered to 10 at +$24/+$19/+$14
  per site/mo, each +1,200 credits/mo). Credits are one unified wallet; reads, receipts,
  outcome settlement, index watch and rechecks cost 0. First audit covers 1,000 pages/site
  free then 1 credit per 10 successful pages; competitor sampling 2 credits per 10; JS
  rendering 2×. Paid research, GEO sampling, content generation, image and market enrichment
  use a BYO DataForSEO key (0 credits) or platform credits at vendor cost × 500 (content
  fixed processing/image model/profile regeneration pricing is configured server-side; check
  the preview). Credit packs are unavailable. `get_workspace` `view=usage` is the balance
  source of truth.
- `inspect_url` (`view=facts`, `view=body` or `view=findings` with `diff:true`) and
  `get_site` views perform network fetches and have a daily network budget. `view=body`
  takes `url` plus optional `siteId`/`maxChars`/`includeJsonLd` and returns length-capped
  body text with whitelisted JSON-LD fields; truncated text is a bounded read, and an absent
  field is `na`, not zero.
- GSC live reads have a separate daily budget. When it is exhausted, fall back to archived data
  or mark the type not evaluated.
- Research tools that call a paid provider accept `tool=keywords|metrics|serp` and require
  `get_research` with `view=estimate` first; report the cost range (vendor task-fee floor
  to limit ceiling) and funding mode, and wait for confirmation. Pass `maxCostUsd`,
  `maxCredits` or `usePlatformCredits` to cap/choose the funding mode. Cached results should
  be reused, not re-purchased. `confirm:true` does not need a hand-written idempotencyKey:
  the preview returns `suggestedIdempotencyKey`, and the server derives the same key from the
  same args when it is omitted.
- `get_keywords` and `get_research` `view=reports|report|serp` are zero-vendor reads: never
  preflight them as paid calls or skip them to "save" a research budget.
- Profile synthesis is free on the first synthesis once site page content exists (or after the first completed audit); manual
  regeneration needs `confirm:true` plus configured credits. Content drafts may charge
  configured fixed processing credits; `manage_content` `action=generate` reserves, settles
  and refunds platform generation credits on actual usage.

## Writes

`manage_audit` `action=run`, `action=import_sitemap` and `action=verify` (findings), plus
`manage_task` for a task's lifecycle, need `audits:write` plus `confirm:true` and a unique
idempotency key (8-128 chars). Without confirmation they
return a dry-run preview and change nothing.
Reusing a key within 24 hours returns the first result. Never set `confirm:true` on the user's
behalf without asking. Approval and publication are human decisions: do not approve,
batch-approve, apply or publish on your own unless the human explicitly instructs you to
carry out that decision.

## Evidence hygiene

Quote the tool's window, source and method. Keep observation, inference and recommendation
separate. If you cannot name the tool call and field that produced a number, do not use it.
Content Health issues are reported with their `evidenceRef`, what, why and suggested action,
not converted into a score.
