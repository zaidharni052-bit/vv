# SOVRAN Menswear

Modern luxury menswear storefront built with **React 19**, **Vite 8**, **TypeScript**, and **Tailwind CSS v4**, configured for GitHub Pages deployment at:

**https://zaidharni052-bit.github.io/zz/**

## Scripts

- `npm run dev` — Start local Vite dev server on port `3000` (uses `/` base path)
- `npm run build` — Build production bundle in `dist/` with `base: '/zz/'`
- `npm run build:pages` — Explicit GitHub Pages build (`VITE_BASE_PATH=/zz/`)
- `npm run build:root` — Root-domain build override (`VITE_BASE_PATH=/`)
- `npm run preview` — Preview the production build on port `4173`
- `npm run lint` — Type-check with `tsc --noEmit`
- `npm test` — Run unit tests for cart, filtering, and validation logic

## Project Structure

```text
.
├── .github/workflows/deploy.yml   # Automated GitHub Pages build & deploy
├── public/.nojekyll               # Disables Jekyll processing on GitHub Pages
├── index.html                     # Relative entry script & inline SVG favicon
├── package.json                   # Scripts & homepage config
├── tsconfig.json                  # TypeScript bundler configuration
├── vite.config.ts                 # base '/zz/' + Tailwind v4 + SPA fallback plugin
└── src/
    ├── assets/images/             # Studio photography copied to dist/src/assets/
    ├── components/                # Modular UI sections, header, modal, cart drawer
    ├── data/catalog.ts            # BASE_URL-aware asset paths & catalog data
    ├── hooks/useScrollReveal.ts   # Compositor-only scroll animations
    ├── utils/cart.ts              # Pure cart, filter, sort & validation logic
    ├── utils/cart.test.ts         # Node test runner unit tests
    ├── App.tsx                    # Main storefront state & localStorage persistence
    ├── index.css                  # Tailwind v4 theme & animations
    ├── main.tsx                   # React root mount
    └── types.ts                   # Shared TypeScript interfaces
```

## First-Time GitHub Pages Setup

1. Push this repository to the `main` branch of `https://github.com/zaidharni052-bit/zz`.
2. Open **Repository Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. The workflow in `.github/workflows/deploy.yml` runs automatically on every push to `main` and publishes `dist/` (including `.nojekyll`, `404.html`, and all `/zz/`-prefixed assets) to `https://zaidharni052-bit.github.io/zz/`.
