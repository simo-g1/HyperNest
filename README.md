# HyperNest

**HyperNest** is an Arabic, right-to-left supermarket storefront prototype built with HTML5, Tailwind CSS, custom CSS, and vanilla JavaScript. It combines a multi-category catalog, interactive shopping UI, store navigation, and a local demo-account experience in a responsive interface.

> **Prototype notice:** This is a front-end demo, not a production e-commerce service. It has no backend, authentication, payment gateway, live inventory, or real delivery integration. Cart, wishlist, orders, and loyalty data are stored locally in the browser.

## Preview

- **Live site:** [simo-g1.github.io/HyperNest](https://simo-g1.github.io/HyperNest/)
- **Source:** [github.com/simo-g1/HyperNest](https://github.com/simo-g1/HyperNest)

## Features

- Interactive product hero with pointer, touch, and keyboard controls; desktop also has a scroll-driven cinematic introduction.
- Catalog groups for groceries, cleaning supplies, home tools, and electronics.
- Search, category filters, sorting, price limits, and progressive “show more” rendering.
- Product details, cart and wishlist drawers, recently viewed products, and drag-and-drop cart support.
- Smart baskets, session-stable recommendations, offers, and a two-floor interactive SVG store map.
- Local demo checkout, order history, purchase summaries, and loyalty-point redemption.
- Responsive layouts, reduced-motion support, and prioritized/lazy-loaded product imagery.

## Technology

| Area | Stack |
| --- | --- |
| Markup | HTML5 |
| Styling | Tailwind CSS 3.4.17 + custom CSS |
| Logic | Vanilla JavaScript |
| Persistence | `localStorage` + `sessionStorage` |
| Icons | Local Font Awesome assets |
| Typography | Cairo (Google Fonts) |
| Hosting | GitHub Pages |

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Storefront, hero, categories, featured products, map, offers, and support |
| `products.html` | Full catalog with search, filters, sorting, and price controls |
| `dashboard.html` | Local demo account, order summaries, history, and loyalty redemption |

## Run locally

From the repository root, start a static server:

```bash
python -m http.server 5500
```

Open [http://localhost:5500](http://localhost:5500). A static server is recommended over opening the HTML files directly.

To rebuild Tailwind CSS after changing utility classes:

```bash
npm install
npm run build:css
```

Use `npm run watch:css` to rebuild while editing. See [Tailwind Setup](documentation/TAILWIND-SETUP.md).

## Structure

```text
HyperNest/
├── index.html
├── products.html
├── dashboard.html
├── css/              # Tailwind output and custom styles
├── js/               # Catalog, storage, storefront, and page logic
├── imgs/             # Hero, product, and brand assets
├── webfonts/         # Local Font Awesome fonts
├── src/              # Tailwind source
├── texts/            # Icon and font-subset source lists
├── tailwind.config.js
├── package.json
└── documentation/    # Architecture, data, setup, and history
```

Start with the [documentation index](documentation/README.md) for file responsibilities, storage keys, and development guidance.

## Limitations

- Product, merchant, delivery, promotion, and tracking information is demo content.
- Checkout records a local demo order; it does not submit a real purchase or charge a payment method.
- Browser data is scoped to the current browser profile and site origin. It is not synced across devices.
- The repository currently has no automated test, lint, or application start script. The npm scripts are for Tailwind CSS only.

Built by [Simo](https://github.com/simo-g1).
