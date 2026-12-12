# Hashira (柱)

**Hashira** means *Pillars* in Japanese.

Hashira is my personal set of pillars for building software projects with AI — a clear, opinionated rulebook that defines how projects should be created, structured, and maintained.

## Purpose

When I use AI to build a project (mostly **Svelte/SvelteKit**), I want the output to be consistent, clean, and predictable — not a different structure every time.  
Hashira exists to set those expectations up front:

- **Consistent architecture** — feature-first structure, clear folder responsibilities
- **Clean code boundaries** — logic, state, UI, validation, and data access each have a place
- **Reliable quality** — TypeScript, SCSS, tests, docs, and clear definition of done
- **Less guesswork for AI** — explicit rules instead of vague preferences

## Install as AI Skills

Install with the [skills](https://skills.sh/) CLI:

```bash
# npm
npx skills add siddacool/hashira --skill hashira
npx skills add siddacool/hashira --skill hashira-svelte

# pnpm
pnpm dlx skills add siddacool/hashira --skill hashira
pnpm dlx skills add siddacool/hashira --skill hashira-svelte
```

- `hashira` = base rules (apply everywhere)
- `hashira-svelte` = Svelte/SvelteKit rules (use with `hashira`)

This installs the skills into your project (e.g. `.agents/skills/hashira/`) so compatible AI agents can follow them.

## Canonical Rules

- Base skill: [`skills/hashira/SKILL.md`](./skills/hashira/SKILL.md)
- Svelte skill: [`skills/hashira-svelte/SKILL.md`](./skills/hashira-svelte/SKILL.md)
- Agent pointer: [`AGENTS.md`](./AGENTS.md)

## Scope

Primarily designed for **SvelteKit + TypeScript** projects, but the principles can be adapted to other stacks.

---

> This README is for humans. AI agents should use the installed Hashira skill or follow [`skills/hashira/SKILL.md`](./skills/hashira/SKILL.md).
