# Prioritize, report and hand back

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Use server-side ranks and evidence; separate observation, inference and recommendation.

## Ranking rules

Use the ranking the server already produced:

- `get_workspace` `view=sites` returns sites in attention order;
  `get_workspace` `view=insights` returns one site's ranked signals.
- `get_workspace` `view=opportunities` ranks audit failures, GSC quick wins, decay,
  cannibalization and competitor gaps with one score; archived-month clicks and conversions
  set the weight. It returns the top 20 by default; `total`/`hasMore`/`offset` page the same
  ranking — do not treat the first page as the whole backlog or re-sort it yourself.
- `get_audit` `view=lifecycle` reports backlog age (open findings by age bucket, top rules,
  resolved in the last 30 days), not a score.
- There is no separate 0-100 MCP site score. Use the returned counts and ranks to order work;
  do not invent a composite score.

If you re-rank, state the formula and the inputs. Do not invent weights or a "SEO score".
Do not silently drop a high-severity item because it is inconvenient; explain the trade-off.

For content work, `get_site` `view=content_health`/`view=content_gap` and
`get_page` `view=content_health` provide the evidence-backed refresh queue (issues carry
`evidenceRef`, what, why and `suggestedAction`); read-only through MCP. Honor its
priority, low-confidence exclusion and 30-day page cooldown instead of inventing a second
content score. Human approval remains required before publishing.

## Choose a batch

- Read wide once, then filter locally: pass `siteIds` / a larger `limit` to `get_workspace`
  `view=opportunities`, and `pages` (up to 10) to `get_gsc` `view=query_coverage`. Do not
  fan out the same view in parallel or loop per page; `total`/`hasMore` say what the read covers.
- 3-5 pages per round, not the whole backlog. Bigger batches make every change unattributable.
- Take revenue pages, then pages already near a ranking threshold; the page role and the
  opportunity score are the evidence.
- One primary change per page. If you cannot name the single change, the page is not ready.
- Write the baseline before editing: window, clicks, impressions, average position, CTR and
  sampled query coverage, plus the hypothesis, via `manage_site` `action=worklog`.
- Re-read the same window after 28 days.
- Before recommending a CMS write, read `get_site` (`view=cms`): only `writableFields` can ship.
  No connection (framework, headless, custom) means code or manual work, not `manage_task`
  `action=apply`.

## Success metrics

Judge a round on clicks, impressions, sampled query coverage, average position and CTR, read
from the same window before and after. These are observations, not a causal proof: ranking,
seasonality and SERP features move together, so name the confounders you could not rule out.

## Report shape

Use this order for every recommendation:

1. **Observation** — what the data says, with the page/query, window and numbers.
2. **Inference** — what you think it means, and how confident you are.
3. **Recommendation** — one concrete change, the page/template it touches, and why now.
4. **Impact** — the impact metric and at-stake amount returned by the tool, or "not estimated".
5. **Outcome** — rule Re-check or outcome window, and what result would change the conclusion.
6. **Not evaluated** — sources/types that could not be checked, with reasons.

Never present an inference as an observation. Never cite a number the tool did not return.

## Revenue first

If a page is a money page (product, pricing, tool, service), prefer fixes that protect or
recover its traffic over cosmetic issues on low-value pages. The insight's page role and the
opportunity rank are evidence; the final call belongs to the user.

## Hand-back

- State what you changed and where.
- Link the finding/evidenceKey or insight id.
- Say what remains open and what would trigger a Re-check.
- If a write is needed, ask for confirmation; never run a destructive or quota-consuming
  action just because it is the next step in a loop.
