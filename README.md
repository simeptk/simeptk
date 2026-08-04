# Portfolio site — simeptk.github.io

Personal portfolio for **Kumaran P T** — Technical Program Manager · Modernization & AI Engineering.
Built with [Astro](https://astro.build) (static, minimal JS) and deployed to **GitHub Pages**.

## Live site

➡️ https://simeptk.github.io

## Local development

```bash
npm install      # install dependencies
npm run dev      # start dev server at http://localhost:4321
npm run build    # production build into ./dist
npm run preview  # preview the production build
```

## Project structure

```
portfolio/
├─ public/
│  ├─ favicon.svg
│  └─ resume/                 # résumé PDFs linked from the site
├─ src/
│  ├─ data/profile.ts         # single source of truth (mirrors profile_data.py)
│  ├─ layouts/Base.astro      # HTML shell, fonts, meta/OG tags
│  ├─ pages/index.astro       # the one-page portfolio
│  └─ styles/global.css       # design system
├─ astro.config.mjs
└─ .github/workflows/deploy.yml
```

## Editing content

All text lives in [`src/data/profile.ts`](src/data/profile.ts). Update it there and rebuild —
the résumé generator (`scripts/profile_data.py`) uses the same content, so keep the two in sync.

## Deploying

1. Create a repo named **`simeptk.github.io`** on GitHub.
2. Push the contents of this `portfolio/` folder to the `main` branch.
3. In **Settings → Pages**, set **Source = GitHub Actions**.
4. Every push to `main` builds and publishes automatically via `.github/workflows/deploy.yml`.
