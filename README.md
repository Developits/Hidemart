# Hidemart

> **Status:** Front-end demonstration. A GitHub Pages configuration exists, but the configured URL currently returns 404.

Hidemart is a static HTML, CSS, and JavaScript shopping-mall concept. It combines a storefront landing page with browser-only demonstrations for sales, cinema tickets, inventory, and customer service.

## Implemented sections

- **Home:** featured products, customer reviews, mall information, and an automatically rotating banner carousel.
- **Sales:** loads a JSON product catalogue, adds and removes cart items, changes quantities, and calculates shipping, 8% tax, and totals in memory.
- **Cinema:** renders available and upcoming movies, supports seat and showtime selection, calculates ticket totals, and stores confirmed bookings in `localStorage`.
- **Inventory:** maintains mock warehouse, delivery, and stock arrays, updates dashboard counts, accepts browser-form entries, and renders a JSON report.
- **Customer service:** provides FAQ toggles and purpose-specific feedback, return, repair, and warranty form fields with a local success toast.

## Repository layout

- `index.html` — landing page.
- `subsystems/` — sales, cinema, inventory, customer-service, logistics, and property pages.
- `js/` — browser-side behavior for the implemented sections.
- `css/` — section stylesheets.
- `data/products.json` — the product catalogue used by the sales interface.
- `assets/` — banners, product imagery, customer photos, logos, and movie artwork.

## Development and deployment

The project has no package manager, compilation step, or generated bundle. It is a static site whose relative file structure must be preserved when served. GitHub Pages is configured for branch `main` and path `/`, but the current Pages URL returns 404. The hard-coded `/Wallmart/` paths must be corrected before republishing.

## Current limitations

- Navigation links and the product-data fetch are hard-coded under `/Wallmart/`, while the published Pages base path is `/Hidemart/`; those routes need correction for the hosted site.
- Logistics and property are placeholder pages and load the sales script without providing its required product/cart elements.
- Cart, inventory, customer-service, and payment flows are simulations with no backend, account system, order processing, or payment integration.
- Cart and inventory edits are in-memory only; cinema bookings are the only feature persisted in browser `localStorage`.
- Product images include external URLs, so availability depends on third-party hosts.
