# Tailwind CSS Setup

HyperNest uses Tailwind CSS **3.4.17** through the CLI. The pages load the generated stylesheet at `css/tailwind.css`; they do not use the Tailwind Play CDN.

## Files

- `src/tailwind.css` — Tailwind entry file containing framework directives.
- `tailwind.config.js` — content paths, class-based dark mode, color tokens, and custom animations.
- `css/tailwind.css` — generated, minified stylesheet loaded by the HTML pages.
- `package.json` — `build:css` and `watch:css` scripts.

The configuration scans root HTML files and JavaScript files under `js/`. Update the content paths if new source directories are introduced.

## Install and build

Run from the repository root:

```bash
npm install
npm run build:css
```

The build command is:

```bash
tailwindcss -i ./src/tailwind.css -o ./css/tailwind.css --minify
```

For continuous rebuilding:

```bash
npm run watch:css
```

## Current stylesheet order

The HTML pages currently load:

1. `css/normalize.css`
2. `css/all.min.css`
3. `css/tailwind.css`
4. `css/my.css`
5. `css/hypernest-upgrade.css`
6. `css/pages.css`

The homepage additionally loads `css/hero-intro.css`. Preserve the existing order unless the cascade has been checked across all three pages.

## Notes

- Keep `css/tailwind.css` in version control; it is the compiled stylesheet used by the pages.
- Keep `src/tailwind.css` and `tailwind.config.js` so the output can be rebuilt.
- Do not commit `node_modules/`.
- Tailwind may not detect class names assembled from dynamic string fragments. Prefer complete class-name strings or add genuinely required classes to the configuration's `safelist`.
- Rebuild the stylesheet after changing Tailwind classes, then check all three pages for missing styles.
