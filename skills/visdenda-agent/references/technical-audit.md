# Technical audit: from finding to verified fix

> Part of the visdenda-agent skill. Back to https://visdenda.com/skills/visdenda-agent/SKILL.md.
> Read this when the task matches: Explain the finding, fix the page, re-check the rule, then decide what else changes.

## Read the latest run, not the whole history

`get_audit` ranks the latest completed run's failing rules by page count and expects
traffic at stake, and links each rule to a P0/P1 search update when the rule came from one.
`get_audit` with `view=findings` gives the per-page findings with status, severity, detail,
`evidenceKey` and `findingStateId`.

Use `warn` and `fail` differently:

- `fail` is a conclusion that the page violates the rule.
- `warn` is a signal worth review; it does not mean the same as fail.
- `na` means the rule could not be evaluated on that page. It is not a pass.

## Explain before editing

Call `get_audit` with `view=finding` for the rule title, category, stored detail,
documentation link and verification guidance. If you need the rule definition itself
(scope, requirement, official source, version), call `get_rule`; it is not tied to one
finding. Quote the `evidenceKey` when you report the finding; it is how a human
can replay the evidence. Do not invent a cause beyond the stored detail.

## Fix in the right layer

- Page-level markup/content → edit the page.
- Template-wide issue → change the template, not one page.
- Crawl/index directive issue → check `get_page` and a live `inspect_url` (`view=findings`,
  `diff:true`) before changing robots, canonical or hreflang.
- To see what the page actually serves before editing (title, meta, canonical, robots,
  headings), call `inspect_url` with `view=facts` and the URL; it is one fetch with no
  rule verdicts. To read the served body text and whitelisted JSON-LD fields — instead of
  a manual curl, WebFetch or copied page source — call `inspect_url` with `view=body`,
  `url` and optional `maxChars`/`includeJsonLd`. The server does the fetch and caps the
  text: a truncated body is a bounded window, and an absent field is `na`, not zero or a
  guessed value.
- If the site is not verified, stop: `manage_site` `action=add` → `action=verify`
  (Google-bound sites skip manual verification), then run the audit again.

## Verify the rule

`findingStateId` comes from `get_audit` (`view=findings` or `view=finding`); it is the input
`manage_audit` `action=verify` needs. A null `findingStateId` means the finding has no open state, so there is
nothing to verify — report it closed instead.

After the change, run `inspect_url` with `view=findings`, `diff:true`, `url` and `siteId`: it is read-only and diffs
the applicable rules against the latest completed run (fixed / regressed / still failing).
Then call `manage_audit` `action=verify` with the site and `findingStateId`, plus an idempotency key: it
commits the rule Re-check. A pass resolves the finding as fix-applied; anything else records
the verdict and leaves it open.

If you changed specific fields, pass `expect` with up to five `{ field, value }` entries
(`title`, `meta_description`, `canonical`, `h1`, `meta_robots`). The console reads those fields
from the same live fetch and returns `fieldChecks` plus `implementationVerified`; a mismatch
does not keep the finding open, but report it instead of claiming the field is live.

`manage_audit` `action=verify` is a rule Re-check. It is not a traffic experiment. For traffic effects, use the
28-day GSC window and say the result is not yet conclusive. Re-check an applied fix Task
with `manage_task` `action=verify` and `taskId=proposal:<id>`; `manage_audit`
`action=verify` only takes `findingStateId`.

## Close the loop

- `get_workspace` with `view=receipts` (`receiptId` for one detail: publication:/verification:/measure:) — when the
  change went through a CMS, cite the CMS receipt as proof: applied fields, live state, regression
  watch, share status/expiry. The console Receipts page lists the same publish/verify/measure
  receipts.
- `get_audit` with `view=lifecycle` for backlog age and resolutions.
- `get_audit` with `view=compare` for what changed across two full runs.
- `get_site` with `view=status` for the next action and current run state.
- A full `manage_audit` `action=run` commits finding state; use it when the change is broad, not
  for every single-page edit.

Approval and publication are human decisions: propose fixes with `manage_audit`
`action=propose` and let the human approve; do not call `manage_task` `action=approve`,
`action=apply` or `action=mark_applied` unless the human explicitly instructed that step.
