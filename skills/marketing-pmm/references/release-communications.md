# Release Communications (From Shipped Releases to Customer Updates)

Use this guide to turn engineering release packs, merged PRs, or multi-release windows (such as weekly updates) into clear, truthful, customer-ready communications.

## 1. Gather verified release inputs

Collect authoritative facts for the target window (e.g., last 7 days or `vX.Y.0 .. vX.Z.0`):
- **Release packs / Release records** from R&D (preferred source of truth over raw commit lists).
- **Production verification status**: confirm the target release actually deployed to Production (not merely merged to staging).
- **Feature-flag & rollout state**: explicitly separate:
  - **Live for all users** → eligible for public release notes.
  - **Behind a feature flag / allowlist / internal beta** → **DO NOT** announce publicly as live (omit from public changelog; optionally note in internal-only brief as `Gated / Not Live`).
  - **Separate client train** (Desktop app, Mobile app, Self-hosted) → label the required client version (e.g., "requires Desktop 0.3.10+") or exclude until that client ships.
- **User-facing side effects / required actions**: migrations, reconnects (e.g., reconnecting an external calendar), permission tightenings, deprecations. Never hide required user action.

## 2. Translate engineering changes into user outcomes

Before drafting any announcement, run every shipped item through the **Customer Visibility Test**:

> Complete one sentence: **"You can now ___"** or **"___ no longer ___."**

- If you cannot truthfully complete that sentence for a customer, **drop the item** from external notes (refactors, CI/test fixes, internal debt, invisible infra changes stay out of customer copy).
- Replace internal jargon with plain user language:
  - No PR numbers, Git SHAs, SQL/RPC names, table names, feature-flag keys, or internal codenames.
  - Lead with the user outcome, then the concrete mechanism.
  - Example:
    - *Engineering*: "Added member-scoped team calendar RBAC with transactional last-admin lock."
    - *Customer*: "Team calendars now let you share with specific teammates or the whole org, assign Viewer/Editor/Admin roles, and prevent accidentally removing the last admin."

## 3. Classify into launch tiers

| Tier | Criteria | Recommended Output |
| --- | --- | --- |
| **Major** | New flagship capability, major workflow unlock, pricing/plan change, or 3+ related medium upgrades forming one coherent story | Weekly Changelog + Short Broadcast + Sales Release Brief + Launch GTM / Blog / Email candidate |
| **Medium** | Notable UX upgrade, new integration, tangible speed improvement, or important security/isolation improvement | Weekly Changelog + Short Broadcast + Sales Release Brief (if buyer-relevant) |
| **Minor** | Bug fixes, layout polish, edge-case hardening | Batched in Weekly Changelog only |

## 4. Standard output formats (produce only what the task requests)

### A. Short Broadcast (One Phone Screen — Community / Slack / WeChat / In-app)
- Target length: **~200–350 Chinese chars** or **120–180 English words**.
- 4–6 punchy bullets grouped by user theme (bold lead-in + 1 concise sentence).
- Put any **required user action** explicitly at the end in 1 clear line.

### B. Weekly Update / Full Changelog (Web / Newsletter / Multilingual)
Follow a clean, scannable structure (supports EN / zh-CN / zh-TW as separate native passes, not literal machine translation):
1. **Intro**: date window + release count + plain 1-sentence summary.
2. **Highlights (本周重点 / Highlights)**: top 3–5 user-impacting outcomes.
3. **Feedback Resolved (你们反馈的问题 / From Your Feedback)** *(include only when verified customer feedback items closed in this window)*: table of `Reported Issue | What Changed | Live Date`.
4. **Updates by Product Area (各功能的改进 / Improvements by Area)**: grouped cleanly by module (Docs, Tables, Calendar, Agents, Connect, Admin, Mobile, etc.) using Keep-a-Changelog clarity (Added / Improved / Fixed).
5. **For Admins / Security (给组织管理员 / For Admins)** *(when relevant)*: org-level settings, isolation, audit, or permission changes.
6. **Action Needed (需要你做的 / Action Required)** *(omit if none)*: concrete steps users or admins must take.

### C. Sales-Citable Release Brief (Internal — AE / FDE / Customer Success)
- **What you can say to prospects today** (approved claims + 1-line demo path).
- **What NOT to promise yet** (gated flags, pending mobile/desktop builds, known limits).
- **Existing customer watch-outs** (behavior changes or reconnect steps CSMs/FDEs should proactively mention).

### D. Help Docs & Claim-Drift Handoff
- List the exact Help/Docs pages that need updates and hand off to [Claim-Drift Audit](claim-drift-audit.md) when any shipped change alters limits, UI paths, pricing, or competitor comparisons.

## 5. Mandatory pre-delivery check

1. Run [Claim Boundary and Humanizer](claim-boundary-and-humanizer.md) on every external-facing draft.
2. Confirm **0 gated/unshipped features** leaked into external copy.
3. Confirm **0 internal identifiers** (PR `#`, SHA, table/RPC/flag names) remain in external copy.
4. Stage drafts for human approval — never auto-publish.
