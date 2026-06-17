# Astro Website Starter

Astro 6.x website template with a Vercel-inspired design system and pre-installed Claude Code skills.

## Stack

- **Framework**: Astro 6.x
- **Node**: >=22.12.0
- **Dev server**: `npm run dev` → localhost:4321

## Commands

| Command | Action |
|---|---|
| `npm run dev` | Start dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |

## Skills

Two Claude Code skills are pre-installed in `.claude/skills/`:

- **`tailwind-4-docs`** — Tailwind CSS v4 official docs snapshot and guidance. Initialize once before use:
  ```
  python .claude/skills/tailwind-4-docs/scripts/sync_tailwind_docs.py --accept-docs-license
  ```
- **`web-design-guidelines`** — Vercel engineering team's design standards for layout, typography, color, motion, and accessibility.

## Design System

`DESIGN.md` is the project's design specification — a Vercel-inspired system covering colors, typography, spacing, motion, and component patterns. Consult it before making any styling decisions.

## Project Structure

```
src/
  assets/      — SVGs and static images
  components/  — Reusable Astro components
  layouts/     — Page layout wrappers (Layout.astro is the base shell)
  pages/       — File-based routes (index.astro = homepage)
public/        — Static assets served as-is (favicon, fonts, etc.)
DESIGN.md      — Design system specification
skills-lock.json — Tracks installed Claude Code skills
```

## Working conventions

- Replace the default `Welcome.astro` starter content with your own components.
- `Layout.astro` is the HTML shell — update the `<title>` and add global styles/fonts there.
- Follow `DESIGN.md` for all color, type, and spacing decisions.
- Use the `tailwind-4-docs` skill when adding Tailwind utilities (invoke it via `/tailwind-4-docs`).
- Use the `web-design-guidelines` skill when making layout or UX decisions.
