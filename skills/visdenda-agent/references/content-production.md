# Plan, brief, draft and check content

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Read Content Health and the unified profile, confirm coverage, then brief → draft/generate → check with deterministic gates and a human approval gate.

## Unified Site Profile before drafting

Read `get_site` `view=profile` (`siteId`) before ranking a cluster or drafting a brief.
Unified Site Profile is the only profile path. It returns the business context (audiences,
content pillars, offers/prices, competitor domains, key pages) plus positioning, writing
(tone, styleStructure, audience, do/don't lists, citationPolicy, exemplarUrls), visual,
authors and publishing, together with `state` (missing/suggested/confirmed), `fields`
(source/locked/skipped), `pendingSuggestion`, `synthesis` (state, lastRunAt, lastError,
freeFirstSynthesisAvailable, regenerationCredits), setup and siteTypes.

When `profile` is null or the state is not confirmed, the profile is missing evidence, not
zero business context: `get_competitor` `view=opportunities` keeps brand fit unknown (it
reweights the score instead of zeroing it), and `manage_content` `action=brief` adds a risk,
caps confidence below high and falls back to `briefContext` or null for audience and angle.
`businessModel`, positioning, audiences, offers, key pages, brandTerms, contentPillars and the
writing rules feed deterministic brand fit (direction + tone); `writing` also guides prose.

Synthesize or complete it (all require `sites:write`):

1. `manage_site` `action=profile_synthesize` — evidence-backed synthesis from site page content and, once
   completed, audit/GSC evidence. The first synthesis is free once site page content
   exists (or after the first completed audit); manual regeneration needs `confirm:true` plus the configured credits
   (`regenerationCredits`, unavailable when not configured). Preview without confirm;
   confirm with a unique idempotency key. `overwriteConfirmed`/`force` replace confirmed
   fields only when the user explicitly approves it; otherwise human-locked fields stay
   locked and are reported as skipped. It returns synthesis state, profile and
   `pendingSuggestion`.
2. `manage_site` `action=profile` — merge-patch your judgment from page and search
   evidence: absent fields keep their value, null clears, arrays replace, version +1; human
   locked fields are rejected. Writing fields are plain text with bounded lengths.
3. `manage_site` `action=profile_suggestion` — `suggestionAction=apply|dismiss` the pending
   suggestion stored by automatic synthesis or market enrichment. Apply merges only
   unconfirmed paths; locked fields stay untouched.
4. `manage_site` `action=profile_market_enrichment` — optional DataForSEO market/competitor
   enrichment: preview without confirm returns estimated credits/vendor cost and byo
   availability; `confirm:true` + idempotency key runs it (platform credits at vendor cost
   × 500, or BYO DataForSEO key at 0 credits). It writes an unconfirmed pending suggestion
   only and is never part of the default free synthesis.

If the connection lacks `sites:write`, tell the human to reconnect with the Sites Act scope
or issue a key that has it; do not retry the write or fake the profile. The business fields
feed brief inputs and brand fit (direction + tone); the `writing` section guides prose.

## Match the site's writing before drafting

The unified profile's `writing` section holds the site's style: tone, styleStructure,
audience, editorialStance (industry/editorial position and evidence boundaries), do/don't
lists, citationPolicy and exemplarUrls. Read it before optimizing an existing article or
writing a new one. Treat `editorialStance` and the writing rules as operative direction for
industry tone, claims and sources; the platform draft generator also applies them as trusted
editorial constraints and the deterministic `editorial_tone` / `answer_first` checks guard
obvious rule conflicts and missing direct answers before approval.

1. `get_site` with `view=profile` (`siteId`) — read `{ state, profile.writing, fields,
   pendingSuggestion, synthesis, version, confidence }`. `state=missing` never blocks reads;
   continue without inventing preferences.
2. If the state is not `confirmed`, `get_site` with `view=profile_suggest`
   (`siteId`, optional `urls`). It samples up to 4 own-site pages through the owned scraper
   and returns deterministic metrics (sentence/paragraph length, list ratio, question-heading
   ratio, H2/H3 density, first/second person usage) with suggested `writing.tone` and
   `writing.styleStructure`. No LLM is used. `state=insufficient` means fewer than 2 usable
   pages: report the reason, do not invent a style.
3. Persist your judgment with `manage_site` `action=profile` (`siteId` + `profile: { writing:
   { ... } }`; preview, then `confirm:true` + idempotency key).
4. A person can confirm, lock or edit fields in the console; treat unconfirmed fields as
   suggestions, not rules. Never write a locked field or apply a pending suggestion that
   overwrites a locked field.

The brief does not embed the style profile. The profile guides the agent writing the body;
brief acceptance stays deterministic (word range, internal links, required questions,
information gain, duplicate threshold).

## Content Health before choosing work

Content Health is the vetted starting point for refresh and expansion decisions. Read it
before picking a page from a keyword report alone:

- `get_site` `view=content_health` — latest snapshot overview, top priority queue, data
  availability (`na` with reasons), `geoSummary`, auto budget/cadence/last run. `na` means
  no snapshot yet, not a clean site.
- `get_site` `view=content_gap` (optional `limit` 1-50) — content-gap pages with evidence
  references.
- `get_page` `view=content_health` (`url`) — issues, evidence, `geoDiagnostics`,
  `recommendation` (action, rationale, refreshPossible, blockedReason) and optimization or
  outcome history.

Every issue carries `evidenceRef`, what, why and `suggestedAction`; report those, and never
turn missing data into zero, a fabricated keyword volume, ranking or visibility score.
There is no MCP write/run action for Content Health: snapshot runs, refresh confirmation and
GEO plans live on the console/HTTP under `/v1/seo/me/sites/:id/content-health`. A refresh
started there creates a pending content proposal, not a publication. Free sites get
baseline/manual refresh only; paid sites run daily inside a per-site auto budget of 60% of
monthly credits divided by active sites; low-confidence findings never auto-task; each page
has a 30-day cooldown. Read the `content-health` playbook for the full refresh loop.

## Coverage before writing

Content is not a new page by default. A query that already has a page is a refresh,
consolidation or internal-link task first. If a competitor page triggered this work, start
with `get_competitor` `view=opportunities`: its cluster carries `coverageState`,
`demand`, `fit` (deterministic brand fit with `verdict` aligned/review/off_brand/unknown,
`matched` direction tokens, `tone` rules and `reasons`), `differentiation`, `priority` and
`nextAction`. Follow the action — create_brief for absent/thin, refresh for partial,
consolidate for a near-duplicate, watch for owned. Off-brand clusters are down-ranked, not
hidden: do not create a brief or page from them without a brand-fit reason; re-angle or skip.
When `coverageState=unknown`, the action is still create_brief but mark it coverage
unchecked; a missing baseline is not proof that no page exists. Do not turn every competitor
page into a new page. Competitor-sourced briefs carry `competitor.brandFit` and add a run risk
when the source is off-brand; check it before drafting.

1. `get_research` `view=workbench` — one row per keyword with its current page, position and
   action (`improve_existing` / `create_page` / `monitor` / `consolidate`). Follow that
   action; never open a new-page proposal when it says improve_existing or consolidate.
2. `get_gsc` `view=query_coverage` with up to 10 candidate `pages` — which URL Google already
   associates with the intent, its position/impressions, and whether the landing page changed.
3. `get_page` `view=content` (one content proposal by `proposalId` or `slug`) or
   `get_workspace` `view=content` (every accessible site's content proposals, or one site
   with `siteId`) — existing proposals/tasks and drafts; a claimed source (`claimedAt` or
   `lifecycle.doNotRepropose`) must not be proposed again.
4. `get_page` `view=links` plus the live page's headings (`inspect_url` `view=facts` or
   `view=body`) — the sections an existing page already covers. A refresh outline is the
   difference, not a rewrite. Keep protected fields and sections untouched.

