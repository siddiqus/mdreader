# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

mdreader (`mdr`) is a read-only markdown reader and file browser for a local folder, built for desktop and phone. It's published to npm as `@siddiqus/mdreader`. Plain Node ESM: no build step, no bundler, no lint config. Node >= 20 (CI runs 20/22/24 on Ubuntu and macOS).

## Commands

```sh
npm install
npm start -- ~/notes                         # same as `mdr ~/notes`; add `-p <port> --no-open`
node server.mjs                              # alt entry, configured by MDR_ROOT / MDR_PORT / MDR_HOST
npm test                                     # node --test (test/*.test.mjs)
node --test test/server.test.mjs             # one file
node --test --test-name-pattern="table" test/server.test.mjs   # one test by name
```

## Architecture

- `bin/mdr.mjs`: CLI arg parsing; calls `start()` from `server.mjs` and opens the browser.
- `server.mjs`: the whole server in one file, using `node:http` with no framework. Pages are HTML template strings built server-side (`page()`, `browsePage()`, `viewPage()`). Routes live in `dispatch()`: `/browse/<dir>`, `/view/<file>` (`?src=1` shows source), `/raw/<file>`, `/search` (HTML, or JSON with `json=1`), `/tree` (JSON for the sidebar), `/reindex`, `/static/*` (files from `public/`), and `/vendor/*` (highlight.js CSS and Mermaid, served from `node_modules`). Pure helpers (`safeResolve`, `renderMarkdown`, `search`, `highlight`, `listDir`, `foldersWithMarkdown`, `esc`) are exported for the tests.
- Markdown goes through `marked`, with custom renderers inside `renderMarkdown`. These rewrite relative links and images to `/view/...`, add heading anchors, do highlight.js code highlighting, emit `pre.mermaid` blocks, render GitHub alerts, and wrap tables in `.tbl` (each `td` has a `data-label`, number columns get `num` and long-text columns get `wide`).
- Search index: a file list from `walk()`, held in memory and rebuilt every 10 minutes or on `/reindex`. `SKIP_DIRS` excludes things like node_modules, .git and build output.
- `public/app.js`: client behaviour for every page. It registers the service worker, loads Mermaid only when a page has a diagram, and runs the ⌘K palette (calls `/search`), the sidebar tree (calls `/tree`, with state in cookies), the text-size cookie and the table ⇄ toggle.
- `public/reader.js`: reading mode, only on markdown pages. It has a desktop "page" layout and a phone "cards" layout; the cards layout paginates by measuring the DOM and splits blocks at sentence, list-item, table-row or code-line boundaries. Its overlay `.rd` mounts on `<body>`, not inside `<main>`, so CSS scoped to `main .md` doesn't apply in reading mode.
- `public/style.css`: one stylesheet. Phone breakpoint is 700px (table cards); the sidebar docks at 1000px or wider and is a drawer below that. Light and dark themes come from CSS variables.
- `public/sw.js`: PWA service worker. Pages and app assets are network-first, so editing CSS or JS needs no cache bump; vendor bundles are cache-first, under the `CACHE` name.

## Constraints

- Security model (also in the README): no authentication, binds to 127.0.0.1 by default. Every path must go through `safeResolve`, which rejects `..` and symlinks that resolve outside the root. Pages are sent with a strict CSP (`script-src 'self'`, no inline scripts), so client code has to live in `public/*.js`, not in inline `<script>` tags or handlers. `/raw` responses are sandboxed.
- Tests import `server.mjs` directly and assert on rendered HTML strings. Renderer changes usually need a matching regex assertion in `test/server.test.mjs`.
- The README's Features section documents user-visible behaviour in detail. Update it when that behaviour changes.
