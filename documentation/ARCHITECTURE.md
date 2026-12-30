# Architecture

## Overview

HyperNest is a static, multi-page front-end application. Three HTML entry points share catalog data, browser state, cart behavior, and visual enhancements through classic deferred JavaScript files. There is no application server or API layer in this repository.

## Pages

### `index.html` — storefront

The homepage includes the desktop scroll-driven cinematic introduction and interactive product hero, category navigation, featured catalog, smart baskets, product details, cart and wishlist drawers, recently viewed items, offers, a two-floor SVG store map, a demo order-tracking presentation, testimonials, and support sections.

At viewport widths of 767px and below, the cinematic intro script is not loaded; mobile starts with the interactive product hero.

### `products.html` — full catalog

Reads URL parameters such as `?cat=cleaning` and `?q=...`. Renders grouped products and supports search, category filtering, maximum-price filtering, sorting, and progressive “show more” controls. Cart and wishlist state are shared with the homepage.

### `dashboard.html` — demo account

Shows locally recorded order count, item count, spend, loyalty points, and recent orders. The demo redemption flow exchanges 1,000 points for a 15% discount. It is not connected to authentication or a remote order service.

## JavaScript responsibilities

| File | Responsibility |
| --- | --- |
| `js/data.js` | Base product records and additional grocery data |
| `js/storage.js` | State restoration/persistence, order-history storage, and loyalty accessors |
| `js/my.js` | Core storefront interactions: hero, cart, wishlist, demo checkout, product modal, map, search, theme, and UI |
| `js/pages.js` | Products-page filtering/rendering, recommendation ribbon, cart limits, and dashboard rendering |
| `js/hypernest-upgrade.js` | Enhancement layer: extra catalog groups, product cards, demo merchants/delivery, offers, smart interactions, and compatibility patches |
| `js/hero-intro.js` | Desktop scroll-driven cinematic cart/product introduction, conditionally loaded by the homepage |
| `resize-hero.js` | Standalone image-resizing helper that imports `sharp`; not part of the browser app or standard npm scripts |

## Script loading

All page scripts are deferred. The shared foundation is:

1. `data.js`
2. `storage.js`
3. `my.js`

The homepage then loads `pages.js`, conditionally injects `hero-intro.js` on desktop, and loads `hypernest-upgrade.js`. The products and dashboard pages load `hypernest-upgrade.js` before `pages.js`.

This order matters: some files wrap or replace global handlers and renderers. Do not reorder or consolidate them without mapping dependencies and testing all three pages.

## CSS responsibilities

| File | Responsibility |
| --- | --- |
| `css/normalize.css` | Browser style normalization |
| `css/all.min.css` | Local Font Awesome stylesheet |
| `css/tailwind.css` | Generated, minified Tailwind output |
| `css/my.css` | Base project styling |
| `css/hypernest-upgrade.css` | Shared refinements and interactive component styles |
| `css/pages.css` | Products and dashboard layouts |
| `css/hero-intro.css` | Cinematic intro and transition states |

Tailwind source/configuration live in `src/tailwind.css` and `tailwind.config.js`.

## Boundaries and known mismatch

- Product, merchant, delivery, promotion, and order-tracking content is demo content.
- No backend, authentication, remote database, payment processing, or live inventory integration is included.
- The current homepage title and meta description refer to “Studio & Code Audit”, while the visible UI is a supermarket storefront. This metadata/content mismatch was recorded without changing application code in this documentation-only update.
