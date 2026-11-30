# Savor — Food Delivery

A responsive food delivery demo built with React. Explore local restaurants, browse categorized menus, customize dishes, manage a cart, and follow a sample order through its delivery stages.

## Features

- Restaurant cards with cuisine, rating, delivery time, offers, and favorites
- Search across dishes, categories, and restaurants
- Menu category navigation, vegetarian filter, and price sorting
- Dish customization with optional add-ons
- Cart quantity controls, delivery fee, tax, free-delivery threshold, and total
- Checkout form with basic name, phone, and address validation
- Order confirmation screen with a sample live-tracking timeline
- Responsive layouts for desktop and mobile

## Requirements

- Node.js 20.19+ or 22.12+
- pnpm (or another package manager that can install the dependencies)

## Run locally

```bash
pnpm install
pnpm dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

## Production build

```bash
pnpm build
pnpm preview
```

The production files are generated in `dist/`.

## Deploy to Render

This project includes a `render.yaml` Blueprint for a Render Static Site. Push the project to a GitHub, GitLab, or Bitbucket repository, then in Render choose **New + → Blueprint** and connect that repository. Render will read `render.yaml`, install dependencies, build the app, and publish `dist/`. Future pushes to the connected branch can trigger automatic deploys.

You can also create a **Static Site** manually with these settings:

- Build command: `pnpm install --frozen-lockfile && pnpm build`
- Publish directory: `dist`

Render's static hosting and Blueprint configuration are described in the [Render Static Sites guide](https://render.com/docs/static-sites) and [Blueprint specification](https://render.com/docs/blueprint-spec).

## Project structure

```text
src/
  App.jsx       Main UI and interaction state
  main.jsx      React entry point
  styles.css    Responsive styles
index.html      Vite HTML entry point
```

## Demo limitations

This is a front-end demo. Checkout creates a sample order in the current session; it does not submit customer details, process payments, contact a restaurant, persist orders, or receive live courier location updates. Restaurant and menu data are currently defined in the app. Food photography is loaded from Unsplash, and the display font is loaded from Google Fonts.
