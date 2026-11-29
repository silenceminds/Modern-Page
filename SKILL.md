---
name: modern-page
description: Build clean 2D and 3D web pages using the Modern Page 3,000-unit system (200 planners, 1,800 builders, 500 1:4 leads, and 500 plain-language SEO writers) with shared code reuse and zero AI buzzwords.
---
# modern-page

Main entry point for Modern Page. Every unit has its own `SKILL.md` and clear links to its planner, lead, and peers.

## Layout

- `README.md` - Plain overview of Modern Page and how the 3,000 units fit together.
- `01-engine-planners/` - 200 behind-the-scenes Planner `SKILL.md` units across 10 areas.
- `02-domain-workers/` - 1,800 Builder `SKILL.md` units across 18 web areas (100 per area).
- `03-commanders-1-to-4/` - 500 Lead `SKILL.md` units overseeing all 2,000 planners and builders in a strict 1:4 ratio.
- `04-research-seo-antislop/` - 500 Research, Plain-Language, and Real-Time SEO `SKILL.md` units.
- `references/` - Shared code registry, 4-step build flow, and buzzword replacement table.
- `MANIFEST.md` - Index of all 3,000 `SKILL.md` paths.
- `INSTALL.md` - Setup steps for Claude Code, OpenAI Codex, Antigravity, GitHub Copilot, and chat AI tools.

## Core Rules

1. **Reuse Shared Parts**: Check `references/canonical-registry-and-dedup.md` before creating any file. Reuse `module.<domain>.core` whenever a rule already exists.
2. **1:4 Lead Ratio**: Every 4 planners or builders report to 1 lead (`500 x 4 = 2,000`).
3. **Plain Human Words**: Strip buzzwords (including "modular", "synergy", "paradigm", "cutting-edge", "seamless", "leverage") using `references/buzzword-replacement-table.md`.
4. **Real Search Terms**: Write titles, headings, and descriptions around real questions people search for in search engines and AI tools.
