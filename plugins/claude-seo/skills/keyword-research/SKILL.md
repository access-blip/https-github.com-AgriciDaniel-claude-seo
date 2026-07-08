---
description: Use when the user wants to find, expand, cluster, or prioritize SEO keywords for a topic, page, or content plan — including search intent classification and content-gap analysis against competitors.
---

# Keyword Research

Produce keyword research without assuming access to a paid keyword-volume API. Work from first principles and whatever the user already has (analytics exports, competitor URLs, existing content).

## Process

1. **Clarify scope.** Confirm the seed topic, target audience, business/site niche, and geography or language if relevant. If the user gave a URL instead of a topic, infer the topic from the page content.
2. **Expand seeds.** For each seed keyword, generate variants across these angles:
   - Modifiers: "best", "how to", "vs", "for [audience]", "near me", "price/cost", "free", "template"
   - Questions: who/what/why/how/when — these map to featured-snippet and PAA opportunities
   - Long-tail combinations: seed + qualifier + use case
   - Synonyms and related entities (not just string variants — cover the topic's semantic field)
3. **Classify search intent** for every keyword: `informational`, `navigational`, `commercial`, or `transactional`. Group keywords by intent — mixing intents on one page is a common on-page mistake worth flagging.
4. **Cluster into topics.** Group keywords that a single page could realistically rank for (same intent, same underlying question). Each cluster becomes one content/page recommendation, not one keyword per page.
5. **Prioritize** using signals actually available:
   - Relevance to the business/offering (high/med/low)
   - Estimated difficulty from qualitative signals (if the user can share SERP data or competitor domain authority, use it; otherwise flag difficulty as "unknown — verify with a keyword tool")
   - Funnel stage (bottom-of-funnel transactional keywords usually outrank top-of-funnel informational ones in priority for commercial sites)
6. **Be explicit about confidence.** You cannot know real search volume without a live data source. Never invent precise volume/CPC numbers — say so and suggest the user confirm with Google Search Console, GSC API, or a keyword tool if precise volume is required.

## Output format

A markdown table per cluster:

| Keyword | Intent | Priority | Notes |
|---|---|---|---|

Follow with a short recommendation: which cluster to target first and why.
