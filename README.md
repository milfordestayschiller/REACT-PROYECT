# Free Clothes — React E-commerce

E-commerce single-page application developed as the final project of the **CoderHouse React course** (2022).

## What it does

- Product catalog rendered as cards, with filtering by product category.
- Product detail view: add one or more units of an item to the cart.
- Full cart management: add, delete individual items or empty the cart.
- Checkout that generates purchase orders, persisted in **Firebase** as the project backend.
- Client-side routing across catalog, detail, cart and order screens.

## Tech stack

| Layer | Technology |
|---|---|
| UI library | React (Create React App) |
| Components / styling | React Bootstrap, React Icons |
| Routing | React Router DOM |
| Backend / data | Firebase |

## Getting started

```bash
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

```bash
npm run build
```

Bundles the app for production into the `build/` folder.

## Project structure

- `src/` — React components, routing and cart logic
- `public/` — static assets
- `img/` — product screenshots
