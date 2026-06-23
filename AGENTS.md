# AGENTS.md

> Operational instructions for AI agents and devs working on this repo.

## Commands
- `bun run dev` — Start Astro dev server
- `bun run build` — Build production site to ./dist/
- `bun run preview` — Preview production build locally
- `bunx astro check` — Type-check the project
- `bunx astro add <integration>` — Add an Astro integration

## Project
- Astro 6 + Tailwind CSS + Bun
- Run everything with bun, never npm/node
- Config in astro.config.mjs, tailwind config in src/styles/global.css via @theme
- Colors and brand identity defined in design-system/MASTER.md

## Conventions
- **Language rule: English only.** All code, comments, variables, types, functions, file content, UI copy, and documentation are in English. No Spanish, no other languages.
- TypeScript strict mode (extends astro/tsconfigs/strict)
- Use React islands inside Astro, not Next.js
- State management: nanostores with localStorage persistence (see src/lib mock stores)
- Currency: MXN cents (integers, divide by 100 only at display)
- Dates: ISO strings (YYYY-MM-DD)
- Indentation: 2 spaces
- Quotes: single quotes for strings
- Semicolons: always at the end of statements
- Trailing commas: yes on multiline objects/imports

## Mock mode
- Profile switcher at top-right of /cuenta, /admin, /dev pages
- 3 seed profiles: visitor, maria (Catador rank), diego (Icónico rank, admin)
- Cart persists in localStorage with key `iconico-cart`
- Profile persists in localStorage with key `iconico-mock-profile`
- State changes inside mock (redeems, subscription pauses) live in memory only — reload resets

## Workflow
- `main` branch is the only protected branch
- Every commit lives in its own feature branch (feat/, docs/, fix/, refactor/)
- Push feature branches to origin for backup
- Run `git fetch origin main` before creating a new feature branch
- Merge to main with `--no-ff` for traceability
- Delete branches after merge (local + remote)

## Anti-patterns (Do NOT)
- Emojis as icons (use Lucide SVG)
- Dark mode (brand is light-only, except shop experto mode inversion in /tienda)
- AI purple/pink gradients
- Generative stock imagery
- Inline styles when a Tailwind class exists
- Spanish (or any non-English) text anywhere in code, comments, or UI
