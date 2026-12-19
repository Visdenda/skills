# Indexing and crawler gaps

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Unknown is not missing; a blocked or 404 path is a concrete task.

## Separate the three states

For every URL keep these apart:

- **Indexed**: Google returned a positive verdict (PASS or PARTIAL).
- **Not indexed / excluded**: a known verdict exists, but the page is not in the index.
- **Unknown**: no verdict has been obtained yet. This is not "missing". It often means the
  URL was never checked, or the check failed because of quota, 403 or timeout.

`get_site` reports `index_coverage_gap` only for the first two. If it returns
`index_coverage_gap` in `notEvaluated`, ask for an index check instead of assuming health.

## Read the evidence

- `get_site` with `view=index` — the latest GSC index inspection job and daily
  inspection quota, plus the sitemap snapshot read: totals, paginated per-page rows
  (status, coverage, canonical drift, orphan, last change), status facets
  (indexed / partial / not-indexed / excluded / unknown / drift / orphan), not-indexed
  causes, and pending/recent counts. Optional `status`, `q` (URL substring), `limit`
  and `offset` filter and paginate the rows. An `unknown` row has no verdict yet; it is
  not a missing page.
- `get_page` — one URL across index verdict, findings, search and AI fetches.
- `get_page` with `view=context` — rendered signals captured by the browser extension
  (server HTML vs rendered DOM, 24h capture). Only when that capture exists; otherwise it is
  `na`, not a zero or a clean page.
- `inspect_url` with `view=findings` and `diff:true` — live canonical self-reference, favicon and BreadcrumbList
  check for a single URL. For the served body or JSON-LD behind that check, use `inspect_url`
  `view=body` with `url` (optional `maxChars`/`includeJsonLd`): the server fetches and caps
  the text; a truncated body is a window, and a missing field is `na`, not zero.
- `get_site` with `view=crawler_gaps` — paths AI/search crawlers requested that returned
  404/410, plus paths blocked by robots or 403, and whether robots.txt / llms.txt / sitemap.xml
  were fetched.

## Decide the action

- 404/410 with real demand → create the page or redirect to the closest equivalent.
- Blocked by robots/403 → confirm intent before unblocking. Not every blocked path is a bug.
- Known not-indexed page that should rank → check canonical, noindex, internal links and
  sitemap inclusion; then request indexing when the cause is fixed.
- Excluded/duplicate → consolidate or fix the canonical; do not just resubmit.
- Unknown → run an index check; do not tell the user the page is missing.

## Close the index-gap loop

An index gap stays open until a verdict says otherwise; a canonical/noindex fix is not proof.

1. Re-read the served facts: `inspect_url` `view=findings` with `diff:true` (or `view=body`
   for the raw signals) confirms the blocker is gone on the live page.
2. Request a fresh check with `manage_site` `action=index` (`source=urls`) and poll
   `get_site` `view=index`; do not loop the check past the returned quota.
3. `PASS`/`PARTIAL` → record the fix with `manage_site` `action=worklog`
   (`outcome: "passed"`, `state: "verified"`, `affectedUrls`) and let the next insights read
   drop the gap.
4. Still `not-indexed`/`excluded` → the blocker changed or another one remains; find it before
   calling the gap fixed.
5. `unknown` (quota, 403, timeout) → the check did not happen. Keep it unknown; never report it
   as missing or fixed.

Indexing is not immediate. A content page that was never indexed gets a T+1/T+7/T+14 index
observation before anyone treats "requested" as "done"; the content proposal lifecycle
exposes that state.

## Daily auto-sync

Daily auto-sync is configured in the console only (paid Starter active slot with a bound
Search Console property; enabling from off runs the first sitemap job, then once per UTC
day; disabling is idempotent). There is no MCP action for it: use `get_site` `view=index`
for the job quota and sitemap rows, and `manage_site` `action=index` to run one job. Do not
tell an agent to toggle a schedule through MCP.

## Boundaries

- Index checks have daily quotas. Do not loop them; use the returned quota and stop when it
  is exhausted.
- A sitemap is a discovery hint, not an indexing guarantee.
- GSC property binding matters: URL-prefix and domain properties are different resources.
  If the site is not bound, say so and ask for the binding.
