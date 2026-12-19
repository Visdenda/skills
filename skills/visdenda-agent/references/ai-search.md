# AI search: crawlers, referrals, GEO citations and content signals

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Read what AI bots actually did and which fixed prompts cite the site; do not treat an empty sample as absence.

## Start from observed behavior

`get_site` with `view=ai` answers "what do I do next" for AI access over the last 7, 28 or 30 days:
the default read returns `summary` (crawler hits, unserved requests, unservedPct) and up to three
`nextActions` ordered by severity (fix server errors, unblock blocked paths, create or redirect
404/410, improve answerability). Use `detail=true` when you need the raw blocks as evidence: hits
by agent, previous-window delta, markdown negotiation, machine-file reads, AI referral hosts and
robots violations. If the site has no probe data it returns `na` with a reason. That is not zero
traffic and not proof that AI bots ignore the site.

`get_site` with `view=crawler_gaps` adds the actionable layer: paths AI/search crawlers requested that 404/410,
paths blocked by robots or 403, and whether robots.txt / llms.txt / sitemap.xml were fetched.

## Cross-session handoff

A new session should start with `get_site` `view=handoff` (or `get_workspace` `view=handoff` across
sites): latest worklog note, fix Re-checks with their `verifiedAt`/`receiptId`, and the audit and GEO
runs in the window, each with evidence refs. It is account+site scoped, not key scoped — rotating or
deleting a key does not erase it; the actor degrades to a short key id. If the read reports artifacts
without a note, a previous session worked here without handing off: read the evidence before acting.
End your round with `manage_site` `action=worklog` (each change needs an evidence ref). Receipts
are read with `get_workspace` `view=receipts` (console Receipts page).

## AI Overviews

Google AI Overview sampling has been removed from the product. There is no AI Overview view,
research call or sample trend. Do not claim AI Overview presence, citations or click impact.

## GEO citation ledger

`get_geo_ledger` reads the site's sampled generative-engine answers. `view=ledger` (default)
covers a window (7, 28 or 90 days): one row per prompt × engine with answer, mention and
own-domain citation counts, cited pages, third-party domains and recent runs, every rate with
its denominator. It reports one of three states: `no_set` (no prompt set exists — create one
with `manage_geo`; this is not a measurement), `no_samples` (a set exists but the window has no
answers) or `sampled`; rates are null without samples, so an empty ledger is not 0% citations.
`view=answers` (promptId, engine, limit) returns the raw answer, model, capture time and the
URLs it annotated; `view=run` (runId) returns one run with its answers for status, cost and
error. `view=citing` (`url` or `domain`, plus `window` and optional `setId`) answers "who
cited this page?": it scans the same window and set as the ledger and returns the matched
answers with prompt, engine, model, capture time and the matched citation URLs, plus
`matched` (window total) and `truncated` (the `limit` cut the returned list). A URL is
normalized the way ingestion stores it (tracking parameters and fragment dropped), and a
domain matches every cited URL on it. This is evidence, not a visibility score, Share of
Model or rank inside an answer.

`view=prompt_sources` turns the same window and set into a placement worklist: one row per
prompt with `answers`, `mentions`, `ownCitations` and the top third-party pages/domains the
answers actually cited (`limit` 1-10; `pageCount`/`domainCount` are the distinct totals before
the slice). Own-domain citations stay in `ownCitations` and out of the source lists. Rows sort
non-branded and uncited first. Use it when a prompt has samples but no site citation: the
listed sources are the pages an engine already trusts for that question, and each page URL or
domain can be passed back to `view=citing` for the exact answers.

`manage_geo` creates or edits the fixed prompt set (`action=create_set|add_prompts|archive_prompt|update_set`;
preview until `confirm:true` with a unique idempotency key). `run_geo_sample` spends either
a connected BYO DataForSEO key (0 credits, fair-use limits) or platform credits (vendor cost
× 500; pass `usePlatformCredits`/`maxCredits` to choose/cap it) on that set. One answer =
one prompt × engine × sample; a run is capped at 120 calls (15 prompts × 4 engines × 2
samples) and a soft `maxCostUsd` cap. Data availability on a page can also be read from
Content Health's `geoDiagnostics` via `get_page` `view=content_health`; missing data there
is `na`, not zero.
`profile=economy|balanced|thorough` selects a model tier — the cost:profile tradeoff — and
every answer records the model that produced it, so profile changes are visible but rates
are not directly comparable across profiles. Omitted `engines`/`profile`/`models`/
`samplesPerPrompt`/`maxCostUsd`/`country` inherit the prompt set's saved run defaults
(edited in the console); explicit values override them. `models` pins a curated model per
engine and a rejected pin fails that engine instead of silently switching models. `country`
localizes web search on ChatGPT/Claude/Perplexity (Gemini has no location field). Answers
record the vendor's web-search flag, so 0 citations can be read as "did not search" vs
"searched without a citation". Without `confirm:true`
the call returns the effective `modelPlan` and
`calls`, `estimatedCostUsd` and `estimatedCostBasis` (`history|mixed|heuristic`); a
confirmed run needs a unique idempotency key, enqueues, and returns a run to poll through
`get_geo_ledger`, where per-answer cost is visible. A partial run keeps the answers it
already paid for. Citations are URLs the answer annotated, not every page the model retrieved.

## CTR

When a query has impressions but a low CTR, check the SERP features and intent before blaming
the title. Do not infer an AI Overview effect: no AIO samples are collected.

## What to report

- Crawler access: which agents came, which paths were blocked or missing, and the evidence.
- Referrals: which AI hosts sent sessions and how the previous window compares.
- Machine files: whether robots.txt / llms.txt / markdown were read at all.
- GEO ledger: answers, mentions, citations and cited pages, each with its sample size and date.
- Citation targets: for sampled prompts without a site citation, the third-party pages/domains cited (`view=prompt_sources`).
- Citation drill-down: which prompts/engines/models cited a page or domain (`view=citing`), not just the count.

Never claim a ranking inside an AI answer, a citation rate, or "AI traffic is down" unless the
tool returned that exact evidence. If the plan does not include live sampling, say so.

## Action and verification

- Blocked path → unblock only when the user wants that agent; Re-check with `get_site` (`view=crawler_gaps`).
- Missing path → create/redirect, then verify with a fresh probe read.
- llms.txt/robots gap → fix the file, then confirm crawler reads.
- AI Overview measurement is not available; do not promise a citation.
