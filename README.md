# Astro Landing Page

A clean, minimal business landing page built with [Astro](https://astro.build).

## Run it

```bash
npm install
npm run dev      # local dev server at http://localhost:4321
npm run build    # production build into ./dist
npm run preview  # preview the production build
```

## Customize

- Brand name, nav links: `src/components/Header.astro` and `Footer.astro`
- Headline and intro: `src/components/Hero.astro`
- Services, pricing, FAQ: the arrays at the top of each component in `src/components/`
- Contact form: set `formAction` in `src/components/Contact.astro` to your form service URL
- Colors, fonts, spacing: CSS variables in `src/styles/global.css`
- Page title and description: `src/pages/index.astro` and `src/layouts/Layout.astro`

## Deploy

Run `npm run build` and upload the `dist` folder to any static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages).
