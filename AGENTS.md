# The Dubliner Boston — Quiet Objects demo

Static demo site for The Dubliner, Boston. No build step, no dependencies, no package.json.

## Cursor Cloud specific instructions

Service: a single static site (`index.html` + `styles.css` + `js/`). Content is driven by JSON in `content/` (`programme.json`, `menu.json`, `venue.json`), loaded at runtime via `fetch` in `js/content.js`.

- Run locally with any static file server from the repo root, e.g. `npx --yes serve -l 8081 .`, then open `http://localhost:8081/`. Do NOT open `index.html` via `file://` — the `fetch('./content/*.json')` calls require an HTTP origin or the page renders empty.
- There is no build, lint, or test step. `netlify.toml`'s build command is just `echo 'static site'` and publishes `.`.
- `admin/` is a Decap/Netlify CMS editor using the `git-gateway` backend. It only works on a deployed Netlify site with Netlify Identity enabled; it cannot be exercised locally. Edit content by changing the JSON files in `content/` directly.
