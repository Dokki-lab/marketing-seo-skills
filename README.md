# Marketing, PMM, SEO & GEO Agent Skills

Plain-Markdown Agent Skills for product marketing, technical SEO audits, AI search (GEO) checks, and release announcements. No opaque scripts: you can read every instruction before giving it to an agent.

Works with **Dokki Skill Hub**, **Claude Code**, **OpenAI Codex**, **Cursor**, **OpenClaw**, **Gemini CLI**, and **Antigravity**.

Browse online with pinned commit provenance: [dokki.one/skills/category/marketing](https://dokki.one/skills/category/marketing)

## Skills

| Skill | Source | What it handles | Dokki Skill Hub |
|---|---|---|---|
| **marketing-pmm** | [`skills/marketing-pmm/SKILL.md`](skills/marketing-pmm/SKILL.md) | Positioning docs, launch plans, release notes, claim-drift checks, and sales battlecards | [View](https://dokki.one/skills/Dokki-lab/marketing-seo-skills/skills/marketing-pmm) |
| **seo-content-audit** | [`skills/seo-content-audit/SKILL.md`](skills/seo-content-audit/SKILL.md) | Crawl/canonical checks, search-intent mismatch, internal linking, and cannibalization audits | [View](https://dokki.one/skills/Dokki-lab/marketing-seo-skills/skills/seo-content-audit) |
| **geo-ai-visibility** | [`skills/geo-ai-visibility/SKILL.md`](skills/geo-ai-visibility/SKILL.md) | Prompt panels for AI answer engines, entity clarity checks, and citation-gap fixes | [View](https://dokki.one/skills/Dokki-lab/marketing-seo-skills/skills/geo-ai-visibility) |
| **launch-announcement** | [`skills/launch-announcement/SKILL.md`](skills/launch-announcement/SKILL.md) | Turns PR lists and commit logs into plain-language changelogs, launch posts, and team briefs | [View](https://dokki.one/skills/Dokki-lab/marketing-seo-skills/skills/launch-announcement) |

## Install

### Dokki Skill Hub
Open **Workspace → Agents → Skills** in [Dokki](https://dokki.one/skills/category/marketing), pick **Install from GitHub**, and paste any skill folder URL, for example:
`https://github.com/Dokki-lab/marketing-seo-skills/tree/main/skills/seo-content-audit`

### Claude Code / Codex / Cursor
```bash
git clone https://github.com/Dokki-lab/marketing-seo-skills.git /tmp/marketing-seo-skills
cp -r /tmp/marketing-seo-skills/skills/* ~/.claude/skills/
```
For project-level installs, copy any `skills/<name>/` folder into `.agents/skills/`, `.claude/skills/`, or `.cursor/skills/`.

## More Dokki Skill Repositories
- [Dokki-lab/community-skills](https://github.com/Dokki-lab/community-skills) — Index of Dokki public skills and contributor guide
- [Dokki-lab/writing-research-skills](https://github.com/Dokki-lab/writing-research-skills) — Anti-AI-slop editing (EN/ZH), research briefs, executive memos
- [Dokki-lab/context-token-skills](https://github.com/Dokki-lab/context-token-skills) — Token discipline, diff-first code review, context hygiene
- [Dokki-lab/dokki-slides](https://github.com/Dokki-lab/dokki-slides) — Slide decks, HTML previews, and editable PPTX export
- [Dokki-lab/dokki-charts](https://github.com/Dokki-lab/dokki-charts) — Interactive HTML and SVG charts

## License
MIT. See [LICENSE](LICENSE).
