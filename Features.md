
This section describes the main features available in **The Univers of Things**.

## Public Features

### Anime Catalog

Users can browse a public anime catalog loaded from external anime data.

The catalog includes:

- Anime cards with title, image, score, synopsis, and genres
- Pagination
- Loading state while data is being fetched
- Error state if the anime data cannot be loaded

### Search

Users can search anime by title from the catalog.

The search input validates the content and only accepts letters.
If the product is not found in the catalog, the user receives a message stating that no products are currently available with this filter.

### Genre Filter

Users can filter anime by genre or category.

If the product is not found in the catalog, the user receives a message stating that no products are currently available with this filter.

### Anime Detail Page

Users can open an anime detail page from the catalog cards.

Each detail route uses the anime ID in the URL:

```txt
/anime/:id
```

## Authentication Features

### Login

Registered users can log in using their email and password.

The application supports different user roles:

- Customer
- Admin

### Register

New users can create an account from the register page.

After registering, the user is automatically stored and authenticated locally.

### Protected Routes

Some routes are protected depending on the user state:

- Dashboard routes require a logged-in user.
- Admin routes require an admin user.
- Non-admin users are redirected away from the admin area.

## User Dashboard Features

### Favorites Management

Logged-in users can manage their favorite anime collection.

Users can:

- Add anime to favorites
- Add a custom favorite manually
- Edit favorite title and description
- Delete favorites
- Rate favorites using a 5-star rating system

### Profile Management

Users can manage their profile information.

The profile section includes:

- Update user name
- Change password
- Select an avatar
- Save profile changes locally

## Admin Features

### User Management

Admin users can access a user management table.

The admin can:

- View registered users
- See each user's role
- See each user's access status
- Block or unblock customer accounts

Admin accounts cannot be blocked from the switch control.

### Featured Anime Management

Admin users can configure featured anime for the home page.

The admin can:

- Add featured anime using a MAL ID
- Remove featured anime
- Add up to 4 featured anime

### Anime of the Week

Admin users can define an anime of the week using a MAL ID.

The selected anime is stored locally and displayed in the application.

## Local Data Persistence

The application uses browser `localStorage` to keep some data available between sessions, including:

- Registered users
- Current logged-in user
- Favorites
- Featured anime
- Anime of the week