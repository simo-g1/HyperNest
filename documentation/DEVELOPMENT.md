# Development Guide

## Requirements

- A modern browser.
- A static HTTP server for local preview.
- Node.js and npm when rebuilding Tailwind CSS.

The current demo does not require a frontend framework, bundler, backend runtime, or database.

## Run locally

From the repository root:

```bash
python -m http.server 5500
```

Open `http://localhost:5500`. A static server is recommended over direct `file://` access for consistent relative paths and browser storage behavior. An editor's static-server extension also works.

## Rebuild CSS

```bash
npm install
npm run build:css
```

For automatic rebuilds while editing:

```bash
npm run watch:css
```

See [Tailwind Setup](TAILWIND-SETUP.md) for configuration and stylesheet order.

## Recommended change workflow

1. Read [Architecture](ARCHITECTURE.md) and the relevant source file.
2. Trace callers before replacing or wrapping shared global handlers.
3. Preserve existing page behavior and visual identity unless the task explicitly changes them.
4. Rebuild Tailwind output after changing utility classes.
5. Run `node --check` on each changed JavaScript file.
6. Check local image, font, CSS, and script references.
7. Manually test the affected flow on desktop and mobile, including keyboard and reduced-motion behavior where relevant.
8. Test all three pages after changing shared scripts or storage.

## Validation limits

The repository currently has no test runner, lint configuration, or automated browser-test suite. A syntax check or static asset-path check is not a full functional test. Browser interaction and visual-regression checks must be performed separately.

## Helper script

`resize-hero.js` is a standalone image helper that imports `sharp`. The standard `package.json` does not declare `sharp`, and the helper is not part of the Tailwind scripts. Manage that dependency explicitly before using it; it is not required to run the storefront.
