# AGENTS.md

> Instrucciones operativas para AI agents y devs que trabajen en este repo.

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
- TypeScript strict mode (extends astro/tsconfigs/strict)
- Use React islands inside Astro, not Next.js
- State management: nanostores with localStorage persistence (see src/lib mock stores)
- Currency: MXN cents (integers, divide by 100 only at display)
- Dates: ISO strings (YYYY-MM-DD)
- All UI copy in Spanish, code/comments in English

## Mock mode
- Profile switcher at top-right of /cuenta, /admin, /dev pages
- 3 seed profiles: visitante, maria (Catador), diego (Icónico admin)
- Cart persists in localStorage with key `iconico-cart`
- Profile persists in localStorage with key `iconico-mock-profile`
- State changes inside mock (redeems, sub pauses) live in memory only — reload resets

## Workflow
- main branch is the only protected branch
- Every commit lives in its own feature branch (feat/, docs/, fix/, refactor/)
- Push feature branches to origin for backup
- Merge to main with `--no-ff` for traceability
- Delete branches after merge (local + remote)

## Anti-patterns (Do NOT)
- Emojis as icons (use Lucide SVG)
- Dark mode (brand is light-only, except shop experto mode inversion)
- AI purple/pink gradients
- Generative stock imagery
- Inline styles when Tailwind class exists
