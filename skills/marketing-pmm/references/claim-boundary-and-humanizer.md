# Claim Boundaries, Mandatory Humanizer & Upstream Attributions

Apply this checklist before delivering **any** external-facing or customer-facing PMM copy (release notes, weekly updates, headlines, CTAs, emails, social posts, one-pagers, battlecard talk tracks, landing page revisions).

## 1. Claim Boundary Discipline (Never Extrapolate)

1. **Build an "Allowed Claims" list first**: copy verified live capabilities from R&D release packs or capability audits. Draft strictly from that list.
2. **Strike out adjacent exaggerations**:
   - Do **not** expand `"collaborative editing"` → `"real-time autopilot"`.
   - Do **not** expand `"version history"` → `"per-user granular diff & audit"` unless proven.
   - Do **not** expand `"faster prep"` → `"saves 50% of your time"` unless backed by a measured benchmark in the release.
   - Do **not** turn `"Beta"` or `"org allowlist"` into general availability.
3. **Banned fabrications**:
   - Never invent customer testimonials, case studies, usage counts, revenue numbers, or first-person usage experiences.
   - Never leave internal process notes (`"unknown"`, `"TODO verify"`, `"PR #123"`, `"coach note"`) inside customer-facing copy.
4. **Sentence-by-sentence traceability**: before finalizing, ask of every product claim: *"Which verified release or capability doc backs this sentence?"* If none, delete or downgrade to an explicit qualifier.

## 2. Mandatory Humanizer Pass (Bilingual Rules)

All user-facing copy — including short titles, CTAs, bullet summaries, and revisions — must go through the matching language Humanizer Skill before delivery:
- **Chinese copy (`zh-CN` / `zh-TW`)**: load and apply `humanizer-zh`.
- **English copy**: load and apply `humanizer` (v4.0.0+).
- **Mixed-language drafts**: apply each Humanizer only to paragraphs in its own language. **Never stack both Humanizers on the same paragraph.**
- **No silent skipping**: do not skip this step claiming the draft "already sounds natural." If a sentence is already crisp and human, keep it unchanged and note why.
- **No robotic AI-speak**: eliminate empty hype words (`赋能`, `全面升级`, `无缝衔接`, `显著提升`, `生态闭环`, `delve`, `leverage`, `seamlessly`, `unlock deeper insights`, `game-changing`, `supercharge`).

### Mandatory Qualifier-Preservation Check (After Humanizer)
After polishing, re-check every **scope qualifier and negation** word-for-word against the pre-polish fact list:
- English: `only`, `not yet`, `beta`, `planned`, `may`, `internal`, `requires`, `does not`, `date TBD`.
- Chinese: `只`, `仅`, `尚未`, `暂不`, `计划`, `可能`, `内测`, `Beta`, `需要`, `日期未定`.

> Example failure to catch: changing `"only available to internal teams"` → `"available for internal testing"` drops the exclusive boundary (`only`). Fix before delivery.

### Protect author voice & ambition
- Do not flatten intentional brand voice, clear viewpoints, or strategic vision into timid bureaucratic prose — keep vision bold while keeping shipped facts and limits 100% accurate.
- Never grade copy with simulated expert panels, rubric scores, or AI-detector percentages. Hand the clean draft (and brief before/after change summary when helpful) to the human reviewer.

## 3. Upstream Open-Source Design Attributions

This Skill synthesizes battle-tested open-source Agent Skill patterns adapted to Dokki's Skill Maintenance Standard:

| Upstream Repository | Pinned Commit | License | Concepts Adopted |
| --- | --- | --- | --- |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `2bf95edb4ebd37198ab7fd18b99ba95c2145ec64` | MIT | Shared Product Marketing Context; `launch` SLC Readiness Gate, ORB channels & `shipped-changes.md` translation ("You can now ___"); `marketing-loops` Claim-Drift loop; `competitor-profiling` 3-layer Observed/Inferred/Implication discipline; `sales-enablement` 3-second battlecards & "Where We Lose" honesty |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | `9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef` | MIT | `release-notes` benefit-first transformation & categorization; `competitive-battlecard` quick comparison & win/loss structure; `gtm-motions` alignment |
| [senlindesign/product-marketing-skill](https://github.com/senlindesign/product-marketing-skill) | `main` (2026-11) | MIT | Three-phase GTM structure (Pre-launch / Launch / Post-launch) and output-language matching |

All open-source patterns were rewritten cleanly for Dokki's `instructions_only` single-package progressive-disclosure format (`SKILL.md` router + on-demand `references/`) with zero private tenant IDs, zero external API dependencies, and Dokki's claim-boundary + Humanizer guardrails.
