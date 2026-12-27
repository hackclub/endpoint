# Endpoint

The website for Endpoint, a Hack Club YSWS. One Astro page, deployed to Vercel
from `main` of `hackclub/endpoint`. `CLAUDE.md` imports this file.

## Commands

npm only, Node 22.23.4 or newer.

```sh
npm run dev
npm run build
npm run preview
```

## Where things are

- `src/pages/index.astro`: the home page
- `src/layouts/Layout.astro` and `src/components/Footer.astro`: the head and footer every page gets
- `src/styles/global.css`: fonts, colour tokens, base styles
- `public/`: the logo and fonts, served as they are
- `assets/`: source logos, the Hack Club flag and `PALETTE.md`

## Rules

- Keep it simple. No new dependencies, files or abstractions until something needs them.
- No code comments. Write one-off values inline.
- Colours come from the tokens in `global.css`, not loose hex values.
- No em dashes in site copy. Always write "Hack Club".
- The sponsor line stays above the fold on the home page.
- The footer keeps the nonprofit line with the EIN, the fulfillment bounty link, the code of conduct, and privacy and terms.
- The logo (Eloise Dowley) and Phantom Sans are not MIT: see `THIRD_PARTY_NOTICES.md`.
- Conventional Commits. Run `npm run build` before committing.
- Ask before pushing. `main` is the live site.
