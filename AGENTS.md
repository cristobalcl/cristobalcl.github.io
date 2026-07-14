## Toolchain

- Use Node `20`. Both `README.md` and `.github/workflows/build.yml` pin Node 20.
- Prefer `npm` for install/verification. The repo also has `pnpm-lock.yaml`, but CI falls back to `npm ci` whenever `yarn.lock` is absent, so npm is the only package manager the workflow actually uses.
- Install dependencies before any verification step: `npm install` locally, `npm ci` in CI.

## Verification

- Main checks:
  - `npm run lint`
  - `npm run build`
- `npm run build` already runs `astro check` before `astro build`; there is no separate typecheck script.
- There is no test suite configured in `package.json`.
- `README.md` is stale on commands: it mentions `npm run sync` and says any package manager is fine, but the repo has no `sync` script and CI is wired around npm.

## Repo Shape

- This is a single Astro static site (`astro.config.mjs` sets `output: "static"`).
- Main app entrypoints are under `src/pages/`:
  - `index.astro` builds the homepage from content collections.
  - `blog/[...slug].astro` and `projects/[...slug].astro` generate detail pages from Astro content.
  - `rss.xml.ts` merges blog and project entries into one feed.
- Structured content lives in `src/content/` and is schema-validated in `src/content/config.ts`.
  - `blog` and `projects` entries support `draft`; page generation and listings filter drafts out.
  - `work` entries are rendered from markdown content and sorted by `dateStart`.

## Conventions

- Use the `@*` path alias from `tsconfig.json` for imports from `src/*`.
- ESLint enforces semicolons and double quotes (`.eslintrc.cjs`). Match existing style when editing.
- Tailwind is the styling path; typography plugin is enabled in `tailwind.config.mjs`.

## Deployment

- GitHub Pages deploys from pushes to `master` via `.github/workflows/build.yml`.
- The workflow calls `astro build --site <origin> --base <base_path>`, so avoid hardcoding GitHub Pages base-path assumptions in page code.
