---
description: Use when the user wants to generate or validate JSON-LD structured data (schema.org) for a page — e.g. Article, Product, FAQPage, LocalBusiness, BreadcrumbList, Organization, or Review/AggregateRating schema.
---

# Schema Markup (JSON-LD)

## Choosing a type

Pick the schema.org type that matches the page's actual content — don't apply a type the page doesn't support (e.g. don't add `Product` schema to a blog post, don't add `FAQPage` unless the visible content actually contains the Q&A pairs verbatim, per Google's structured data guidelines). Common types and their required/recommended properties:

- **Article / BlogPosting**: `headline`, `image`, `author`, `datePublished`, `dateModified`, `publisher` (with nested `logo`).
- **Product**: `name`, `image`, `description`, `offers` (`price`, `priceCurrency`, `availability`), `aggregateRating`/`review` only if genuine ratings exist on the page.
- **FAQPage**: `mainEntity` array of `Question` → `acceptedAnswer` (`Answer`), text must match what's visibly on the page.
- **LocalBusiness**: `name`, `address` (`PostalAddress`), `telephone`, `openingHoursSpecification`, `geo` if available.
- **BreadcrumbList**: `itemListElement` array with `position`, `name`, `item` (URL) per crumb, matching the page's actual breadcrumb trail.
- **Organization**: `name`, `url`, `logo`, `sameAs` (social profile URLs).

## Process

1. Confirm what content actually exists on the page — never invent ratings, prices, or FAQ content that isn't genuinely present; that violates Google's structured data policies and risks a manual action.
2. Generate valid JSON-LD in a `<script type="application/ld+json">` block.
3. Double-check required properties for the chosen type are all present and correctly typed (dates in ISO 8601, URLs absolute).
4. If asked to validate existing markup, check for: missing required fields, wrong `@type` nesting, mismatched content (schema says one price, page shows another), and malformed JSON.

## Output format

The JSON-LD block, ready to paste, followed by a one-line note on which properties were inferred vs. explicitly provided by the user, and a reminder to verify with Google's Rich Results Test after deploying.
