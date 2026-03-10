# AGENTS.md

## Cursor Cloud specific instructions

**Procktails** is a purely static, zero-dependency, client-side e-commerce storefront (HTML/CSS/vanilla JS). There is no package manager, no build step, no backend, and no database.

### Running the dev server

Serve the workspace root with any static file server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in Chrome. The cart page is at `/cart.html`.

### Lint / Test / Build

- There are no linters, automated tests, or build tools configured for the root project.
- The `.github/workflows/procktails-final/` directory contains a reference/final Vite build; it is **not** the active development source.
- Manual browser testing is the primary validation method.

### Key files

| File | Role |
|------|------|
| `index.html` | Main storefront (hero, products, recipes, tutorials, about) |
| `cart.html` | Shopping cart page |
| `script.js` | All application logic; product catalog data, cart (localStorage), modals, lightbox |
| `styles.css` | All styling (mobile-first responsive) |
