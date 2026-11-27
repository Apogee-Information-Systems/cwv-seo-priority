# cwv-seo-priority

OpenSEO agent skill: prioritise Core Web Vitals fixes by organic value, not by the worst Lighthouse score alone.

Listed for [SEO.party](https://seo.party/) (community OpenSEO skills). Needs the [OpenSEO](https://openseo.so) MCP server connected to your agent.

## What it does

1. Pulls page-level organic demand from Google Search Console when connected, or ranked keywords as a fallback.
2. Runs an OpenSEO site audit with Lighthouse on.
3. Joins the Lighthouse sample (LCP, INP, CLS) to that demand.
4. Emits a fix-first backlog ordered by organic value at risk.

## Install

Copy or clone this repository so your agent can load `SKILL.md` (Cursor, Claude Code, Codex, and other Agent Skills clients). On SEO.party, use the install command from the skill page once listed.

## Repository layout

```
SKILL.md   # Agent instructions (this is the skill)
README.md  # Human overview
LICENSE    # MIT
```

## Licence

MIT. See [LICENSE](LICENSE).

## Maintainer

[Apogee Information Systems](https://apogee.gr) — makers of [Apogee Watcher](https://apogeewatcher.com) (PageSpeed / Core Web Vitals monitoring). This skill uses OpenSEO data only; Watcher is not required to run it.
