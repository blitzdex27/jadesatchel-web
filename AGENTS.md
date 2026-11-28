# Agent guide for jadesatchel-web

This repo is Jade Satchel's public website: the home page, Support and the Privacy Policy. It is cloned as `web/`
inside the jade-satchel workspace; the workspace's `AGENTS.md` covers work that spans repos.

## What's here

- Plain HTML and CSS, with no build step and no scripts:
  - `index.html`: the home page.
  - `support/` and `privacy/`: an `index.html` each.
  - `site.css`: every page's style, in the palette Jade Satchel shares with Jade Gourd, light and dark.
  - `images/`: the icon (from the workspace's `docs/design/icon/renders/Default.png`) and the home page's painting
    (`docs/design/art/records-header-light.jpeg`), shrunk.

## Publishing

- GitHub Pages builds the site from the root of `main` and serves it at <https://blitzdex27.github.io/jadesatchel-web/>.
  A push to `main` is live within a few minutes.
- Pages runs Jekyll, which publishes a Markdown file as a page. `_config.yml` keeps `AGENTS.md`, `CLAUDE.md` and
  `README.md` off the site; list any other file that isn't part of the site there too.
- Don't move or rename the three pages. The app's Settings links to Support and the Privacy Policy, and the App Store
  listing points at all three.
- Links between pages stay relative (`../privacy/`), because the site lives under `/jadesatchel-web/`.

## Branches

- `main` is the live site. Do work on your own branch, in a worktree
  (`git worktree add .claude/worktrees/<task> -b claude/<task> origin/main` for Claude Code,
  `.codex/worktrees/<task>` for Codex), and merge into `main` only when Dexter asks: merging publishes.
- To preview a worktree, run `python3 -m http.server 8000` in it and open <http://localhost:8000/>.

## Content rules

- What the site says about the app must match the Release build and its App Store listing.
- No medical claims: the app keeps what people enter and never reads a result, diagnoses or advises (App Review 1.4.1).
- The privacy policy describes what the app actually does with data. Change it only with the app, and give it a
  new effective date.
- Support asks people not to send their records or screenshots of them.
- Every page's footer keeps the developer line, links to the other pages, and the copyright and Apple trademark line.
- Once the app is on the App Store: the home page gets Apple's "Download on the App Store" badge (one per page, never
  recoloured, at least 40 px tall, with Apple's credit lines in the footer), and the home page and Support get a Smart
  App Banner with the app's Apple ID. The privacy policy gets none.
