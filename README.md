<p align="center">
  <img src="assets/logo-padded.png" alt="Endpoint logo. Artwork © 2026 Eloise Dowley. All rights reserved. Text and data mining and AI training prohibited." width="420" />
</p>

# Endpoint

Endpoint is a Hack Club YSWS about building APIs, coming to a club near you.
This repository is its website:
[endpoint.hackclub.com](https://endpoint.hackclub.com).

## Development

The site is built with [Astro](https://astro.build/) and needs Node 22.23.4
or newer.

```sh
npm install
npm run dev       # dev server
npm run build     # production build to dist/
npm run preview   # serve the production build
```

Pushing to `main` deploys to Vercel.

## Layout

| Path | What it holds |
| ---- | ------------- |
| `assets/` | Source logo files and the colour palette reference |
| `public/` | Files served as they are: logo, fonts, `robots.txt` |
| `src/pages/` | Pages |
| `src/layouts/`, `src/components/` | The shared layout and footer |
| `src/styles/global.css` | Fonts, colour tokens and base styles |

Conventions for contributors and coding agents are in [AGENTS.md](AGENTS.md).

## Credits

Made by [Jacob Navaratne](https://jacob.navaratne.uk/) and
[Freddie Yershon](https://freddieyershon.co.uk/). Artwork by
[Eloise Dowley](https://eloisedowley.tech/).

## Licence

The code is released under the [MIT licence](LICENSE). Two things in this
repository are not:

- The Endpoint logo, © 2026 Eloise Dowley. All rights reserved. Text and data
  mining and AI training prohibited.
- Phantom Sans, Hack Club's brand typeface, © PhantomFoundry.

Details are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
