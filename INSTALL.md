# Installing `modern-page`

Unzip `modern_page.zip` so you have `modern-page/` with `README.md`, `SKILL.md`, and all 3,000 unit files, then add it to your tool:

## 1. Claude Code

- **Project-level**: Copy `modern-page/` into `.claude/skills/modern-page/`.
- **Global**: Copy `modern-page/` into `~/.claude/skills/modern-page/`.

## 2. OpenAI Codex CLI

- Copy `modern-page/` into `.codex/skills/modern-page/` (project) or `~/.codex/skills/modern-page/` (global).

## 3. Antigravity

- Copy `modern-page/` into `.agent/skills/modern-page/` in your workspace root.

## 4. GitHub Copilot

- Copy `modern-page/` into `.github/skills/modern-page/` and point `.github/copilot-instructions.md` to `SKILL.md` and `README.md`.

## 5. Chat-Interfaced AI Models (ChatGPT, Claude Web, Gemini Web)

- Upload `README.md`, `SKILL.md`, `references/`, and the area files you need into your Project, Gem, or Custom GPT knowledge base.
- Use `MANIFEST.md` to look up any unit by ID (`engine-0000`, `worker-0000`, `commander-0000`, `research-seo-0000`).
