---
name: marketing-pmm
description: Product Marketing (PMM) workflow for positioning docs, customer-facing release notes, post-release claim-drift audits, launch GTM plans, competitive intelligence, and sales enablement. Use when turning shipped engineering work into market messaging, planning a launch, updating battlecards, or checking website claims against what actually shipped.
metadata:
  version: "1.0.0"
---

# Product Marketing (PMM)

Turn shipped product work into clear positioning, release announcements, launch plans, and sales collateral. Keep claims grounded in what is actually live, hide internal plumbing, and cut AI-sounding fluff before anything goes to a customer.

In Dokki, read a reference file with `skill_read` using this Skill's resource ID and the relative path below. Load only the stage(s) you need for the current task.

## Start from verified product truth

1. **Read current company context first**: check the organization's Marketing Context / Value Proposition doc, Brand Voice reference, Capability Audit / Release Packs, and any prior Human Feedback log before asking questions. Ask only for missing inputs that change the output.
2. **Verify shipped status before promising anything**: separate what is **live for all users today**, what is **behind a feature flag / allowlist / beta**, what ships on a **separate client train** (Desktop, Mobile, Self-host), and what is **planned / hypothesis**. Never market gated or unshipped capabilities as live.
3. **Respect organizational boundaries**:
   - **R&D / Release Owner** owns technical release truth (what shipped, migrations, feature flags, breaking side effects).
   - **PMM (this Skill)** translates verified releases into positioning, release announcements, launch GTM plans, competitive battlecards, sales collateral, and post-release claim-drift checks.
   - **CMO / Brand** owns overarching brand direction and campaign strategy; **Docs / Help** owns full how-to manuals. Hand off instead of duplicating their docs.

## Select the stage

| Situation | Reference |
| --- | --- |
| Build or update the shared Product Marketing Context, ICP, positioning, or messaging hierarchy | [Context and Positioning](references/context-and-positioning.md) |
| Turn shipped releases, PRs, or weekly updates into customer-facing changelogs, broadcasts, or sales release briefs | [Release Communications](references/release-communications.md) |
| Audit website pages, pricing, docs, or decks for claims newly contradicted by a release | [Claim-Drift Audit](references/claim-drift-audit.md) |
| Plan a major feature or product launch (SLC readiness gate, ORB channels, phased GTM checklist) | [Launch GTM](references/launch-gtm.md) |
| Build dated competitor profiles, sales battlecards, one-pagers, buyer-typed decks, or objection libraries | [Competitive and Sales Enablement](references/competitive-and-sales-enablement.md) |
| Enforce claim boundaries, run the mandatory Humanizer pass, verify scope qualifiers, and review upstream attributions | [Claim Boundary and Humanizer](references/claim-boundary-and-humanizer.md) |

## Non-negotiable gates

- **Draft, never auto-publish**: stage all release notes, blog/social drafts, emails, battlecards, and website copy updates for human approval. Never publish externally, send mass communications, alter live pricing/site copy, or overwrite approved positioning without explicit authorization.
- **Zero fabricated proof**: never invent customer quotes, adoption metrics, speedups, ROI percentages, or competitor motives. Use only sourced, dated facts; label inferences and hypotheses explicitly.
- **Mandatory Humanizer pass on all external copy**: every user-facing or customer-facing draft (changelogs, announcements, one-pagers, headlines, CTAs, emails, social posts, deck copy) must follow [Claim Boundary and Humanizer](references/claim-boundary-and-humanizer.md). Use the matching language Humanizer (`humanizer` for English, `humanizer-zh` for Chinese; never stack both on the same paragraph) and verify every scope qualifier (`only`, `not yet`, `beta`, `planned`, `may`, `只/仅/尚未/计划/可能`) survived intact.
- **Human judges taste; AI verifies truth**: never self-grade copy with simulated expert panels or AI-naturalness scores. Report factual verification, source links, and open gaps plainly, then let the human reviewer judge quality and persuasion.
