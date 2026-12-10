# Visdenda skills

[![listed on skills.pub](https://skills.pub/api/claim/badge?repo=Visdenda%2Fskills)](https://skills.pub/repo/Visdenda/skills)

Agent Skills for SEO and AI-search work, published by [Visdenda](https://visdenda.com).
Installable folders, one job each.

> This repository is generated from the Visdenda monorepo. Do not edit it here;
> changes are overwritten on the next sync. Source of truth for the versions and
> digests below: [https://visdenda.com/skills.json](https://visdenda.com/skills.json).

Install page with the same two commands: [https://visdenda.com/skills](https://visdenda.com/skills).

## What is Visdenda?

Visdenda is an agent-native SEO console for agencies and their agents. It joins
Search Console, GA4, AI visibility (a GEO citation ledger), competitor page
changes and audit findings on the page being fixed, then verifies fixes with
read-back receipts.

- **Account MCP server:** [https://visdenda.com/v1/mcp](https://visdenda.com/v1/mcp) — OAuth 2.1 or a
  scoped API key; site reports, audits, GEO prompt sets and citation ledgers,
  competitor changes and research. Overview: [https://visdenda.com/mcp](https://visdenda.com/mcp).
- **Free MCP server (no key):** [https://visdenda.com/v1/mcp/free](https://visdenda.com/v1/mcp/free)
  — public page and AI-crawler checks; stdio bridge:
  `npx -y @visdenda/mcp-free-bridge`.

## Skills

| Skill | Version | References | License | Digest |
| --- | --- | --- | --- | --- |
| `visdenda-agent` | 2026-12-10.1 | 11 | CC-BY-4.0 | `sha256:76d54bf722b6a26d7b06bfe25786ab7deca52c0afcfeec18f4a476ab5d08e6ce` |
| `ai-crawler-readiness` | 2026-11-28.2 | 4 | CC-BY-4.0 | `sha256:119dec491a56098b0e8e5767cb771a1068bd7c85690ff8c564d1d95cf633fcd6` |

### `visdenda-agent`

Analyze a site's SEO with Search Console, crawl evidence and a GEO citation ledger: declining pages, low-CTR queries, cannibalization, indexing gaps, technical findings, internal-link and topic-cluster gaps, CMS write capability, AI-crawler blind spots, creating or editing the fixed GEO prompt set, and which prompts make AI answers mention or cite the site, with individual sampled answers to read. Use when the user asks why organic traffic changed, what to fix first, why a page is not indexed, how pages should link to each other, what can actually be edited on the site, whether AI assistants can read the site, which keywords are tracked, which page to fix next, which prompts earn AI citations, or when drafting or refreshing an article, matching the site's writing style, or planning next month's content. Requires a scoped Visdenda API key.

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