A new page is justified only when no existing page owns the intent, no keyword row maps to
improve_existing/consolidate, and the outline does not repeat an existing page's sections.

## Brief, draft, generate, check

Before generating a brief, check whether demand and SERP evidence are cached. When they are
missing, run `run_research` `tool=metrics` / `tool=serp` first — its preview already returns
the cost estimate, so a separate `get_research` `view=estimate` call is optional. Paid
research uses a BYO DataForSEO key (0 credits) or platform credits (vendor cost × 500); the
preview reports the funding mode. A brief generated without SERP/demand evidence still
returns `risks` and stays low confidence; that is missing evidence, not a missing site
profile. Regenerate after research rather than drafting blind.

1. `manage_content` `action=propose` — `kind=fix|new_page|refresh`, with targetSlug, title,
   outline and targetQueries. `fix` covers a correction to an existing page, `refresh` an
   optimization, new page only when coverage justifies it. When a competitor page is the
   source, pass `sourceRef {kind:"competitor", ref:"<competitorSiteId>:<urlKey>"}`; the
   content proposal stays attributable and the brief reads that page's stored facts. It
   creates the pending Task; a human approves it with `manage_task` `action=approve` (or in
   the console). Do not approve it yourself unless the human explicitly asks you to carry out
   that decision.
