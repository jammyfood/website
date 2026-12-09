# Jamily Lee — Music Education Portfolio

A four-tab Astro portfolio: **About me**, **Philosophy**, **Resume**, and **Lesson plans**. The lesson collection provides direct downloads of two original Word lesson plans.

## Run locally

Use a recent Node.js 22 LTS release (22.19 or newer is recommended for the locked dependencies).

```bash
npm ci
npm run dev
```

To create and preview the production site:

```bash
npm run build
npm run preview
```

## Update an existing checkout

This is a complete replacement source archive, not an incremental patch. Extract it to a new directory, or back up/commit your existing work and remove the obsolete files before extracting over your checkout. In particular, ZIP extraction does not delete files that are absent from the new archive.

From the root of the existing checkout, after backing it up:

```bash
rm -rf src/pages/old public/old src/layouts/LegacyLayout.astro src/styles/legacy.css src/pages/matcha-maker.astro
rm -f src/components/GluckFeature.astro src/components/Matcha.astro src/components/SeasonalFlowers.astro src/components/Strawberry.astro
rm -f public/grocery-note.webp public/jamily-note.jpg public/melon-note.webp public/pizza-note.webp public/strawberry-matcha.png local-preview-do-not-package.html
rm -f 'src/pages/lesson-plans/[slug].astro' src/data/lesson-plans.json
unzip -o ~/Downloads/jamily-lee-simple-lesson-plans.zip -d .
npm ci
npm run build
```

Commit the updated files **and deletions** and push to `main` to publish through the existing GitHub Pages workflow. The custom domain and deployment configuration are unchanged.

The original Word lesson plans are stored in `public/lesson-plans/` and linked from `src/pages/lesson-plans.astro`.
