# AGENTS.md — Endpoint

Guidance for coding agents working in this repository. `CLAUDE.md` imports this file.

## Project

- **Endpoint** — a website built with **Astro 7** (minimal template, TypeScript, no UI framework unless added deliberately).
- Repo: `hackclub/endpoint`. Main branch: `main`. Pushing to `main` deploys to Vercel.
- Package manager: **npm** (`package-lock.json` is committed). Do not switch to pnpm/yarn/bun.
- Node: `>=22.23.4`.

## Commands

```sh
npm run dev       # dev server
npm run build     # production build to dist/
npm run preview   # preview the production build
npm run astro -- <args>
```

When starting the dev server from an agent session, use background mode
(`astro dev --background`); manage it with `astro dev stop|status|logs`.

## Layout

```
assets/            brand assets + palette docs (not served publicly)
  logo.png         main logo, no padding (662x343)
  logo-padded.png  main logo with padding (827x534)
  PALETTE.md       colour palette reference
  palette.html     click-to-copy swatch page (open in a browser)
public/            static files copied as-is (logo, fonts, robots.txt)
src/layouts/       Layout.astro: <head>, global styles and the footer
src/components/    Footer.astro: the footer every page gets
src/pages/         Astro pages and routes (wrap each in Layout)
src/styles/        global.css: fonts, colour tokens, base styles
astro.config.mjs   Astro config
```

## YSWS site rules

Hack Club expects a few things on every YSWS site. Keep them when editing:

- **Sponsor above the fold.** The home page hero names the HQ sponsor
  (`src/pages/index.astro`). It must be visible without scrolling.
- **Footer** (`src/components/Footer.astro`, on every page via the layout) keeps:
  - the nonprofit line: "Hack Club is a 501(c)(3) nonprofit (EIN: 81-2908499)"
  - a link to the fulfillment bounty: `https://forms.hackclub.com/bounty`
  - links to Hack Club, the code of conduct, and privacy and terms
- No separate credits page. Credits live in the footer as plain names.
- **Artwork notice.** Eloise Dowley's rights notice ("All rights reserved.
  Text and data mining and AI training prohibited.") stays out of the footer,
  where it reads as covering the whole site. It lives in the logo's alt text,
  the README and `THIRD_PARTY_NOTICES.md`, and goes on promo material.

## Brand

- **Logo:** `assets/logo.png` (tight) and `assets/logo-padded.png` (with clear space).
  Artwork by Eloise Dowley, all rights reserved and not MIT-licensed: see
  `THIRD_PARTY_NOTICES.md`. Do not feed it to image models or training sets.
- **Font:** Phantom Sans 0.8 (Hack Club's brand typeface), self-hosted in
  `public/fonts/phantom-sans/`, loaded via `src/styles/global.css` and applied
  to everything through `--font-sans`. It is commercial/proprietary, not
  MIT-licensed: see `public/fonts/phantom-sans/LICENSE.txt` and
  `THIRD_PARTY_NOTICES.md`.
- **Palette** (deep navy to pale grey-blue):

  | Hex | Name |
  | --- | ---- |
  | `#092E5C` | Navy 900 — primary brand / hero |
  | `#0E2A51` | Navy 800 — secondary dark surface |
  | `#3E5574` | Slate 600 — mid-dark UI, borders |
  | `#657790` | Slate 500 — secondary text, icons |
  | `#8492A6` | Slate 400 — muted text, dividers |
  | `#9DA8B8` | Slate 300 — subtle backgrounds, disabled |
  | `#B1B9C6` | Slate 200 — page background, card tints |

  Full details in `assets/PALETTE.md`. Keep colours in one place (CSS custom
  properties) rather than scattering hex values through components.

## Conventions

- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `style:`, `test:`), scope optional e.g. `chore(assets): ...`.
- **Push to `main`** once work is verified (build passes).
- **Images:** keep source logos in `assets/`; copy to `public/` (or import from `src/`) only what the site actually serves.
- **No em dashes** in user-facing copy.
- Keep dependencies minimal; add integrations only when needed.

## Allowed work

Unless told otherwise, agents may edit source files, run `npm run build` /
`npm run dev`, commit, and push to `main`.
