# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Zendesk App Framework (ZAF) v2 app that integrates Rootly incident management into Zendesk's ticket sidebar. It allows support agents to view, search, create, and attach/detach Rootly incidents directly from Zendesk tickets.

## Commands

- `yarn install` — install dependencies
- `yarn run watch` — build in dev mode with file watching (then run `zcli apps:server dist` in another terminal)
- `yarn start` — shortcut for `zcli apps:server dist` (serves built app to Zendesk with `?zcli_apps=true`)
- `yarn run build` — production build (output to `dist/`)
- `yarn test` — run Jest tests
- `yarn lint` — run oxlint (`yarn lint:fix` to auto-fix)

## Architecture

**Zendesk App Framework (ZAF):** The app runs inside a Zendesk iframe in the ticket sidebar location. Entry point is `src/javascripts/locations/ticket_sidebar.js`, which initializes the ZAF client and calls `startApp()` from `src/javascripts/modules/app.js`.

**React + Redux Toolkit:** The UI is built with React 18 and state is managed via Redux Toolkit (`@reduxjs/toolkit`). The store is created per-render in the root `App` component with preloaded ticket state. Redux slices live in `src/javascripts/redux/slices/`:
- `incidents.js` — core slice managing incident entities (normalized by ID), search, pagination, and all async thunks (load, search, paginate, create, toggleAttached)
- `ticket.js` — current Zendesk ticket data
- `settings.js` — API configuration
- `error.js` — error state for API failures

**Rootly API Client:** `src/javascripts/lib/rootly-api.js` is a singleton that handles all API communication. It has two request modes:
- **ZAF Proxy** (production): uses `zafClient.request()` with `secure: true` to keep the API key hidden via `{{setting.apiKey}}` template
- **Direct Fetch** (development): uses `fetch()` with the API key directly when running against non-production API URLs

**UI Components:** Uses `@zendeskgarden/react-*` component library (v9) with `styled-components` for theming. Components are in `src/javascripts/components/`.

**I18n:** Translations are in `src/translations/en.json`. Custom webpack loaders in `webpack/` handle translation processing at build time. The `I18n` module (`src/javascripts/lib/i18n.js`) provides a `t(key, vars)` function for lookups.

**App Manifest:** `src/manifest.json` defines the app metadata, the `ticket_sidebar` location, whitelisted domain (`api.rootly.com`), and two parameters: `apiUrl` (hidden, defaults to `https://api.rootly.com/v1`) and `apiKey` (required, secure).

## Testing

Tests use Jest with jsdom environment. Specs live in `spec/`. The ZAF client is mocked in `spec/mocks/mock.js`. The test suite mocks `window.fetch` to return empty incident data.

## Linting

Uses [oxlint](https://oxc.rs/docs/guide/usage/linter) configured in `.oxlintrc.json`, migrated from the [neostandard](https://github.com/neostandard/neostandard) ESLint config with `@oxlint/migrate` — StandardJS style, no semicolons. Style rules oxlint doesn't implement natively run through `@stylistic/eslint-plugin` as an oxlint `jsPlugins` entry. There is no ESLint anymore; don't add `eslint.config.js`. Run `yarn lint` to check. JSX uses React's automatic runtime, so components don't `import React`.

## Package Manager

Yarn 4 (pinned via `packageManager`, `node-modules` linker). `.yarnrc.yml` sets `enableScripts: false` — dependency lifecycle scripts never run. Don't re-enable globally; allow-list a single package with `dependenciesMeta` if needed.

## Deployment

Build with `yarn run build`, then use Zendesk CLI:
- `zcli apps:validate dist` — validate before upload
- `zcli apps:create dist` — first-time upload
- `zcli apps:update dist` — update existing app
- `zcli apps:package dist` — create zip for manual upload

Releases are automated with [release-please](https://github.com/googleapis/release-please): merge Conventional Commit PRs (`feat:` → minor, `fix:` → patch) to `master`, and `.github/workflows/release-please.yml` keeps a `chore(release): vX.Y.Z` PR open that bumps `package.json` and `src/manifest.json`. Merging that PR creates the tag + GitHub release and dispatches `.github/workflows/release.yml`, which validates, attaches the zip to a GitHub release, and runs `zcli apps:update` using `ZENDESK_SUBDOMAIN`/`ZENDESK_APP_ID` vars and `ZENDESK_OAUTH_CLIENT_ID`/`ZENDESK_OAUTH_CLIENT_SECRET` secrets (confidential Zendesk OAuth client). The workflow mints a short-lived client-credentials token scoped to `apps:read apps:write` and passes it to zcli as `ZENDESK_OAUTH_TOKEN` — don't switch to zcli's built-in client-credentials env vars, which hardcode `read write` (full account access).
