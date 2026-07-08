---
description: Use when the user wants to write or optimize title tags and meta descriptions for one or more pages, following SEO best practices for length, keyword placement, and click-through-rate-focused copy.
---

# Meta Tag Writer

## Inputs needed

Before writing, confirm (or infer from context): the target keyword/topic per page, the page's actual content/offering, the brand name and whether it should be appended, and the audience/tone (e.g. B2B technical vs. consumer).

## Title tag rules

- 50–60 characters (roughly — optimize for pixel width, not just character count; err short if unsure).
- Primary keyword near the front, phrased naturally.
- Unique per page — never reuse a title across pages.
- Match search intent (e.g. "Buy", "Best", "How to", "Pricing" signal different intents — pick the one that matches the page).
- Append brand name at the end with a separator (` | Brand` or ` – Brand`) only if there's room and it adds value.
- No keyword stuffing, no ALL CAPS, no clickbait that the page doesn't deliver on.

## Meta description rules

- ~150–160 characters.
- Include the primary keyword once, naturally.
- Written as ad copy: state the benefit/answer and include a call to action where appropriate ("Learn how...", "Compare...", "Get started...").
- Unique per page.
- Note: Google may rewrite the description if it doesn't match query intent well — write for the user, not just to avoid rewriting.

## Process

1. If given a URL, fetch the page to understand its actual content before writing tags — never write generic copy that doesn't reflect what's on the page.
2. Produce 2–3 title tag options and 2 meta description options per page, each annotated with character count.
3. Flag any that exceed recommended length instead of silently truncating.

## Output format

For each page:

```
URL: <url>
Title options:
  1. ... (NN chars)
  2. ... (NN chars)
Meta description options:
  1. ... (NN chars)
  2. ... (NN chars)
```
