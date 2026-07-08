---
description: Use when the user wants a technical SEO audit of a site or URL — crawlability, robots.txt, sitemap.xml, canonical tags, redirects, indexability, mobile-friendliness, page speed signals, and structured data validity.
---

# Technical SEO Audit

## Gathering data

For a live site, check (via WebFetch / Bash `curl` where available):

- `https://<domain>/robots.txt` — exists, valid syntax, not blocking pages that should be indexed, references the sitemap.
- `https://<domain>/sitemap.xml` (and any sitemap index it points to) — exists, valid XML, only includes canonical/indexable URLs, no 404s or redirects inside it.
- The target page's HTTP response — status code, response headers (`X-Robots-Tag`, `Content-Type`), and any redirect chain (flag chains of 2+ hops).
- `<link rel="canonical">` on the page — present, self-referencing unless intentionally pointing elsewhere, absolute URL, matches the served protocol/host.
- `<meta name="robots">` — not accidentally set to `noindex`/`nofollow` on pages meant to rank.
- `hreflang` tags, if the site is multilingual/multi-region — reciprocal and complete.
- Structured data — extract JSON-LD blocks and validate required properties for the declared `@type` (see the `schema-markup` skill).
- Mobile viewport meta tag present; avoid relying on rendering the page visually since that isn't available headlessly.

For a local project, locate the equivalent config: `public/robots.txt`, sitemap generation code, redirect middleware/config, and canonical-tag logic in the templating layer.

## What you cannot verify directly

Be explicit about the limits of a headless audit — do not fabricate results for:
- Real Core Web Vitals (LCP/INP/CLS) — these need field data (CrUX/PageSpeed Insights) or lab tools; suggest the user run PageSpeed Insights / Lighthouse and share the output if precise scores are needed.
- Full crawl budget / crawl-stats data — only available via Google Search Console.
- Actual indexation status — only Search Console's URL Inspection or a `site:` search confirms this.

## Output format

| Check | Status | Finding | Fix |
|---|---|---|---|

Group findings into **Crawlability**, **Indexability**, **Site architecture**, and **Structured data**, then give a prioritized remediation list (blocking issues first — e.g. accidental `noindex` or a broken sitemap — before minor polish).