2. `manage_content` `action=brief` — without `confirm` it reads the latest brief; with
   `confirm:true` + idempotency key it generates a new version from local evidence only. Read
   it with `get_page` `view=content`; its text includes `risks` and `acceptance` bounds, and
   its `coverage` questions and information-gain gaps are the writing target. The draft body
   is omitted by default; pass `includeDraftBody:true` to load the full markdown (in
   `content[].text` after the `--- draft body (markdown) ---` marker and in
   `structuredContent.draft.body`; very large bodies may truncate in text only). A
   competitor-sourced brief also carries a `competitor` block
   (domain, angle, questions, sections to add) and merges those questions into
   `coverage`/outline, so the draft gate checks them. If the content proposal has
   `briefContext` (audience/thesis/proofAssets/comparisonCriteria/language), the brief exposes
   it as `authorContext`; use that proof and those comparison columns instead of inventing
   product claims. Never copy the competitor body; use it only as evidence. Generating a new
   brief on an approved Task makes approval stale; the response says so and a human must
   re-approve.
3. `manage_content` `action=draft` with the body — appends a draft version and returns the
   deterministic checks (claim/fact/originality gates plus the 14 draft checks; pass count
   plus non-pass detail). Drafting may charge the configured fixed processing credits
   (configured server-side; preview without confirm). Submit a new version instead of editing
   in place; a new draft on an approved Task makes approval stale and needs re-approval before
   publication.
4. `manage_content` `action=generate` — platform Workers AI generation. It reserves credits,
   settles on actual usage (fixed processing + token cost × 500) and refunds on failure; it
   runs the same claim/fact/originality and draft gates. Preview or read the response for
   reserved/settled/refunded amounts; do not promise a credit amount the response did not
   return. `action=batch_approve` validates and approves up to 50 proposals item by item
   (latest brief, draft, checks and claim gate); it is a human decision — use it only when
   the human explicitly instructs you to carry out that approval.
5. `get_page` `view=content_check` — re-run the gate on the latest draft (or a supplied
   `body`) without writing; `draftMissing=true` means there is no draft yet. `duplicate`
   (site MinHash), `cannibalism` (same core keyword), `outline_coverage`,
   `question_coverage` and `citation_coverage` are stop signals. Text expands warn/fail
   kind, detail and missing information-gain items; fix the draft or the target instead of
   overriding the check. `meta_length` is only evaluated when a meta description is supplied
   (CMS publish path), so MCP drafts do not emit that check.

Approval and publication are human decisions. The agent proposes, briefs, drafts, generates
and prepares; approve/reject/apply/mark_published/verify/recheck/reopen/measure run through
`manage_task` (`taskId=proposal:<id>` or `content:<id>`) only when the human has decided. A
human can still act in the console. Use `manage_task` `action=apply` on an approved content
Task to preview and publish it to the site's CMS connection (mode draft|live; requires the
connection's agent-apply switch), then `action=verify`. A human approval authorizes
publication, not a traffic outcome. mark_published rejects a stale approval with 409;
re-approve the current brief/draft first. Default content `verify` title expectations
tolerate a site-template brand suffix (for example ` · Visdenda`); explicit `checks` stay
exact. On a site without an active CMS connection, approval also arms the live probe
described under Content lifecycle.

## Images, code export and delivery

After a draft passes and a human approves the proposal, the asset and delivery steps are
available through the same MCP surface:

