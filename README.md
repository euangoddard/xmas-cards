# Christmas Cards Archive

A single-page timeline of the interactive Christmas cards I've built each year since 2014: games, quizzes, an advent calendar and more. Each entry links to the live card and its source repository.

## Tech stack

- [Astro](https://astro.build) (static output)
- [Tailwind CSS](https://tailwindcss.com) v4 via `@tailwindcss/vite`
- [Prettier](https://prettier.io) with the Astro and Tailwind plugins
- Deployed to GitHub Pages with GitHub Actions

## Project structure

```text
/
├── public/               # Card preview images (<year>.webp) and favicon
├── src/
│   ├── data/cards.ts     # The list of cards - the only file to edit each year
│   ├── pages/index.astro # The timeline page
│   └── styles/global.css # Tailwind entry point
└── .github/workflows/deploy.yml
```

## Getting started

Requires Node.js 24 (as used in CI).

```sh
npm install
npm run dev
```

The dev server runs at `http://localhost:4321`.

| Command           | Action                                  |
| :---------------- | :-------------------------------------- |
| `npm run dev`     | Start the local dev server              |
| `npm run build`   | Build the production site to `./dist/`  |
| `npm run preview` | Preview the production build locally    |
| `npm run format`  | Format the codebase with Prettier       |

## Adding a new card

1. Add a preview image to `public/` named after the year, e.g. `public/2026.webp`. A full URL also works for the `image` field if the card hosts its own.
2. Add a new entry at the **top** of the `cards` array in `src/data/cards.ts` (the list is shown newest first):

   ```ts
   {
     year: 2026,
     title: "Card title",
     synopsis: "One or two sentences describing the card.",
     image: "/2026.webp",
     link: "https://example.com/",
     githubLink: "https://github.com/euangoddard/example",
   },
   ```

3. Run `npm run format`, then commit and push to `main`.

## Deployment

Pushing to `main` triggers the **Deploy to GitHub Pages** workflow, which runs `npm ci` and `npm run build`, then publishes `./dist` using `actions/deploy-pages`. It can also be run manually via `workflow_dispatch`.
