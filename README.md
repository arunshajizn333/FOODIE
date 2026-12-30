# Foodie

Foodie is a React learning project for browsing restaurants and menus, searching by restaurant name or cuisine, and managing a cart.

## Highlights

- Component-based UI with restaurant cards and search filtering.
- Custom data-fetching hooks, paginated listings and infinite scrolling.
- Redux Toolkit cart state and React Router navigation.
- Jest and React Testing Library coverage, including a mocked API search integration test.

## Repository structure

| Folder | Purpose |
| --- | --- |
| [FoodOrderingWebsite](FoodOrderingWebsite/) | React frontend using Parcel |
| [foodie-backend](foodie-backend/) | Express/Puppeteer development proxy |

## Run the frontend

```bash
cd FoodOrderingWebsite
npm ci
npm start
```

Parcel serves the frontend at http://localhost:1234. Live restaurant data depends on the separate development proxy and external API availability. See the [infinite scroll and backend guide](FoodOrderingWebsite/Docs/INFINITE_SCROLL_AND_BACKEND_GUIDE.md) for the architecture.

## Run the backend

```bash
cd foodie-backend
npm ci
node server.js
```

Starts the Express/Puppeteer development proxy at http://localhost:5000 with these endpoints:

- `GET /api/restaurants?lat=<lat>&lng=<lng>` — Fetch initial restaurant listings.
- `POST /api/restaurants/update` — Fetch additional restaurant batches.
- `GET /api/menu/:restaurantId?lat=<lat>&lng=<lng>` — Fetch a restaurant's menu.

## Tests and build

From `FoodOrderingWebsite`:

```bash
npm test
npm run build
```

The [search integration test](FoodOrderingWebsite/src/components/__test__/__IntegretionTesting__/search.test.js) mocks restaurant API data and checks that restaurant cards render and filter when a user searches for a cuisine or restaurant name.

This is an educational project; it does not process real food orders or payments.
