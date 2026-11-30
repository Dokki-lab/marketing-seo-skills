---
name: launch-announcement
description: Turn pull requests, commit logs, and engineering specs into plain-language customer changelogs, launch emails, social posts, and short internal team briefs. Use when shipping a release or weekly product update.
---

# Product Launch & Release Announcement Writer

Turn engineering diffs into short, readable release notes that focus on what changed for the user instead of how the code was refactored.

## When to Use

- Writing a versioned or weekly changelog from merged PRs
- Drafting a feature launch post across blog, email, and social channels
- Summarizing a release for sales, support, and customer success

## Core Rules

1. **Lead with user outcomes, hide internal plumbing.** Leave out refactors, migration filenames, feature-flag plumbing, and internal ticket IDs unless users feel the change directly.
2. **Group by workflow, not commit order.** Roll 10 related PRs into 1 clear update ("Faster editing on large tables") instead of 10 tiny bullets.
3. **Only announce what is live.** Never describe staged, behind-a-flag, or desktop-only changes as available to everyone without stating the exact scope.
4. **Cut AI buzzwords.** Ban *revolutionary, game-changing, supercharge, seamless, unleash, elevate, delve, empower*. State what changed and why it matters.

## Workflow

### 1. Sort the Raw Changes
Split every PR or commit into four buckets:
- **Headlines (1–3 max)**: new user-visible capabilities worth opening with.
- **Improvements**: faster workflows, UX polish, or reliability gains users will notice.
- **Fixes**: bugs users actually hit (describe the symptom that is gone, not the stack trace).
- **Drop**: internal refactors, CI/infra chores, test-only PRs, dark launches.

### 2. Rewrite Each Item for the Reader
Follow a simple pattern: what you can do now + one concrete detail + where to find it.

- Weak: *"Refactored workspace skill resolver to support public GitHub repository metadata ingestion."*
- Better: *"Install public GitHub Skills directly in Skill Hub: paste any GitHub Skill URL and attach it to an Agent with pinned commit checks."*

### 3. Write Only the Requested Channels
Default to a **Public Changelog** + a short **Social Post** unless asked for more:
- **Public Changelog**: 2–3 sentence summary at the top, then grouped bullets (`New`, `Improved`, `Fixed`) with bold lead-ins.
- **Social Post (X / LinkedIn)**: one concrete problem up front, 2–3 shipped specifics, and a direct link. Skip emoji walls.
- **Internal Brief (on request)**: what shipped, who cares, any behavior or limit changes, and 2–3 likely customer questions with short answers.

## Final Check
- Can a busy user scan the whole release in under 30 seconds?
- Are all internal-only commits out of the customer changelog?
- Are version numbers, URLs, and availability scopes exact?
