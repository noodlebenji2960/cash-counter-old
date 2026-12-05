# Cash Counter: notes for development

A React + TypeScript + Vite web app (installable, offline) that counts tills and safes. See
README.md for what it does, how it is built and how it is released.

## Commands

- `npm run check`: formatting, lint, types, unit tests. Run it before every commit.
- `npm run e2e`: builds and tests in a real browser. Run it after changing a screen, the
  build config, the service worker or analytics. `BASE_PATH=/cash-counter/ npm run e2e` tests
  under the GitHub Pages path, as CI does.
- `npm run format` fixes formatting; `npx vitest run src/domain` runs one folder.
- On the home server, non-interactive shells have no `npm` on the PATH: prefix commands with
  `export PATH=$HOME/.local/share/mise/installs/node/lts/bin:$PATH;`.

## Rules

- **Money is in cents.** Calculations in `src/domain` convert to whole cents, add, and convert
  back. Never add or divide euro amounts as floats.
- **`src/domain` is pure**: no React, no storage, no `window`. It keeps 100% line coverage
  (CI fails below that). The tests ported from the original Android app live there too: keep
  them passing.
- **`src/domain/currency.ts` is the only place that knows the currency.** Format amounts,
  dates and denomination labels with the functions in `domain/format.ts` (they use `Intl`);
  never write "€" or a number format by hand.
- **State changes go through `src/state/actions.ts`**, which also records history. Components
  do not write to stores directly. Everything stored is parsed by `stores.ts` on the way in,
  so damaged storage cannot break the app: extend the parser when adding a field.
- **Styling**: each component has its own stylesheet and uses only the tokens in
  `src/styles/tokens.css`. Anything shown over the page uses `components/Dialog`.
- **Text**: every string is a key in both `src/i18n/locales/en.json` and `es.json` (a test
  compares them). `t()` is typed against `en.json`.
- **Analytics**: only events listed in `AnalyticsEvent` (`src/analytics/analytics.ts`) may be
  sent, and never amounts, names or ids. Nothing may load from Google before consent. Tests
  must not send real requests: `e2e/fixtures.ts` intercepts them.
- **Accessibility** is tested (`e2e/a11y.spec.ts`, light and dark): inputs have labels, icon
  buttons have names, colours come from tokens.
- Comments are short and say why, not what.
- No new packages without asking.

## Release

Pushing to `main` deploys: the Deploy workflow runs every check, publishes to GitHub Pages and
confirms the live site serves the new commit. Do not push or merge unless asked. Actions are
pinned to commit hashes; Dependabot updates them.
