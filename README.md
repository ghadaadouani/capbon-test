# Discover Cap Bon 2028 — Static Edition

This is a fully static build of the Dcapbon 2028 React app. It no longer needs
a Node.js/Express backend, MySQL, Docker, or any server-side code — everything
that used to come from the API is now read from JSON files in `public/data/`.

## What changed (short version)

- All `fetch('/api/...')` calls now read from static JSON files under
  `public/data/` instead.
- Routing switched from `BrowserRouter` to `HashRouter` so links work on
  GitHub Pages (URLs look like `/#/tourisme/itineraires`).
- The admin dashboard (`/admin`), authentication, and every CRUD (create/
  update/delete) endpoint were removed — this is a **read-only** public site.
- The contact form no longer POSTs anywhere; submitting it opens the
  visitor's email client with the message pre-filled (`mailto:`). Swap this
  for Formspree, EmailJS, or similar if you want submissions to land
  somewhere without opening a mail app.
- `vite.config.ts` uses `base: './'` (relative asset paths) so the build
  works from any GitHub Pages URL without extra configuration.
- `package.json` no longer lists express, mysql2, better-sqlite3, multer,
  bcryptjs, jsonwebtoken, cors, or dotenv.

## Build locally

```bash
npm install
npm run build
```

The static site is generated in `dist/`. You can preview it with:

```bash
npm run preview
```

## Deploy to GitHub Pages

**Option A — one command (gh-pages package, already configured):**

1. Edit `package.json` and replace the `homepage` field with your real
   GitHub Pages URL, e.g. `https://your-username.github.io/dcapbon-2028`.
2. Push this project to a GitHub repository.
3. Run:
   ```bash
   npm run deploy
   ```
   This builds the app and pushes `dist/` to a `gh-pages` branch.
4. In your repo's Settings → Pages, set the source to the `gh-pages` branch.

**Option B — GitHub Actions (already included, `.github/workflows/deploy.yml`):**

1. Push this project to GitHub.
2. In Settings → Pages, set the source to "GitHub Actions".
3. Every push to `main` will build and deploy automatically — no local
   `npm run deploy` needed.

## Editing content

Everything under `public/data/*.json` can be edited directly (by hand or by
a future admin tool) without touching any React code:

- `public/data/products.json` — Produits phares grid
- `public/data/events.json` — Agenda / calendar
- `public/data/blog.json` — Blog / News list and article pages
- `public/data/gallery.json` — Photo gallery
- `public/data/pages/*.json` — Per-page CMS overrides (currently empty —
  see the summary for why)

## No longer required

- ❌ Node.js backend / Express server
- ❌ MySQL (or SQLite) database
- ❌ Docker
- ❌ Any environment variables

The only thing you need to build and host this project is Node.js (for
`npm run build`) and any static file host — GitHub Pages, Netlify, S3, etc.
