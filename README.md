# cwv-seo-priority

OpenSEO agent skill: prioritise Core Web Vitals fixes by organic value, not by the worst Lighthouse score alone.

Listed for [SEO.party](https://seo.party/) (community OpenSEO skills). Needs the [OpenSEO](https://openseo.so) MCP server connected to your agent.

## What it does

1. Pulls page-level organic demand from Google Search Console when connected, or ranked keywords as a fallback.
2. Runs an OpenSEO site audit with Lighthouse on.
3. Joins the Lighthouse sample (LCP, INP, CLS) to that demand.
4. Emits a fix-first backlog ordered by organic value at risk.

## Install

From [SEO.party](https://seo.party/skills/apogee-information-systems/cwv-seo-priority), or:

```bash
gh skill install Apogee-Information-Systems/cwv-seo-priority cwv-seo-priority --agent cursor
# or: npx skills add Apogee-Information-Systems/cwv-seo-priority
```

Pin a commit when you want a fixed revision (SEO.party shows the checked sha).

## Repository layout

```
skills/cwv-seo-priority/SKILL.md   # Agent instructions
README.md                          # Human overview
LICENSE                            # MIT
```

## Licence

MIT. See [LICENSE](LICENSE).

## Maintainer

[Apogee Information Systems](https://apogee.gr) — makers of [Apogee Watcher](https://apogeewatcher.com) (PageSpeed / Core Web Vitals monitoring). This skill uses OpenSEO data only; Watcher is not required to run it.
