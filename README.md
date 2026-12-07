# A Square Café & Bakery — Jaipur

Static landing page for **A Square Café & Bakery** (Bhankrota, Ajmer Highway, Jaipur).

## Structure

- `dist/index.html` — Single-file HTML, CSS, and interactive JS (menu filter, cart drawer, gallery lightbox, table booking form)
- `dist/images/` — Optimized Ultra-HD café photographs (`.webp`)
- `vercel.json` — Vercel static deployment config (`outputDirectory: "dist"`)

## Deploy to Vercel via Git

1. Create a new repository on GitHub and link it:
   ```bash
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
2. Import the repository in [Vercel](https://vercel.com/new) — Vercel automatically detects `vercel.json` and publishes `dist/`.
