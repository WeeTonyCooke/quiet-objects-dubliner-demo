# AGENTS.md

## Cursor Cloud specific instructions

This repo is a **static site** (plain HTML/CSS/JS) for "The Dubliner Boston" demo — there is **no `package.json`, no build step, and no dependencies to install**. `netlify.toml` just publishes the repo root as-is.

Running locally:

- Content (tonight's cue, weekly board, music lineup, light menu) is loaded at runtime via `fetch('./content/*.json')`, so the site **must be served over HTTP** — opening `index.html` via `file://` leaves those sections empty. Serve the repo root with any static server, e.g. `python3 -m http.server 8000` (then open http://localhost:8000/) or `npx serve .`.
- There are no lint or test scripts.
- `/admin` is a Decap CMS editor using the `git-gateway` backend. It only works on the deployed Netlify site with Netlify Identity enabled — it will not authenticate from a plain local static server, so ignore it for local development.
- To change site content locally, edit the JSON files under `content/` directly.
