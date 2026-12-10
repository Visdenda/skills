# Plan, brief, draft and check content

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Match the site's style, confirm coverage, then brief → draft → check with deterministic gates.

## Match the site's writing before drafting

One style profile per site: tone, styleStructure, audience, do/don't lists, citationPolicy and
exemplarUrls. Read it before optimizing an existing article or writing a new one.

1. `get_site` with `view=content_profile` (`siteId`) — read `{ state, version, confidence }`
   plus the stored profile. `state=missing` never blocks reads; continue without inventing
   preferences.
2. If the state is not `confirmed`, `get_site` with `view=content_profile_suggest`
   (`siteId`, optional `urls`). It samples up to 4 own-site pages through the owned scraper and
   returns deterministic metrics (sentence/paragraph length, list ratio, question-heading ratio,
   H2/H3 density, first/second person usage) with suggested tone/style. `state=insufficient`
   means fewer than 2 usable pages: report the reason, do not invent a profile.
3. Persist your judgment with `manage_content` `action=profile_write` (`siteId` + any of the
   bounded fields; preview, then `confirm:true` + idempotency key). It is a merge-patch:
   absent fields keep their value, null clears, arrays replace. Plain text only, version +1.
4. A person can confirm or edit the profile in the console; treat `confidence=auto` as a
   proposal, not a rule.

The brief does not embed the style profile. The profile guides the agent writing the body;
brief acceptance stays deterministic (word range, internal links, required questions,
information gain, duplicate threshold).

## Coverage before writing

Content is not a new page by default. A query that already has a page is a refresh,
consolidation or internal-link task first. If a competitor page triggered this work, start
with `get_competitor` `view=opportunities`: its cluster carries `coverageState`,
`demand`, `fit`, `differentiation`, `priority` and `nextAction`. Follow the action —
create_brief for absent/thin, refresh for partial, consolidate for a near-duplicate, watch for
owned. When `coverageState=unknown`, the action is still create_brief but mark it coverage
unchecked; a missing baseline is not proof that no page exists. Do not turn every competitor
page into a new page.

1. `get_research` `view=workbench` — one row per keyword with its current page, position and
   action (`improve_existing` / `create_page` / `monitor` / `consolidate`). Follow that
   action; never open a new-page proposal when it says improve_existing or consolidate.
2. `get_gsc` `view=query_coverage` with up to 10 candidate `pages` — which URL Google already
   associates with the intent, its position/impressions, and whether the landing page changed.
3. `get_page` `view=content` (one proposal by `proposalId` or `slug`) or `get_workspace`
   `view=content` (one site's proposals) — existing proposals and drafts; do not open a second
   proposal for the same intent.
4. `get_page` `view=links` plus the live page's headings (`inspect_url` `view=facts` or
   `view=body`) — the sections an existing page already covers. A refresh outline is the
   difference, not a rewrite.

A new page is justified only when no existing page owns the intent, no keyword row maps to
improve_existing/consolidate, and the outline does not repeat an existing page's sections.

## Brief, draft, check

1. `manage_content` `action=propose` — kind new_page or refresh, with targetSlug, title,
   outline and targetQueries. When a competitor page is the source, pass
   `sourceRef {kind:"competitor", ref:"<competitorSiteId>:<urlKey>"}`; the proposal stays
   attributable and the brief reads that page's stored facts. It creates the pending proposal;
   approval stays in the console.
2. `manage_content` `action=brief` — without `confirm` it reads the latest brief; with
   `confirm:true` + idempotency key it generates a new version from local evidence only. Read
   it with `get_page` `view=content`; its `coverage` questions, information-gain gaps and
   `acceptance` bounds are the writing target. A competitor-sourced brief also carries a
   `competitor` block (domain, angle, questions, sections to add) and merges those questions
   into `coverage`/outline, so the draft gate checks them. If the proposal has
   `briefContext` (audience/thesis/proofAssets/comparisonCriteria/language), the brief exposes
   it as `authorContext`; use that proof and those comparison columns instead of inventing
   product claims. Never copy the competitor body; use it only as evidence.
3. `manage_content` `action=draft` with the body — appends a draft version and returns the
   deterministic checks. Submit a new version instead of editing in place.
4. `get_page` `view=content_check` — re-run the gate on the latest draft (or a supplied
   `body`) without writing. `duplicate` (site MinHash), `cannibalism` (same core keyword),
   `outline_coverage`, `question_coverage` and `citation_coverage` are stop signals. Fix the
   draft or the target; do not override the check.

approve/reject/publish stay in the console. A human approval authorizes publication, not a
traffic outcome.

## Monthly plan

`get_site` `view=content_plan` (`siteId`, optional `month=YYYY-MM`) projects the month:
clusters, proposals and existing/new page counts. It is read-only and needs no confirm. Use
the workbench rows to decide improve existing vs create page before proposing. The plan is a
projection, not approval, and an empty plan is not a reason to invent demand.

## Orders

`get_site` `view=content_orders` reads the content work-order and internal-link-order
backlogs (rows capped at 50, with total and truncated flags). Queue them with
`manage_content` `action=queue_work_orders` or `action=queue_link_orders`; both are
preview-first and idempotent. Execute or dismiss a work order with `action=run_work_order` or
`action=dismiss_work_order`. Applying or reverting a link order writes CMS page bodies, so
those stay in the console, like approve/publish.

## Outcome after publish

`get_page` `view=content_outcome` (`proposalId`) reads the T+28/56 windows with controls when
available. Report the verdict and window as an observation; publication is not a ranking or
traffic result, and a missing window means "no conclusion yet", not zero.

## Discipline

- Every claim comes from a tool return; do not fill a missing style, demand or outcome field
  with a plausible value.
- `na`, empty and `notEvaluated` are results. Name the missing source.
- One primary change per refresh; record the baseline and hypothesis with `manage_site`
  `action=worklog` before editing.
- A CMS write still follows the site's write path: read `get_site` `view=cms` first, and only
  ship `writableFields`.

