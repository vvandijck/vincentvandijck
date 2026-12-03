# vincentvandijck

Personal website of Vincent van Dijck, built with Astro.

## Stack

- **Astro 7** (static output) with TypeScript
- **Netlify** for deployment

## Prerequisites

- Node.js 24.x (see `.nvmrc`)
- Yarn 4 (via Corepack: `corepack enable`)

## Development

```bash
yarn install
yarn dev
```

The dev server runs at [http://localhost:4321](http://localhost:4321).

## Scripts

| Command          | Description                          |
| ---------------- | ------------------------------------ |
| `yarn dev`       | Start development server             |
| `yarn build`     | Build the static site to `./dist/`   |
| `yarn preview`   | Preview the production build locally |
| `yarn typecheck` | Run `astro check`                    |
| `yarn lint`      | Check formatting with Prettier       |
| `yarn lintfix`   | Fix formatting with Prettier         |

## Project structure

```text
public/           Static assets (icons, robots.txt, sitemap)
src/assets/       Images optimized at build time
src/components/   Astro components
src/layouts/      Page layout
src/pages/        File-based routes
```

## Deployment

The site deploys to Netlify as a static site. Build command and publish directory are configured in `netlify.toml`.
