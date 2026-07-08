---
description: Use when the user wants to audit or improve on-page SEO elements of a specific page, URL, or local template — title tags, meta descriptions, headings, image alt text, internal linking, and content structure.
---

# On-Page SEO Audit

## Gathering the page

- If given a live URL, fetch it (WebFetch) to get the rendered/served HTML.
- If given a local project, locate the relevant template/component/markdown file instead of guessing — search for the page's route or title.
- If given raw HTML or copy directly, work from that.

## Checklist

Evaluate each item as Pass / Warn / Fail with a one-line reason, not just a checkbox:

1. **Title tag** — present, unique, 50–60 characters, primary keyword near the front, no keyword stuffing, matches search intent.
2. **Meta description** — present, unique, ~150–160 characters, includes primary keyword, written as compelling ad copy (not a keyword list).
3. **Heading structure** — exactly one `<h1>` matching the page topic, logical `h2`/`h3` nesting (no skipped levels), headings describe content rather than being purely decorative.
4. **URL** — short, readable, includes target keyword, uses hyphens not underscores, no unnecessary parameters.
5. **Content quality** — matches the search intent identified for the target keyword, sufficiently comprehensive versus top-ranking competitors (if known), free of thin/duplicate content.
6. **Image alt text** — descriptive, includes keyword only where natural, no "image123.jpg"-style defaults, decorative images use empty alt.
7. **Internal linking** — links to/from relevant pages using descriptive anchor text (not "click here"), no orphaned page, reasonable link depth from the homepage.
8. **Canonical tag** — present and self-referencing (or intentionally pointing elsewhere for duplicate content).
9. **Structured data** — relevant schema.org markup present and valid (see the `schema-markup` skill to generate it).
10. **Readability & formatting** — short paragraphs, descriptive subheadings, scannable lists where useful.

## Output format

A findings table:

| Item | Status | Finding | Recommendation |
|---|---|---|---|

Then a prioritized fix list (highest-impact first), and rewritten examples (title tag, meta description, H1) rather than just describing what's wrong.
