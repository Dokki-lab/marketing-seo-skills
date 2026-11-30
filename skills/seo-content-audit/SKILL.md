---
name: seo-content-audit
description: Audit landing pages, blog posts, and docs for technical and editorial SEO. Checks indexability, canonical tags, search-intent fit, metadata, internal linking, and keyword cannibalization, then ranks concrete fixes by impact.
---

# SEO Content Audit

Audit a single URL, a site section, or a content cluster and return concrete, observable defects in fix order. Skip generic checklists and never invent traffic or keyword numbers.

## When to Use

- Reviewing a landing page, comparison page, blog post, or directory before or after launch
- Diagnosing why an indexed page is not ranking, or why impressions rose while clicks stayed flat
- Spotting duplicate query-parameter URLs or competing articles that split rankings
- Deciding whether to refresh, merge, redirect, or leave a page alone

## Ground Rules

1. **Never invent metrics.** If search volume, KD, impressions, or CTR are unavailable, write `unavailable`. Do not write `0` or guess.
2. **Match what searchers actually expect.** Look at the dominant page format in live results (directory, comparison table, tool, tutorial, docs) before recommending a rewrite.
3. **One canonical URL per primary intent.** Flag query-string filters, duplicate tag pages, and overlapping posts competing for the same query.
4. **Fix crawl and canonical bugs before wordsmithing.** A broken canonical tag wipes out any headline polish.

## Audit Steps

### 1. Indexability and Canonicals (P0)
Inspect the page HTML head, HTTP status, robots directives, and sitemap:
- Canonical URL returns HTTP `200` with no redirect loop or soft-404.
- `<link rel="canonical">` points to the page itself, not hardcoded to a parent hub when the page represents a distinct category or item.
- `robots` meta tags and `robots.txt` do not block crawling unintentionally.
- Canonical URL appears in `sitemap.xml` with a real `lastmod`.
- Multi-language alternates (`hreflang`), if used, are reciprocal and point to clean URLs.

### 2. Search Intent Fit (P0)
- Write down the target query cluster and what the reader is trying to get done in one plain sentence.
- Check whether the page format fits that job. Do not publish a 2,000-word essay when people want a filterable catalog or a side-by-side comparison.
- Make sure the H1 and opening paragraph answer the main question right away.

### 3. Metadata and Structured Data (P1)
- **Title tag** (50–60 chars): put the main topic first, state what makes the page useful, and add the brand name at the end.
- **Meta description** (130–155 chars): concrete summary that earns the click; avoid copy-pasting the same template across sibling pages.
- **Headings**: one `<h1>`, with `<h2>`/`<h3>` sections answering real follow-up questions.
- **JSON-LD**: valid `CollectionPage`, `Article`, `SoftwareApplication`, `SoftwareSourceCode`, or `BreadcrumbList` matching what is visible on the page.

### 4. Internal Links and Cannibalization (P1)
- Trace the hub-and-spoke path: Hub → Category page → Detail page → back to Category and sibling pages.
- Call out orphan pages (fewer than 2 internal links in) and dead ends (no contextual links out).
- When two URLs target the same query, recommend one clear move: `Keep & differentiate`, `Merge + 301 redirect`, or `Canonicalize`.

### 5. Substance and Proof (P2)
- Cut vague praise ("best-in-class", "seamless") and replace it with verifiable detail: screenshots, exact file paths, version numbers, limits, and tradeoffs.
- Check that publish/update dates and source provenance are visible.

## Output Format

1. **Verdict (1–2 lines)**: Ready to publish / Fix P0 first / Consolidate.
2. **Findings Table**: `Severity (P0/P1/P2) | Area | Observed Issue | Exact URL or Selector | Fix`
3. **Metadata Rewrites** (only if needed): exact title/description/H1 copy with character counts.
4. **Top 3 Next Actions**: ordered by impact and effort.
