---
name: geo-ai-visibility
description: Audit and improve GEO (Generative Engine Optimization) and AEO readiness. Build reproducible AI prompt panels, check entity clarity and factual density, and fix citation gaps without fabricating visibility metrics.
---

# GEO & AI Search Visibility Audit

Make pages, docs, and GitHub repositories easy for AI answer engines (ChatGPT, Claude, Perplexity, Google AI Overviews) to retrieve, summarize accurately, and cite. Base every recommendation on observed prompts and page facts.

## When to Use

- Testing how AI assistants currently describe or recommend a product
- Checking whether a landing page, docs section, comparison page, or GitHub README is easy to cite accurately
- Diagnosing why an AI model gets pricing, licensing, or feature boundaries wrong
- Planning page updates that help both search rankings and AI retrieval

## Core Rules

1. **Never fabricate visibility scores.** A prompt you have not actually run is a *hypothesis*, not a result. Log the date, model or engine, exact prompt, and any cited URLs.
2. **Plain facts beat marketing prose.** Retrieval systems quote clear definitions, comparison tables, and exact specs. They ignore slogans.
3. **Keep facts consistent everywhere.** Your homepage, docs, `llms.txt`, GitHub READMEs, and JSON-LD should agree on what the product does, who it is for, and what it integrates with.

## Workflow

### 1. Build a Prompt Panel (10–20 Prompts)
Cover four real buyer intents instead of brand-only vanity queries:
- **Category discovery**: "What are the best open-source [category] tools for [use case]?"
- **Workflow / how-to**: "How do I [do specific task] with [stack/runtime]?"
- **Alternative / comparison**: "[Competitor] alternatives for [specific need]"
- **Fact check**: "Does [Brand] support [feature] and how is it licensed or priced?"

Track each run in a table:
`Prompt ID | Intent | Engine & Date | Mentioned? (Y/N) | Cited URL(s) | Accuracy (Accurate / Partial / Wrong) | Missing Evidence`

### 2. Check Citation Readiness on Target Pages
Review each canonical URL against six checks:
1. **Plain opening definition**: the first paragraph states what the thing is and what it does in one quotable sentence.
2. **Explicit specs**: supported runtimes, file formats, license, pricing tiers, and hard limits are written out plainly.
3. **Scannable tables**: feature matrices, tradeoffs, and "when to use vs. skip" guidance live in clean HTML or Markdown tables.
4. **Primary source links**: links out to official docs, pinned GitHub repos, or specs.
5. **Accessible markup**: clean semantic HTML, valid JSON-LD, `llms.txt` references, and public READMEs that do not sit behind a login wall.
6. **Honest boundaries**: states what is unsupported or out of scope. Balanced pages get cited accurately far more often than hype.

### 3. Fix Observed Gaps
Map each miss to one concrete edit:
- **Model missed a capability** → add a plainly titled section or dedicated canonical page with a real example.
- **Model misstated pricing or positioning** → align the lead definition and spec table across homepage, docs, and GitHub README.
- **Model cited a third-party directory instead of your domain** → add deeper primary proof (exact specs, runnable examples, clear tables) on your canonical URL.

## Output Format

1. **Top 3 Citation Blockers**: the main reasons models miss or misdescribe the page today.
2. **Prompt Panel Table**: mark each row `Executed` (with date and engine) or `Proposed Hypothesis`.
3. **Ready-to-Ship Page Edits**: exact replacement lead copy, spec tables, or boundary notes.
