# Visdenda skills

[![listed on skills.pub](https://skills.pub/api/claim/badge?repo=Visdenda%2Fskills)](https://skills.pub/repo/Visdenda/skills)

Agent Skills for SEO and AI-search work, published by [Visdenda](https://visdenda.com).
Installable folders, one job each.

> This repository is generated from the Visdenda monorepo. Do not edit it here;
> changes are overwritten on the next sync. Source of truth for the versions and
> digests below: [https://visdenda.com/skills.json](https://visdenda.com/skills.json).

Install page with the same two commands: [https://visdenda.com/skills](https://visdenda.com/skills).

## What is Visdenda?

Visdenda is an agent-native SEO console for site owners and their agents. It joins
Search Console, GA4, AI visibility (a GEO citation ledger), Content Health and competitor
page changes on the page being fixed, keeps a unified Site Profile and verifies fixes with
live read-back receipts.

- **Account MCP server:** [https://visdenda.com/v1/mcp](https://visdenda.com/v1/mcp) — OAuth 2.1 or a
  scoped API key; site reports, audits, Content Health reads, unified profile and GEO
  citation ledger, competitor changes, content proposals and research. Content Health
  runs/refresh and daily index auto-sync stay in the console; paid research/GEO uses a BYO
  DataForSEO key (0 credits) or platform credits (vendor cost × 500). Overview:
  [https://visdenda.com/mcp](https://visdenda.com/mcp).
- **Free MCP server (no key):** [https://visdenda.com/v1/mcp/free](https://visdenda.com/v1/mcp/free)
  — public page and AI-crawler checks; stdio bridge:
  `npx -y @visdenda/mcp-free-bridge`.

## Skills

| Skill | Version | References | License | Digest |
| --- | --- | --- | --- | --- |
| `visdenda-agent` | 2026-12-19.1 | 12 | CC-BY-4.0 | `sha256:709ac79f96afa6c78f77dddc382ca06880f8bcfeea27480546a6608e9ee434ea` |
| `ai-crawler-readiness` | 2026-12-16.1 | 4 | CC-BY-4.0 | `sha256:ecb14820b6c566e4a93de2d23e158ba16cb3d7d7a05f917fd02a69094478854f` |

### `visdenda-agent`

Analyze and operate a site's SEO with Search Console, crawl evidence, a unified site profile, Content Health and a GEO citation ledger: declining pages, low-CTR queries, cannibalization, indexing gaps, technical findings, internal-link and topic gaps, which pages to refresh or expand, CMS write capability, AI-crawler blind spots, fixed GEO prompts, and which prompts make AI answers mention or cite the site. Use when the user asks why organic traffic changed, what to fix or refresh first, why a page is not indexed, how pages should link, what can be edited on the site, whether AI assistants can read it, which keywords are tracked, which prompts earn AI citations, when drafting, refreshing or generating content in the site's style, or when setting up a site profile or credit budget. Requires a scoped Visdenda API key.

Read it: [`skills/visdenda-agent/SKILL.md`](skills/visdenda-agent/SKILL.md)

Install: copy `skills/visdenda-agent/` into your agent's skills directory, or point
the client at the folder after `git clone`:
```bash
git clone https://github.com/Visdenda/skills.git
```
No executable code ships in this repository.

### `ai-crawler-readiness`

Verify that AI crawlers and assistants can actually reach and read a site, check one page against the current public checks, and prove what changed since the last scan: re-run a full scan of the same URL with compareTo for added, resolved and persisting findings plus the score delta. Checks cover robots.txt per bot (GPTBot, ClaudeBot, PerplexityBot), sitemap.xml, llms.txt, MCP discovery and agent readiness. Use when the question is AI visibility, bot blocking, llms.txt, sitemap, MCP discovery or agent access — or whether a fix actually worked. No API key.

Read it: [`skills/ai-crawler-readiness/SKILL.md`](skills/ai-crawler-readiness/SKILL.md)

Install: copy `skills/ai-crawler-readiness/` into your agent's skills directory, or point
the client at the folder after `git clone`:
```bash
git clone https://github.com/Visdenda/skills.git
```
No executable code ships in this repository.

## What is not here

- The hosted MCP servers live at [https://visdenda.com/mcp](https://visdenda.com/mcp); the free stdio
  bridge is
  [@visdenda/mcp-free-bridge](https://www.npmjs.com/package/@visdenda/mcp-free-bridge),
  and [agent-watch](https://www.npmjs.com/package/@visdenda/agent-watch) is the
  crawler probe SDK.
- The skills never contain credentials. `visdenda-agent` needs a scoped API key
  issued on the site; `ai-crawler-readiness` needs no key at all.

## Claude plugin bundle

The repository root also carries `.claude-plugin/plugin.json`, so the
[Claude Directory](https://claude.ai/directory) can install both skills as one plugin.
Folder install from `skills/<name>/` keeps working, and is all a non-Claude client needs.

## Versioning

Each skill has its own `metadata.version`. History is the git log of this
repository; the digests above identify the exact bytes. A changed skill is a new
commit, and the site's `/skills.json` publishes the same digest.

## License

Skill text: CC BY 4.0. The Visdenda service and API remain proprietary. See
[LICENSE](LICENSE).
