---
name: launch-announcement
description: Turn raw pull requests, commit logs, and technical release specs into clear, customer-facing release announcements — unified changelogs, in-app notes, social launch posts, and internal team briefs. Use whenever shipping a release, feature launch, or weekly product roundup.
---

# Product Launch & Release Announcement Writer

Transform engineering output (PR titles, commits, technical specs) into honest, scannable, human-sounding release communications that lead with customer outcomes instead of internal implementation details.

## When to Use

- Writing a weekly or versioned product changelog from merged PRs
- Drafting a Tier 1/2 feature launch announcement across blog, email, and social channels
- Producing a short internal enablement brief for sales, support, and customer success

## Core Rules

1. **Outcome first, plumbing hidden.** Never expose internal refactors, migration names, feature-flag internals, or ticket IDs to customers unless the user directly experiences them.
2. **Group by user workflow, not by commit order.** Merge 10 related PRs into 1 crisp story ("Faster collaborative editing on large tables") instead of 10 fragmented bullets.
3. **One truth across channels.** Every claim must be backed by shipped behavior — never announce behind-a-flag or staging-only changes as live.
4. **Zero AI-slop hype.** Ban words like *revolutionary, game-changing, supercharge, seamless, unleash, elevate, delve*. Show what changed and why it saves time.

## Workflow

### Step 1: Triage Raw Changes
Sort every PR/commit into four buckets:
- **Headline (1–3 max)**: Meaningful new user-visible capability or workflow upgrade.
- **Improvements**: Notable speed, UX, reliability, or quality-of-life upgrades.
- **Fixes**: Customer-felt bug fixes (describe the resolved symptom, not the stack trace).
- **Drop from external notes**: Internal refactors, CI/infra tweaks, hidden dark launches, test-only changes.

### Step 2: Apply the "So What?" Rewrite
For each external item, rewrite using:
`[What you can do now / What got better] + [Concrete detail or example] + [Where to find it]`

- Bad: *"Refactored workspace skill resolver to support public GitHub repository metadata ingestion."*
- Good: *"Install public GitHub Skills directly in Skill Hub — paste any GitHub Skill URL and bind it to an Agent with pinned commit verification."*

### Step 3: Produce Matched Deliverables
Produce only the channels requested (default: Public Changelog + Short Social Post):
- **Public Changelog**: Headline summary (2–3 sentences), grouped sections (`New`, `Improved`, `Fixed`), plain language, scannable bold lead-ins.
- **Launch Social Post (X / LinkedIn)**: 1 concrete problem hook → 2–3 specific shipped capabilities → clear CTA link. No emoji clutter.
- **Internal Brief (if requested)**: What shipped, who cares, what changed in behavior/limits, 2–3 likely customer questions with short answers.

## Quality Gate Before Finishing
- Can a busy user understand the whole release in under 30 seconds?
- Did every internal-only commit stay out of the customer changelog?
- Are all version numbers, URLs, and availability boundaries accurate?
