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

## Missing data rules

- `na` + reason is a valid answer. Report it verbatim; do not substitute zero, an empty array
  or a guess.
- An empty insight list means no rule fired, not that the site is healthy. Always read
  `notEvaluated` and `sources`.
- If one source is unavailable, continue with the others and label the gap. Do not fail the
  whole analysis because GSC or the probe is missing.
- Truncated results are lower bounds. Say "at least N" when `truncated` is true.

## Quotas and cost

- Read tools are free but rate-limited; respect `429` and `Retry-After`.
- `inspect_url` (`view=facts`, `view=body` or `view=findings` with `diff:true`) and
  `get_site` views perform network fetches and have a daily network budget. `view=body`
  takes `url` plus optional `siteId`/`maxChars`/`includeJsonLd` and returns length-capped
  body text with whitelisted JSON-LD fields; truncated text is a bounded read, and an absent
  field is `na`, not zero.
- GSC live reads have a separate daily budget. When it is exhausted, fall back to archived data
  or mark the type not evaluated.
- Research tools that call a paid provider require `get_research` with `view=estimate` first;
  report the cost range (vendor task-fee floor to limit ceiling) and wait for confirmation.
  Cached results should be reused, not re-purchased. `confirm:true` does not need a
  hand-written idempotencyKey: the preview returns `suggestedIdempotencyKey`, and the server
  derives the same key from the same args when it is omitted.
- `get_keywords` and `get_research` `view=reports|report|serp` are zero-vendor reads: never
  preflight them as paid calls or skip them to "save" a research budget.

## Writes

`manage_audit` `action=run`, `action=import_sitemap` and `action=verify` (findings), plus
`manage_task` for a task's lifecycle, need `audits:write` plus `confirm:true` and a unique
idempotency key. Without confirmation they
return a dry-run preview and change nothing.
Reusing a key within 24 hours returns the first result. Never set `confirm:true` on the user's
behalf without asking.

## Evidence hygiene

Quote the tool's window, source and method. Keep observation, inference and recommendation
separate. If you cannot name the tool call and field that produced a number, do not use it.