- **Images**: `manage_content` `action=image_generate` (`siteId`, `kind`=hero|inline|chart|
  diagram|screenshot; optional `proposalId`, `prompt`, `model`, `aspectRatio`,
  `referenceImageUrls`, `chartData`) previews the credit estimate without `confirm`;
  repeat with `confirm:true` + idempotency key to generate. Real/existing assets are reused
  at 0 credits, charts render deterministic SVG only from real `chartData`, screenshots
  require a real capture (refused rather than fabricated), and safety rejection/failed
  generation refunds reserved credits. Reuse or replace an image with
  `action=image_regenerate` (`imageId`, optional prompt/model). Read the proposal's images
  and export eligibility with `get_page` `view=content_assets` (id, kind, source, status,
  alt, url, prompt/model, credits, safetyNote).
- **Code export**: for an approved proposal, `manage_content` `action=export_code`
  (`siteId`, `proposalId`, optional `existingFile {path?, content}` for refresh) applies the
  same approval/stale/draft/gate checks as GitHub PR delivery and returns deterministic files,
  validation, bundle/manifest and artifact with `published:false`. It never pushes or opens
  a PR; use the returned files as the manual/code delivery fallback.
- **Delivery**: read or change site defaults with `get_site` `view=content_delivery` and
  `manage_site` `action=delivery_defaults` (`autoDeliveryOnApproval`,
  `defaultDeliveryChannel` cms|github_pr, `defaultPublishMode` draft|live). Deliver one
  approved proposal with `manage_content` `action=deliver` (`siteId`, `proposalId`, optional
  `channel`/`mode`; preview reports the resolved choice and blockers without writing;
  confirm executes, records one delivery attempt, keeps refresh live, and enforces CMS
  agent-apply). `action=batch_deliver` (up to 25 proposals) previews per-item outcomes and,
  on confirm, queues a job; poll `get_site` `view=content_delivery` for progress/results.
  Inspect one proposal with `get_page` `view=delivery_attempts`; site-level results and
  quality feedback are `get_site` `view=content_measurement` and
  `view=content_quality_feedback`. Approval and publication remain human decisions: do not
  approve or deliver on the agent's own initiative, and batch delivery approving pending
  proposals is only allowed when the human explicitly instructs it.

## Content lifecycle

A source is claimed when a content proposal is created; from then on the intent is a work
item, not a suggestion. Read `get_workspace` `view=content` (or `get_page` `view=content`)
before proposing: rows carry `cycle`, `claimedAt`, `closedAt`, `closeReason` and a
`lifecycle` block. If `lifecycle.doNotRepropose` is true, do not propose that source again
— including closed work items and regressions; reopening is `manage_task` `action=reopen`
(or the same action in the console) and starts a new cycle on the same Task. From a verified
task, `reopen` starts a supplementary optimization cycle (cycle+1) while preserving the
previous cycle's events and outcome snapshots. A Now insight/opportunity item can be
converted to a content proposal with `manage_task` `action=start` (pass siteId and the item
id). When the human says the fix already shipped outside a Task, ask them to record it in
the console (or dismiss the source); a second proposal would claim a source that is already
evidenced.

The agent proposes, briefs, drafts and generates with `manage_content`; the lifecycle
(approve/reject/mark_published/verify/reopen/recheck/apply/measure) runs through
`manage_task` as a human decision. Publish is not verified: `implementation` is a live
Re-check, and the T+28/T+56 `outcome` is a machine fact. Report the stage, `dueAt` and
`dataThrough` the server returns; never assert that a change succeeded, and never recompute a
window yourself.

For a site without an active CMS connection (self-built or other non-CMS), approving a
content Task after its latest draft passes the checks arms one server-side live probe; a
manual mark_published arms the same probe row for re-verification. Once the deployed page
matches the approved draft — title (brand suffix tolerated), canonical and, for a refresh,
the draft content marker — the server records `published` and then `verified`
automatically, starts the T+1/7/14 index watch and runs the independent verify. Do not ask
the human to confirm deployment or HTML, and do not call mark_published or `verify`
proactively. The task detail carries `liveProbe`; if it reports attention or stops expired,
act: stale approval → re-approve; mismatch → check the deployment/content and verify
manually; expired → inspect the live URL before deciding. Manual mark_published or `verify`
remain the fallback.

## Re-check the draft or start the next content cycle

