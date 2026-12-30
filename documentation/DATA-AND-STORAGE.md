# Data and Browser Storage

## Product data

- `js/data.js` defines the base product records and additional grocery data.
- `js/hypernest-upgrade.js` adds and groups further categories, including cleaning products, home tools, and electronics, then exposes shared product-card/catalog renderers.
- `js/pages.js` filters and renders the shared catalog on the dedicated products page.

Product image paths are relative paths under `imgs/`. Keep product IDs, category identifiers, and image references consistent when editing product records.

## Storage keys

| Key | Browser storage | Purpose |
| --- | --- | --- |
| `hypernest-demo-state-v1` | `localStorage` | Cart, wishlist, theme, delivery/discount state, recently viewed IDs, and loyalty points |
| `hypernest-demo-orders-v1` | `localStorage` | Demo order history; the storage helper retains up to 100 entries |
| `hn_hero_intro_completed` | `sessionStorage` | Completion state for the desktop cinematic intro in the current tab session |
| `hn-smart-suggestions-v2` | `sessionStorage` | Stable recommendation IDs for the current products-page session |

Data is scoped to the current browser profile and site origin. It is not an authenticated account, remote database, or cross-device sync.

## Cart and wishlist

- Cart and wishlist are restored from `hypernest-demo-state-v1`.
- The products-page layer enforces up to 15 units per product and 30 units across the cart.
- Wishlist buttons synchronize with saved wishlist state.
- Recently viewed product IDs are restored only when they still match the current catalog.

## Checkout and orders

Checkout is a demo flow. The checkout path in `js/my.js` records an order locally; it does not contact a server or payment processor. The dashboard reads the stored order list and calculates order count, item count, and total spend.

The storage helper avoids duplicate order IDs and retains the newest 100 demo orders.

## Loyalty

Loyalty points are stored with the main state. The dashboard redemption flow requires at least 1,000 points and applies a 15% demo discount using `LOYALTY15`. This is prototype behavior, not a commercial rewards account or redeemable offer.

## When changing stored data

1. Preserve existing key names unless you are implementing an intentional migration.
2. Validate restored IDs against the current product catalog.
3. Handle malformed or unavailable browser storage without breaking page initialization.
4. Keep order recording and loyalty awarding in one checkout path; do not add a second wrapper that duplicates either action.
5. Test refresh, navigation across all pages, empty storage, and existing saved state.
