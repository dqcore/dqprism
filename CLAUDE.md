# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

- `npm run dev` — dev server at http://localhost:3000 (Turbopack)
- `npm run build` — production build; also the main type/compile check
- `npm run start` — serve the production build
- `npm run lint` — ESLint (flat config, `eslint-config-next` core-web-vitals + typescript)
- Type-check only: `npx tsc --noEmit`

There is no test runner configured yet.

## Stack and architecture

Freshly scaffolded with create-next-app; `app/page.tsx` is still the template page.

- **Next.js 16.5 App Router** with React 19.3, TypeScript strict. Routes live in `app/`. Import alias `@/*` maps to the repo root.
- Bundled Next.js docs for this exact version are in `node_modules/next/dist/docs/` (`index.md`, `llms.txt`, `app/`, `architecture/`). Check them before using any Next API — this version differs from older releases (see AGENTS.md).
- `next.config.ts` enables:
  - `cacheComponents: true` — Cache Components / PPR model. Dynamic data access must be wrapped in `<Suspense>` or cached with `"use cache"`; route segment config like `export const dynamic` does not apply the old way. Read the cache-components docs before adding data fetching.
  - `partialPrefetching: true`
  - `experimental.agentFeedback: true` — this is why `next dev` rewrites the managed blocks in `AGENTS.md`. Commit `AGENTS.md` changes along with your work.
- **Tailwind CSS v4** is wired through a Turbopack loader (`@tailwindcss/turbopack` rule on `*.css` in `next.config.ts`), not PostCSS — there is no `postcss.config` or `tailwind.config`. Theme tokens are defined in CSS via `@theme inline` in `app/globals.css` (`--color-background`, `--color-foreground`, Geist font vars), with dark mode via `prefers-color-scheme`.
- Root layout uses the global `LayoutProps<"/">` type (generated route types) and loads Geist / Geist Mono via `next/font/google`.
