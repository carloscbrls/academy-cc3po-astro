# CC3PO Academy — Applied AI & Automation Lab

The website for the **CC3PO Applied AI & Automation Lab**: hands-on AI training for small businesses and nonprofits in California's Central Valley, launching January 2027.

**Live at [academy.cc3po.com](https://academy.cc3po.com)**

## What's here

- **Two tracks** — Builder and Operator (`src/pages/tracks/`)
- **Cohort and application pages** — cohort overview, apply, demo day, partners
- **Full Spanish mirror** — every core page also lives under `src/pages/es/`, because the Central Valley audience is bilingual and the Lab's materials are too
- Code of conduct, privacy, and application success pages

## Stack

- Astro 4 (static site) with `@astrojs/sitemap`
- Node 20

## Develop

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

CI runs the build on every push and pull request to `main`. Netlify configuration lives in `netlify.toml`.

## Status

Pre-launch. The Lab opens January 2027; this site is its front door and application surface.

## License

MIT © CC3PO LLC
