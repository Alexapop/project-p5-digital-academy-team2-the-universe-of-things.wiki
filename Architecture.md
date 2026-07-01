**The Univers of Things** is a frontend Single Page Application built with **Vue 3** and **Vite**.

## Main Structure

```txt
src/
├── components/   # Reusable UI components
├── views/        # Page-level screens
├── router/       # Routes and navigation guards
├── stores/       # Pinia state management
├── services/     # API logic
├── scss/         # Global styles
└── assets/       # Static assets
```

## Components and Views

The `components` folder contains reusable interface pieces, such as the header, footer, anime cards, forms, catalog filters, pagination, and dashboard elements.

The `views` folder contains full page screens connected to the router, such as Home, Login, Register, Anime Detail, User Dashboard, and Admin Dashboard.

## Core Architecture

The app starts in `src/main.js`, where Vue is initialized with **Pinia** and **Vue Router**.

`src/App.vue` renders the current page using `RouterView`.

## Routing

Routes are defined in `src/router/index.js`.

The app includes:

- Public pages: home, login, register, anime detail
- User dashboard: favorites and profile
- Admin dashboard: users and featured anime

Private routes are protected with route guards.

## State Management

Global state is managed with Pinia:

| Store | Purpose |
| --- | --- |
| `auth.js` | Users, login, profile, favorites |
| `animeStore.js` | Anime catalog, loading, errors, pagination |
| `admin.js` | Featured anime and anime of the week |

## Data

The app uses `localStorage` for local persistence and loads anime data from the [Jikan API](https://jikan.moe/).

The main anime endpoint used by the project is:

```txt
https://api.jikan.moe/v4/anime
```