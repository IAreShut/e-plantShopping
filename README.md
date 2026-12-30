# Paradise Nursery (e-plantShopping)

Online plant storefront built with React, Redux Toolkit, and Vite. Users browse houseplants by category, add items to a cart, adjust quantities, and see cart totals update as they shop.

## Features

- Landing view with an introduction to Paradise Nursery and a button to open the catalog.
- Plant catalog organized into five categories (six listings per category): Air Purifying Plants, Aromatic Fragrant Plants, Insect Repellent Plants, Medicinal Plants, and Low Maintenance Plants.
- Add to Cart buttons that add items to the Redux store and disable after selection.
- Navbar cart icon displaying the total item count from Redux state.
- Cart view with per-item subtotals, total cart amount, increment and decrement quantity controls, and item removal. Decrementing an item at quantity 1 removes it from the cart.
- Continue Shopping button to return from the cart to the catalog.

## Known limitations

- The Checkout button in `src/CartItem.jsx` does not have an `onClick` handler yet.
- The `addedToCart` button state in `src/ProductList.jsx` stays disabled after you remove an item from the cart, because that state is stored locally instead of derived from Redux.
- Plant images load from external Pixabay and Unsplash URLs.

## Tech stack

- React 18 (`react`, `react-dom`)
- Redux Toolkit (`@reduxjs/toolkit`) and React Redux (`react-redux`)
- Vite 5 (`vite`, `@vitejs/plugin-react`)
- ESLint 8 with React and React Hooks plugins

## Project structure

```text
e-plantShopping/
  index.html
  package.json
  vite.config.js
  src/
    main.jsx          Mounts the app wrapped in the Redux Provider
    store.js          Configures the Redux store with the cart reducer
    CartSlice.jsx     Defines addItem, removeItem, and updateQuantity reducers
    App.jsx           Landing page and AboutUs section, toggles to ProductList
    AboutUs.jsx       Paradise Nursery overview copy
    ProductList.jsx   Navbar, plant catalog data, add-to-cart handling, cart toggle
    CartItem.jsx      Cart list, quantity updates, item removal, totals
    *.css             Component and global styles
```

## Getting started

Install dependencies and start the Vite development server:

```bash
npm install
npm run dev
```

Vite serves the app under the `/shoppingreact` base path configured in `vite.config.js`.

## Available scripts

| Command           | Description                                                     |
| ----------------- | --------------------------------------------------------------- |
| `npm run dev`     | Start the local Vite dev server                                 |
| `npm run build`   | Bundle the app for production into `dist/`                      |
| `npm run lint`    | Run ESLint on `.js` and `.jsx` files with zero warnings allowed |
| `npm run preview` | Build the app and serve the preview with `--host`               |

## State management

Cart state lives in `src/CartSlice.jsx` under `state.cart.items`. Each entry holds `{ name, image, cost, quantity }`, where `cost` is a dollar string such as `"$15"`.

- `addItem`: increments `quantity` if an item with the same `name` already exists; otherwise appends a new item with `quantity: 1`.
- `removeItem`: filters out the item matching the `name` string passed as the action payload.
- `updateQuantity`: sets `quantity` on the matching item by `name`.

## License

Apache License 2.0. See [LICENSE](LICENSE). The existing license file carries the upstream `Copyright 2020 IBM Developer Skills Network` notice.
