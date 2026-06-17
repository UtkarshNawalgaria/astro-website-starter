# Astro Website Starter

A production-ready Astro 6.x starter template with a Vercel-inspired design system and pre-configured Claude Code skills for AI-assisted development.

## What's included

- **Astro 6.x** with strict TypeScript
- **Vercel-inspired design system** (`DESIGN.md`) — full color palette, typography scale, spacing, and motion specs
- **Claude Code skills** pre-installed:
  - [`tailwind-4-docs`](https://github.com/Lombiq/Tailwind-Agent-Skills) — Tailwind CSS v4 official docs
  - [`web-design-guidelines`](https://github.com/nexu-io/open-design) — Vercel engineering team's design standards

## Use this template

### Via Claude Code skill (recommended)

If you have the `init-website` skill installed:

```
/init-website my-project
```

### Via GitHub CLI

```sh
gh repo create my-project --template UtkarshNawalgaria/astro-website-starter --clone
cd my-project
npm install
```

### Manual clone

```sh
git clone https://github.com/UtkarshNawalgaria/astro-website-starter my-project
cd my-project
rm -rf .git && git init
npm install
```

## Commands

```sh
npm run dev       # Start dev server at localhost:4321
npm run build     # Build for production
npm run preview   # Preview production build
```

## Project structure

```
src/
  assets/        — SVGs and static images
  components/    — Reusable Astro components
  layouts/       — Page layout wrappers
  pages/         — File-based routes
public/          — Static assets (favicon, fonts, etc.)
DESIGN.md        — Design system specification
CLAUDE.md        — Claude Code project instructions
skills-lock.json — Installed Claude Code skills
```

## Design system

Open `DESIGN.md` for the complete design specification including colors, typography, spacing, shadows, and motion. This file is the source of truth for all visual decisions in the project.

## Claude Code skills setup

The `tailwind-4-docs` skill requires a one-time initialization to download the docs snapshot:

```sh
python .claude/skills/tailwind-4-docs/scripts/sync_tailwind_docs.py --accept-docs-license
```

## Requirements

- Node.js >=22.12.0
- npm
