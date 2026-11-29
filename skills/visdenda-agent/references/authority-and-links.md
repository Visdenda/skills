# Authority, backlinks and competitor comparisons

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Read cached authority evidence before blaming links; compare a tracked competitor's rank, and separate vendored estimates from free corroboration.

## What `get_backlinks` returns

One read for one site, one page, or one tracked competitor (site scope only):

- `dataforseo` — a paid backlink summary: rank on a 0-100 third-party scale, backlink
  and referring-domain counts, nofollow share, top TLDs/countries. Cached for 7 days;
  a refresh needs `confirm:true` plus an `idempotencyKey` and spends BYO DataForSEO
  credentials or platform credits.
- `bing` — inbound links from the site's synced Bing link counts. Index scope only.
- `commonCrawl` — the latest monthly delta: linking domains gained and lost, domain
  level, as sampled by the crawl.

Competitor targets use the competitor's own `siteId` (the same id `get_competitor`
takes) and need `sites:read`. For them Bing and Common Crawl return
`na/not-applicable`: they are own-site sync surfaces, so only the DataForSEO summary
answers. Never read `not-applicable` as zero links.

This is not a full backlink index and not a link-gap list: v1 has no referring-domain
or anchor export, and no outreach list. Compare rank and scale; do not infer the domains.

Every source can be `na` with a reason (`not-connected`, `no-snapshot`,
`no-page-record`, `no-delta`, `not-applicable`). `na` means "not measured here",
never zero.

## Decision table

| Question | First call | Then |
| --- | --- | --- |
| Is this keyword or page winnable? | `get_backlinks` (site or page scope) | `get_serp_results` for who actually ranks, then `get_opportunities` for the own-site priority |
| Is authority actually our bottleneck against this competitor? | `get_backlinks` for our site, then `get_backlinks` with the competitor's `siteId` (site scope, `sites:read`) | Compare rank and referring-domain counts; then `get_competitor` for their content coverage |
| Why does a competitor outrank us? | The two authority reads above | `get_competitor` for their coverage; do not infer links from content gaps |
| Did we lose links this month? | `get_backlinks` and read the `commonCrawl` block | Cross-check with the site worklog and recent page changes before calling it link loss |
| Should we disavow a spammy domain? | Nothing in v1 | Disavow export is not supported; never advise or automate disavow from a single sample |
| Is a fix's link gain visible? | `get_backlinks` again after the next Common Crawl delta | A monthly domain-level sample is not proof a specific link landed |

## Reading rules

- Cite the source and its `capturedAt` with every claim: DataForSEO, Bing index and
  Common Crawl are three different measurements taken at three different times.
- The DataForSEO rank is a third-party 0-100 estimate. Do not convert it to DR, DA,
  PageRank or any Google metric, and do not call it "Google authority".
- A competitor comparison is two third-party estimates taken at their own
  `capturedAt`; state both dates before saying they are ahead or behind.
- Bing counts are index-only: absent or low is not absence of links.
- Common Crawl is a monthly, domain-level sample. A domain missing from `gained` or
  appearing in `lost` is a sampling signal, not a deletion receipt.
- Page scope needs a URL on the same site; external or sibling hosts are rejected.
  Use site scope for "how strong is this site", page scope for one URL, and a
  competitor `siteId` for the comparison.

## Cost discipline

- Read the cached summary first. A fresh DataForSEO snapshot returns without
  confirmation and without vendor spend; do not refresh it just to repeat a number.
- Run at most one paid summary per question. If `confirm:false` returns an estimate,
  show the estimate and wait for the user before sending `confirm:true`. Comparing a
  competitor is a second paid summary: say so before spending.
- When no credential and no platform credits are available, the tool still returns
  Bing and Common Crawl evidence for your own site. Say which source is missing
  instead of retrying. Competitor targets have no free fallback: without DataForSEO
  the answer is "not measured", not "no authority".
- Authority is context for prioritization, not verification of a fix. Verification
  stays with `verify_fix` and the effect window.
