# claude-seo

A [Claude Code](https://code.claude.com) plugin marketplace providing SEO tooling: keyword research, on-page and technical SEO audits, meta tag and JSON-LD schema markup generation, and content briefs.

## Install

```
/plugin marketplace add AgriciDaniel/claude-seo
/plugin install claude-seo@agricidaniel-claude-seo
```

## What's included

The `claude-seo` plugin adds:

**Skills** (auto-invoked when relevant, or ask for them by name):

| Skill | Use it for |
|---|---|
| `keyword-research` | Expanding, clustering, and prioritizing keywords by search intent |
| `on-page-seo-audit` | Title tags, meta descriptions, headings, alt text, internal linking |
| `technical-seo-audit` | Crawlability, robots.txt, sitemap.xml, canonical tags, redirects, structured data |
| `meta-tag-writer` | Writing/optimizing title tags and meta descriptions |
| `schema-markup` | Generating and validating JSON-LD structured data |
| `content-brief` | SEO content briefs and outlines for a target keyword |

**Command:**

- `/seo-audit <url>` — runs a full technical + on-page audit on a URL via the `seo-auditor` subagent and returns one prioritized report.

**Agent:**

- `seo-auditor` — a subagent that fetches a URL (plus its `robots.txt`/`sitemap.xml`) and applies the technical and on-page checklists to produce a single merged findings report.

## Notes and limitations

These skills work from the page content, HTTP responses, and markup that Claude can fetch directly. They deliberately avoid fabricating data that requires a live third-party tool — real search volume, Core Web Vitals field data, or Search Console indexation status. Where that data matters, the skills will tell you which tool to pull it from (e.g. Google Search Console, PageSpeed Insights) instead of guessing a number.

## Repository layout

```
.claude-plugin/marketplace.json   # marketplace manifest
plugins/claude-seo/
  .claude-plugin/plugin.json      # plugin manifest
  skills/                         # SKILL.md per capability
  agents/seo-auditor.md           # audit subagent
  commands/seo-audit.md           # /seo-audit command
```

## License

MIT — see [LICENSE](LICENSE).
