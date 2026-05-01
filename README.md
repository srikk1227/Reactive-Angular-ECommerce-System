# Reactive Angular ECommerce System

A modern Angular 21 e-commerce demo built with Signals-first state management, zoneless change detection, and Server-Side Rendering (SSR).

## Overview

This project demonstrates a complete storefront flow:
- Browse products by category
- Search products by name
- View product details and customer reviews
- Add/remove items in cart and wishlist
- Move wishlist items into cart
- Authenticate through sign-in/sign-up dialogs
- Complete checkout and place an order

Data is currently mocked in the app state (no external backend required).

## Tech Stack

- Angular 21 (standalone components)
- Angular Router (lazy-loaded route components)
- Angular SSR + Express server
- Angular Signals + NgRx Signal Store
- Tailwind CSS 4
- Angular Material
- Hot Toast notifications
- Immer (immutable update patterns)
- Local storage sync with `@angular-architects/ngrx-toolkit`

## Key App Features

- **Signals-first state:** app state is managed with signal stores for e-commerce, cart, and favorites.
- **Persistent user state slices:** cart and favorites are persisted in browser storage.
- **SSR-ready SEO:** dynamic title/meta/OG tags with canonical URL handling.
- **Hydration support:** client hydration with event replay is enabled.
- **View transitions:** smoother page navigation transitions.
- **Zoneless change detection:** improved rendering model using Angular's zoneless API.

## Project Structure

```text
src/
  app/
    core/store/                # Ecommerce, cart, and favorites signal stores
    layout/                    # Header, search bar, sidenav, actions
    pages/                     # Product grid, details, cart, checkout, wishlist, order success
    shared/components/         # Reusable UI building blocks
    shared/models/             # Product, cart item, order, user, review, SEO types
    shared/services/           # SEO manager, categories service, toaster wrapper
    app.config.ts              # Client app providers/config
    app.config.server.ts       # Server-side providers
    app.routes.ts              # Client routes
    app.routes.server.ts       # SSR server routes
  main.ts                      # Client bootstrap
  main.server.ts               # Server bootstrap
  server.ts                    # Express SSR entry
```

## Routes

- `/products/:category` - product listing by category (`all`, `electronics`, etc.)
- `/product/:productId` - product detail page
- `/wishlist` - wishlist page
- `/cart` - shopping cart page
- `/checkout` - checkout flow
- `/order-success` - order confirmation

Unknown routes redirect to `/products/all`.

## Getting Started

### Prerequisites

- Node.js 20+
- npm 10+

### Install

```bash
npm install
```

### Run in Development

```bash
npm start
```

Then open `http://localhost:4200`.

### Build

```bash
npm run build
```

### Run Tests

```bash
npm test
```

## Available Scripts

- `npm start` - start Angular dev server
- `npm run build` - production build
- `npm run watch` - development build in watch mode
- `npm test` - run Karma/Jasmine tests
- `npm run serve:ssr:reactive-angular-ecommerce-system` - run built SSR server

## SSR Notes

- The app is configured with Angular SSR and an Express host in `src/server.ts`.
- After building, the server entry point is:
  - `dist/reactive-angular-ecommerce-system/server/server.mjs`

## Customization Tips

- Product catalog and reviews are seeded in `src/app/core/store/ecommerce-store.ts`.
- Categories are defined in `src/app/shared/services/category-api.ts`.
- SEO defaults and OG behavior are handled in `src/app/shared/services/seo-manager.ts`.

## Maintainer

- `srikar2077`