To rework a verified content Task within the same cycle, use `manage_task` `action=recheck`
`taskId=content:<id>` instead of re-proposing the same slug or reopening. It previews first;
repeat with `confirm:true` and a unique idempotency key (this is a system/lifecycle action
when the human asked for the rework). `recheck` returns the Task to draft and reruns the
draft checks in the same cycle while the original `publishedAt`, T+1/7/14 index watch and
outcome windows stay unchanged; the latest draft body is Re-checked under the current
deterministic gates (no `meta_length` when no meta description is supplied). Continue the
same Task: `manage_task` `action=approve` → `action=apply` (CMS) or `action=mark_published`
→ `action=verify`.

To settle the T+28/T+56 outcome windows, call `manage_task` `action=measure`
`taskId=content:<id>` (preview, then confirm + idempotency key). It records ready outcome
snapshots, closes the cycle on captured/partial/insufficient, or returns the task to draft
with cycle+1 on failed. To start a supplementary optimization cycle from a verified or closed
task, call `manage_task` `action=reopen` `taskId=content:<id>`; cycle+1 begins on the
same Task and previous cycle history stays readable via `get_page` `view=content_outcome`.

## Monthly plan

`get_site` `view=content_plan` (`siteId`, optional `month=YYYY-MM`) projects the month:
clusters, orders, content proposals and existing/new page counts; the text includes bounded
cluster and order rows while the full plan stays in structured content. It is read-only and
needs no confirm. Use the workbench rows and Content Health queue to decide improve existing
vs create page before proposing. The plan is a projection, not approval, and an empty plan is
not a reason to invent demand.

## Content work orders and link tasks

`get_tasks` (`view=list` is required; `source=content_order` or `source=link_order`) reads
the content work order and internal-link task backlogs, with the actions each row accepts.
Queue them with `manage_content` `action=queue_tasks` or `action=queue_link_tasks`; both
are preview-first and idempotent. Run or dismiss a content work order with `manage_task`
`action=run`/`action=dismiss` (`taskId=order:<id>`); content-index tasks are not runnable.
Apply or revert a link task with `manage_task` `action=apply`/`action=revert`
(`taskId=link:<id>`). Apply and revert write CMS page bodies, so read `get_site` `view=cms`
first, preview, then confirm. Run/dismiss/apply/revert carry out a decision; they do not
approve new content proposals or bypass the human approval gate.

## Outcome after publish

`get_page` `view=content_outcome` (`proposalId`) reads the machine-recorded T+28/56 windows
with controls when available. `measure` decides how to read the verdict:

- `measure=page_demand` (default): the window compares the page's impressions with the
  brief/control baseline. Report the verdict, window and `dataThrough` as an observation.
- `measure=query_landing`: the same outcome proves query landing-page competition
  (cannibalization), not page impressions. The `cannibalization` block carries the `query`,
  `targetUrl`, `targetMatched`, the pre-publish `baseline` (per-page impressions/shares,
  `source=live|claim`) and both windows. Report the query, qualifying pages baseline→window,
  leader/non-leader share, `reduction`, `dataThrough` and `reason`. Never recompute the
  verdict from page impressions and never re-derive shares from the SERP view.

Publication is not a ranking or traffic result: `observing` means the window is still open,
`insufficient` means no data, no baseline or unpaid access — no data is not failure, and a
missing window means "no conclusion yet", not zero. Never call partial or captured success
yourself; the verdict is a machine fact. If the query's Task is `observing` or `closed`
(`lifecycle.doNotRepropose`), do not open a new work item for that same query — cannibalization
included — even when the measured result looks unsuccessful; rework it, or reopen the same
Task with `manage_task` `action=reopen`.

## Discipline

- Every claim comes from a tool return; do not fill a missing style, demand or outcome field
  with a plausible value.
- `na`, empty and `notEvaluated` are results. Name the missing source.
- One primary change per refresh; record the baseline and hypothesis with `manage_site`
  `action=worklog` before editing.
- A CMS write still follows the site's write path: read `get_site` `view=cms` first, and only
  ship `writableFields`.
- Do not approve, batch-approve, publish or apply content on the agent's own initiative; a
  human owns approval and publication. Receipts are read via `get_workspace` `view=receipts`
  (console Receipts page).

