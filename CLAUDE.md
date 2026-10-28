# CLAUDE.md — Charcraft/Charcraft (Profile README)

## Project Overview

This is the **GitHub Profile README** repository for @Charcraft. The `README.md` here renders automatically at https://github.com/Charcraft.

## Commands

```bash
# Validate README renders correctly (local preview)
npx github-readme-preview README.md

# Run proveit capability probe (required before claiming limitations)
npx github:Charcraft/proveit probe --browser

# Update capability contract in AGENTS.md
npx github:Charcraft/proveit prompt --write AGENTS.md
```

## Development Rules

1. **Single source of truth**: `README.md` only — no build step, no framework
2. **Profile sync**: Push to `main` → updates GitHub profile within minutes
3. **Capability honesty**: Run `proveit probe` before any "I cannot" claim
4. **Agent context**: Maintain `AGENT_CONTEXT` for cross-session continuity

## Content Guidelines

- **Stack table**: Keep synchronized with actual projects (niava, proveit, tech-stack-advisor, etc.)
- **Project links**: All must point to real, accessible repos
- **Metrics**: Only claim verified numbers (stars, CI status, API connections)
- **Private repos**: Document as "(PRIVADO)" with architecture summary only

## Adding New Projects

When a new public repo is created:
1. Add entry to "Proyectos destacados" section in README.md
2. Add row to "Repos públicos vivos" table
3. Update stack table if new tech introduced
4. Run `proveit probe` and update AGENTS.md

## Agent Instructions

- Use `technical-writer` subagent for README/content changes
- Use `code-reviewer` for any structural changes
- Never modify profile README without verifying links work
- Keep tone: professional, technical, honest ("show don't tell")

## Related Repos

- **Landing page**: [CXRLOSMP-LANDING](https://github.com/Charcraft/CXRLOSMP-LANDING) (Astro + Tailwind + GSAP)
- **proveit**: [github.com/Charcraft/proveit](https://github.com/Charcraft/proveit)
- **tech-stack-advisor**: [github.com/Charcraft/tech-stack-advisor](https://github.com/Charcraft/tech-stack-advisor)
- **niava**: [github.com/Charcraft/niava](https://github.com/Charcraft/niava) (pending public)
- **faceless-factory**: [github.com/Charcraft/faceless-factory](https://github.com/Charcraft/faceless-factory) (pending public)

## Notes

- This repo has no CI/CD — GitHub renders README.md directly
- All badges in README must link to real services
- Contact info: charcraftycarlos@gmail.com