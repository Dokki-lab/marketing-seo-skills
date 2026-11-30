---
name: geo-ai-visibility
description: Audit and improve GEO (Generative Engine Optimization) and AEO (Answer Engine Optimization) readiness — design reproducible AI prompt panels, evaluate entity clarity, factual density, and citable structure, and score AI-answer accuracy without fabricating visibility claims. Use for AI search research, brand mention audits, or making documentation and comparison pages citation-ready.
---

# GEO & AI Search Visibility Audit

Make pages and repositories easy for AI answer engines (ChatGPT, Claude, Perplexity, Google AI Overviews) to retrieve, understand accurately, and cite — grounded in reproducible prompt evidence rather than guesswork.

## When to Use

- Designing a benchmark prompt panel to test how AI assistants describe or recommend a product
- Auditing a landing page, docs page, comparison page, or GitHub README for AI citation readiness
- Diagnosing why an AI model misstates pricing, capabilities, or positioning
- Planning content updates that improve both organic search (SEO) and AI retrieval (GEO/AEO)

## Core Principles

1. **Never fabricate AI visibility scores.** A prompt panel not actually executed is a *hypothesis*, not a measurement. Always log date, model/engine, exact prompt, and observed citation URLs.
2. **Clarity beats marketing prose.** Retrieval models extract concise, unambiguous definitions, comparison tables, and verifiable facts — not metaphors or slogans.
3. **Entity consistency across surfaces.** Your website, docs, `llms.txt`, GitHub READMEs, and schema markup must agree on what the product is, who it serves, and what it integrates with.

## Workflow

### Step 1: Build a Reproducible Prompt Panel (10–20 Prompts)
Group prompts across four buyer intents (avoid brand-only vanity prompts):
- **Category discovery**: "What are the best open-source [category] tools for [use case]?"
- **Problem / workflow**: "How do I [solve specific workflow] with [runtime/stack]?"
- **Comparison / alternative**: "[Competitor] alternatives for [specific need]"
- **Verification / pricing**: "Does [Brand] support [feature] and how is it licensed/priced?"

Record each executed prompt in a reproducible table:
`Prompt ID | Intent | Engine & Date | Mentioned? (Y/N) | Cited URL(s) | Factual Accuracy (Accurate / Partial / Wrong) | Missing Evidence`

### Step 2: Audit Citation Readiness on Target Pages
Check each canonical page against six high-signal GEO criteria:
1. **Direct Answer Lead**: First paragraph cleanly defines the entity/topic in plain, quotable language ("X is a [category] that [concrete capability] for [audience].").
2. **Atomic Facts & Specifications**: Exact supported runtimes, formats, licenses, limits, and architecture stated explicitly (easy to extract without hallucination).
3. **Structured Comparison & Tables**: Tradeoffs, feature matrices, and "when to use vs. when not to use" sections in clean Markdown/HTML tables.
4. **Canonical Source Provenance**: Links to primary docs, pinned GitHub repos, benchmarks, or public specifications.
5. **Machine-Readable Surfaces**: Clean semantic HTML, valid JSON-LD, accessible `llms.txt` pointers, and public READMEs without auth walls.
6. **Honest Boundaries**: Explicitly states limitations and non-goals — models trust and quote balanced sources far more reliably than hype.

### Step 3: Close Accuracy & Citation Gaps
Map every observed omission or inaccuracy to one concrete fix:
- **Model didn't know a capability exists** → Add a dedicated, plainly titled section or canonical landing page with concrete usage examples.
- **Model confused positioning or pricing** → Align the first-paragraph definition and comparison table across homepage, docs, and GitHub README.
- **Model cited a third-party aggregator instead of your site** → Publish richer primary proof (exact specs, runnable snippets, structured tables) on the canonical URL.

## Output Format

1. **GEO Readiness Summary**: Top 3 blockers preventing accurate AI citation.
2. **Prompt Panel Matrix**: Reproducible prompts (marked `Executed` with date/engine OR `Proposed Hypothesis`).
3. **Page-by-Page Citability Edits**: Exact copy blocks (direct-answer lead, spec table, FAQ/boundary notes) ready to ship.
