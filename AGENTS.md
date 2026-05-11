# zapping-zero

Minimal Astro 6 starter project (static site). Node.js >=22.12.0 required.

## Commands

- `npm run dev` — Start dev server at `localhost:4321`
- `npm run build` — Build to `./dist/`
- `npm run preview` — Preview built site locally
- `npm run astro -- sync` — Regenerate Astro type definitions (run after adding integrations or content collections)
- `npm run astro -- check` — Type-check the project

## Project structure

- `src/pages/` — Routes (filename = URL path)
- `src/components/` — Astro components
- `src/layouts/` — Layout wrappers
- `public/` — Static assets (copied as-is to build output)
- `astro.config.mjs` — Astro configuration

## Notes

- Config is minimal (`astro.config.mjs` is nearly empty); add `site` URL for sitemaps/canonical URLs before deploying.
- No test framework or lint tooling is configured. Integrate `npm run astro -- check` into any pre-build checks if needed.
- Skills are available in `.agents/skills/` (astro, frontend-design, seo, accessibility). Load with the `skill` tool when relevant.