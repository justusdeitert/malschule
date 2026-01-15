# Copilot Instructions for malschule

## Style

- Do not use em dashes (`—`, `U+2014`). Rephrase instead of substituting with hyphens.

## Git Safety

- Never push code (`git push`) without explicit user confirmation.

## Overview

- Website for Malschule Susanne Merten, an art school in Neuhof/Lamspringe, Germany.
- Static site with a single main page and a custom 404 page.

## Tech Stack

- **Frontend:** Vanilla JavaScript, SCSS, normalize.css
- **Tooling:** Vite, Yarn
- **Infrastructure:** Coolify (deployed via Nixpacks)

## Project Structure

- `src/index.html` - Main page with all markup, meta tags, and structured data
- `src/404.html` - Custom 404 error page
- `src/js/main.js` - JavaScript entry (DOM ready, window load, resize handlers)
- `src/scss/styles.scss` - Global SCSS styles
- `public/` - Static assets (fonts, images, favicon)
- `vite.config.js` - Vite config (root: `src`, outDir: `../dist`, multi-page input)
- `nixpacks.toml` - Nixpacks build config for Coolify deployment

## Development

- `yarn dev` - Start Vite dev server on port 1337
- `yarn build` - Build for production
- `yarn preview` - Preview production build

## Code Patterns

- No framework, no TypeScript. Plain HTML + JS + SCSS.
- 4-space indentation throughout.
- JavaScript is split across three event listeners: `DOMContentLoaded`, `load`, and `resize`.
- The left-image position is calculated relative to the footer height on load and resize.

## Installed Tools

- **CLI Tools:** git

## Commit Format

- Use [Conventional Commits](https://www.conventionalcommits.org/) prefixes: `feat:`, `fix:`, `refactor:`, `style:`, `perf:`, `test:`, `docs:`, `chore:`
- Title: short imperative summary, lowercase after prefix (e.g. `feat: add 404 page`)
- Do not repeat the prefix as a verb (e.g. `fix: broken scroll`, not `fix: fix broken scroll`)
- Strip unnecessary filler words (e.g. `feat: dark mode`, not `feat: add dark mode to enhance UX`)
- Body only when needed; for small changes a title alone is fine
- Body: flat bullet list of changes, no category headers
- Maximum 10 list items per commit
- Use `->` for version transitions (e.g. `chore: webpack 4->5`)

## Release Flow

1. Determine version: patch bump for fixes/refinements, minor for new features
2. Update `version` in `package.json`, run `yarn install` to update `yarn.lock`
3. Stage `package.json` and `yarn.lock`, commit: `chore: release v<version>`
4. Tag: `git tag v<version>` (lightweight, not annotated)
5. Push: `git push origin main --tags` (always ask for explicit user confirmation first)
