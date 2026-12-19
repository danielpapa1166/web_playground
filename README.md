# web_playground

A small playground for experimenting with static webpages and automated deployment, built with [Astro](https://astro.build) and deployed to GitHub Pages.

## Pipeline

```
edit src/  →  npm run build  →  dist/ (static HTML)  →  GitHub Actions  →  GitHub Pages
```

## What does what

| Path | Purpose |
| --- | --- |
| `src/pages/` | Each file is a page/route (`index.astro` → `/`, `about.astro` → `/about`) |
| `src/layouts/Base.astro` | Shared HTML shell (head, nav) wrapped around pages via `<slot />` |
| `src/components/` | Reusable pieces (e.g. `Greeting.astro`), rendered to plain HTML at build time |
| `public/` | Files copied as-is to the output (images, favicon, ...) |
| `astro.config.mjs` | Astro settings; `site` and `base` match the GitHub Pages URL |
| `.github/workflows/deploy.yml` | On push to `main`: install, build, publish `dist/` to GitHub Pages |
| `dist/` | Build output (generated, git-ignored) |

## Local usage

Requires Node.js 18.20+ / 20.3+ / 22+.

```sh
npm install        # once
npm run dev        # dev server at http://localhost:4321/web_playground/
npm run build      # build static site into dist/
npm run preview    # serve dist/ locally
```

## Deploying

1. Push to GitHub.
2. In the repo: Settings → Pages → Source: **GitHub Actions**.
3. Push to `main`; the site appears at https://danielpapa1166.github.io/web_playground/.
