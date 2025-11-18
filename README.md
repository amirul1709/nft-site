# NFT Site — Minimal Vite Demo

A small static demo site showing a playful NFT storefront built with plain HTML and CSS and powered by Vite for local development.

Quick links to workspace files:

- [index.html](index.html)
- [index.css](index.css)
- [package.json](package.json) — use the scripts below: [`scripts.start`](package.json), [`scripts.dev`](package.json), [`scripts.build`](package.json), [`scripts.preview`](package.json)
- [vite.config.js](vite.config.js)
- [images/](images)

Status

- Static site (HTML + CSS)
- No build pipeline beyond Vite
- Assets live in the images folder

Getting started

Install dependencies and run the dev server:

```sh
npm install
npm start
```

The `npm start` command runs the Vite dev server (see [`scripts.start`](package.json)). Open the URL printed in the terminal (usually <http://localhost:5173>).

Available scripts

- npm start — run the Vite dev server ([`scripts.start`](package.json])
- npm run dev — alias for start ([`scripts.dev`](package.json])
- npm run build — produce an optimized build ([`scripts.build`](package.json])
- npm run preview — locally preview the production build ([`scripts.preview`](package.json])

Project structure

- [index.html](index.html) — main HTML page
- [index.css](index.css) — styles
- [vite.config.js](vite.config.js) — Vite configuration
- [images/](images) — image assets
- [package.json](package.json) — metadata + scripts

Notes

- The project uses Vite. See Vite docs for more details: <https://vitejs.dev/>
- This is a static demo — no backend or JS app is included.

License

- No license specified.

Credits

- Template/learning content sourced from Scrimba.
