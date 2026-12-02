# ARVIS | ADA AGENT Website

The Astro marketing site for ARVIS and its upcoming ADA AGENT product. This repository contains the website, not the agent runtime.

## Local development

With Node.js and npm installed, run from the repository root:

```sh
npm ci
npm run dev
```

Open the local URL printed by Astro. Run `npm run build` to generate the static site in `dist/` and `npm run preview` to serve that build locally.

## Where to make changes

- [`src/`](src/) contains the site code; [`public/`](public/) holds static assets.
- [`astro.config.mjs`](astro.config.mjs) configures React, sitemap generation, and the public origin.
- [`package.json`](package.json) defines the commands and Astro, React, GSAP, and Lenis dependencies.

## Deploy to Vercel

Import the repository with the Astro framework preset. Use `npm run build` as the build command and `dist` as the output directory.

Set `PUBLIC_SITE_URL` to the full public origin (for example, `https://www.example.com`) to override Vercel's `VERCEL_PROJECT_PRODUCTION_URL`. The configured origin is used for the canonical URL, Open Graph URL, robots sitemap reference, and sitemap.

## Early-access status

The form is a visual preview. The submit button is disabled until a destination and API are configured; the contact section currently links to early access. A successful site build does not enable sign-ups.
