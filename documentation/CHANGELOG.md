# Project Changelog

A concise record of notable implementation milestones. This combines retained update notes with repository history; it is not a release or version guarantee.

## November 2026

### Storefront and catalog

- Added the dedicated products catalog and dashboard pages.
- Organized the catalog into grocery, home tools, electronics, and cleaning groups.
- Added search, category filtering, sorting, maximum-price controls, and progressive “show more” rendering.
- Shared cart, wishlist, theme, and product state across pages through browser storage.
- Added demo merchants and delivery-company information, smart baskets, and product suggestions.

### Checkout and dashboard

- Consolidated order recording and loyalty awarding into the checkout path in `js/my.js`.
- Added local order history and dashboard summaries for orders, items, spend, and points.
- Added the demo redemption of 1,000 loyalty points for a 15% discount.
- Added an accessible recommendations marquee with hover/focus pause behavior and reduced-motion handling.
- Reduced artificial dashboard loading delays and prioritized the first visible catalog images.

### Tailwind CLI

- Migrated from the Tailwind Play CDN to generated CSS built with the CLI.
- Added project color tokens, class-based dark mode, and custom animations.
- Added `build:css` and `watch:css` npm scripts.

### Hero and mobile performance

- Added a desktop scroll-driven cinematic shopping-cart introduction that transitions into the interactive product hero.
- Kept the interactive product hero on mobile while skipping the cinematic intro script at viewport widths of 767px and below.
- Deferred non-neighbor hero product images, reduced mobile glass blur, and limited persistent GPU layer promotion.
- Adjusted mobile hero positions in the `feature/hypernest-improvements` branch to resolve a responsive layout regression.

Earlier implementation notes remain under [history](history/). Consult current source when an archived note conflicts with implementation.
