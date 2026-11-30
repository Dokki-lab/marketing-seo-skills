---
name: seo-content-audit
description: Audit web pages, blog posts, and documentation for technical and editorial SEO — search intent alignment, title/meta/canonical/schema hygiene, internal link structure, keyword cannibalization, and prioritized fixes. Use when evaluating existing URLs, diagnosing organic traffic drops, or preparing content for publication.
---

# SEO Content Audit

Run an evidence-backed technical and editorial SEO audit on one URL, a site section, or a content cluster. Every finding must tie to an observable defect and a concrete fix — never generic checklists or fabricated search metrics.

## When to Use

- Auditing a landing page, comparison page, blog post, or directory before or after publishing
- Diagnosing why a page is indexed but not ranking, or why impressions rose without clicks
- Detecting keyword cannibalization across overlapping pages or query-parameter URLs
- Prioritizing refresh vs. consolidate vs. redirect decisions across a content library

## Ground Rules

1. **Never fabricate metrics.** If search volume, KD, impressions, or CTR are unavailable, mark them `unavailable` — never `0` or estimated guesses.
2. **Audit against the live search intent.** Read the dominant page type (tool, directory, comparison, tutorial, documentation) and reader job before recommending structural changes.
3. **One canonical owner per primary intent.** Flag query-parameter filters, duplicate tags, or competing blog posts that split authority.
4. **Separate P0 blockers from editorial polish.** Crawl/index/canonical bugs outrank keyword density every time.

## Audit Workflow

### Step 1: Indexability & Canonical Check (P0)
Inspect the target URL's HTML head, HTTP status, robots directives, and sitemap coverage:
- HTTP status is `200` on canonical URL (no redirect chains, no soft-404).
- `<link rel="canonical">` points to itself (not hardcoded to a parent directory when the page represents a distinct category or detail page).
- `robots` meta and `robots.txt` do not accidentally block crawling or indexing.
- Canonical URL appears in `sitemap.xml` with an accurate `lastmod`.
- Hreflang / locale alternates (if multi-language) are reciprocal and use clean URLs.

### Step 2: Search Intent & SERP Alignment (P0)
- State the target query cluster and reader job in one sentence.
- Check whether the page format matches what searchers expect (e.g., do not ship a 2,000-word essay when searchers want a scannable directory or comparison matrix).
- Verify the **above-the-fold H1 + first 100 words** answer the core query directly without throat-clearing.

### Step 3: On-Page Metadata & Structured Data (P1)
- **Title tag** (50–60 chars): primary topic upfront, clear differentiator, brand suffix.
- **Meta description** (130–155 chars): concrete value proposition that earns the click; no boilerplate duplication across sibling pages.
- **Heading hierarchy**: single `<h1>`, logical `<h2>`/`<h3>` structure reflecting real sub-questions.
- **JSON-LD schema**: valid `CollectionPage`, `Article`, `SoftwareApplication`, `SoftwareSourceCode`, or `BreadcrumbList` matching visible page content (never mark up invisible claims).

### Step 4: Internal Link Graph & Cannibalization (P1)
- Check hub-and-spoke flow: Hub page → Category pages → Detail pages → back to Category & sibling pages.
- Flag orphan pages (< 2 internal links pointing in) and dead-end pages (0 contextual links out).
- Flag overlapping URLs targeting the same primary intent and recommend exactly one action: `Keep & differentiate`, `Merge + 301 redirect`, or `Canonicalize`.

### Step 5: Evidence & E-E-A-T Depth (P2)
- Replace vague superlatives ("best-in-class", "seamless") with concrete proof: screenshots, benchmarks, exact file paths, version numbers, tradeoffs, and clear limitations.
- Confirm publication/update dates and author/publisher provenance are visible.

## Output Format

Deliver a concise report structured as:

1. **Verdict (1–2 lines)**: Publish-ready / Fix P0 first / Consolidate.
2. **Findings Table**: `Severity (P0/P1/P2) | Area | Observed Issue | Exact URL / Selector | Concrete Fix`
3. **Recommended Metadata Rewrite** (if title/meta/H1 need work): exact copy with character counts.
4. **Top 3 Actions in Execution Order**: smallest highest-leverage sequence first.
