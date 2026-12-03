# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

KI-Glossar is a German-language (`de`) glossary site built with [Blume](https://www.npmjs.com/package/blume) (a docs framework running on Astro; Node.js 22.19+ required) and published at https://kiglossar.schreibauf.de. The repo holds site configuration, one custom component, theme overrides and a deploy script. The content lives elsewhere (see below).

## Commands

- `npm run dev` — local dev server with live reload (`blume dev`)
- `npm run build` — build the static site into `dist/` (`blume build`)
- `npx blume build --isolated` — verification build into `.blume-verify/` that leaves a running dev server and the real `dist/` untouched
- `npm run doctor` — Blume config/content diagnostics
- `npx blume validate` — check internal, anchor, asset and external links
- `scripts/deploy/deploy.sh [--dry-run] [--no-build]` — build, then `rsync --delete` `dist/` to `milos:/opt/www/kiglossar`. Use `--dry-run` first to preview changes on the server.

There are no tests or linters.

## Architecture

### Content

[blume.config.ts](blume.config.ts) merges two content sources into one site:

1. `filesystem({ root: "docs" })` — MDX pages in this repo. [docs/index.mdx](docs/index.mdx) is the start page and only renders `<KartenIndex />`.
2. `obsidian({ vault: "/Users/bbruecker/Notizen/IT/KI/_KI-Glossar" })` — the glossary itself, in an Obsidian vault **outside this repo** at an absolute local path (folders `Templates` and `Daily` are excluded). Builds only work on a machine where that vault exists. Glossary entries are edited in Obsidian, not here.

Note frontmatter controls how a vault page appears: `type: glossar` marks a glossary entry, `sidebar.hidden` hides a page from navigation, `draft: true` keeps internal notes (writing conventions, source list) out of the build, and `slug` sets the route. The footer links in `blume.config.ts` (`/ueber`, `/impressum`, `/datenschutz`) depend on those routes.

### Start page cards

[components/KartenIndex.astro](components/KartenIndex.astro), registered for MDX in [components.ts](components.ts), builds the card overview from the Obsidian notes (Astro collection `staged`):

- Only visible, non-draft pages with `type: glossar` get a card, sorted by title with German collation.
- Card text is the section under `## Definition`, or `## Worum es geht` for comparison pages. Renaming those headings in the vault leaves cards without text.
- The section is reduced to plain text with a chain of regexes (wikilinks, footnotes, comments, Markdown formatting). New kinds of syntax in definitions may need another rule there.
- Cards deliberately use no hyphenation; keep it that way.

Code comments in the component are in German.

### Styling

[theme.css](theme.css) overrides Blume's defaults: hides footnote labels, sets the prose font size, and centers the footer with pipe separators. The footer rules rely on Blume's internal markup (`data-blume-footer`, utility class names), so check the footer after upgrading Blume.

### Deployment

[scripts/deploy/deploy.sh](scripts/deploy/deploy.sh) is built on the `scripts/deploy/runlib` git submodule (shell library for logging, locking, notifications, worker loop). It reads an optional untracked `scripts/deploy/global.conf` and logs to `scripts/deploy/logs/`. It refuses to sync if `dist/index.html` is missing, since `--delete` would otherwise wipe the server.

## Repository notes

- Run `git submodule update --init --recursive` after cloning. `scripts/obsidian2blume` is a second submodule that so far contains only a license and its own nested `runlib`; nothing in the site uses it.
- `.blume/`, `.blume-verify/`, `dist/` and `node_modules/` are generated and gitignored. All `*.conf` files are gitignored too; only `*.conf.example` is versioned.
- Commit messages follow Conventional Commits, in English.
