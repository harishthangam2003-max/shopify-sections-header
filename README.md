![HT Header Poster](assets/poster.jpg)

# Shopify Sections — HT Header (`ht-header.liquid`)

Production-ready, zero-dependency Online Store 2.0 header section for Shopify (works in Dawn, Horizon, and any OS 2.0 theme).

## Live Storefront Screenshots

### Desktop Header & Product Hover Mega Menu
| Desktop Header | Product Hover Mega Menu |
|---|---|
| ![Desktop Header](assets/header-desktop.png) | ![Product Hover Mega Menu](assets/header-mega-menu.png) |

### Cart Drawer & Mobile Experience
| Slide-Out Cart Drawer | Mobile Header | Mobile Navigation Drawer |
|---|---|---|
| ![Cart Drawer](assets/header-cart-drawer.png) | ![Mobile Header](assets/header-mobile.png) | ![Mobile Drawer](assets/header-mobile-drawer.png) |

## Features
- **Layout & Sticky Modes:** Logo left/center/right, inline or stacked menu, hamburger-on-all-screens mode, sticky always / scroll-up reveal, transparent over hero, shrink on scroll.
- **3-Level Navigation & Mega Menus:**
  - Simple dropdowns (3 levels)
  - Multi-column mega menus
  - Featured image mega menus (up to 2 promo cards)
  - **Product hover mega menu:** Show products from a collection or hand-picked product list on hover with secondary image swap, prices, and "Shop all" CTA.
- **Announcement Bar:** Optional rotating messages from blocks, dismissible with `sessionStorage`.
- **Commerce & Utilities:**
  - Predictive search (`/search/suggest.json`, debounced 250ms, `AbortController`, no-JS fallback)
  - Slide-out Cart Drawer (`/cart.js` & `/cart/change.js`, free shipping progress bar, Dawn `PUB_SUB_EVENTS` compatible)
  - Wishlist heart icon + `snippets/ht-wishlist-button.liquid` synced via `localStorage` and `ht:wishlist-change`
  - Localization selector (`{% form 'localization' %}`)
- **Accessibility & RTL:** WCAG keyboard navigation (Arrow keys, Home/End, Escape, focus trap in drawers), 44px touch targets, logical CSS properties for RTL, `prefers-reduced-motion` support.

## Installation
1. Copy `sections/ht-header.liquid` into your theme's `sections/` folder.
2. Copy `snippets/ht-wishlist-button.liquid` into your theme's `snippets/` folder.
3. Replace or update `sections/header-group.json` (or add **HT - Header** in the Theme Editor).
4. Optional: Add `{% render 'ht-wishlist-button', product: product %}` to your product cards and product template.

## Setting Up the Product Hover Mega Menu
1. In **Customize > Header**, add a **Menu item style** block.
2. Set **Top-level menu item title** to match your menu link (e.g., `Catalog` or `Shop`).
3. Set **Display type** to **Mega menu with products (hover)**.
4. Choose a **Collection** or hand-pick up to 6 products (falls back to `all` collection if left blank).

## License
MIT License — Copyright (c) 2026 [Harish Thangam](https://github.com/harishthangam2003-max)
