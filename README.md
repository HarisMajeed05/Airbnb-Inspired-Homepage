# Airbnb Inspired Homepage

A React app that recreates the Airbnb homepage, with login, listing pages, bookings and separate views for users, hosts and admins.

## Features

- Navbar, search bar, scrollable category list, listing cards and footer
- Listing details page
- Sign up, log in and log out with JWT
- Role based pages: user profile, host listing management, admin tools for adding listings and managing users
- Bookings
- Responsive layout using CSS modules

## Tech

- Frontend: React and Vite
- Backend: Node.js, Express and MongoDB (in `backend_authentication`)

## Setup

### Frontend

```bash
npm install
npm run dev
```

Open http://localhost:5173.

### Backend

```bash
cd backend_authentication
npm install
```

Create a `.env` file in that folder:

```
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret
```

Start the server on port 4000:

```bash
node auth.mjs
```

## Folder structure

```
src/
  components/
    Admin/    AddListing, ManageUsers
    Auth/     Login, Signup, Logout
    User/     MyProfile
    host/     ManageHostListings
    Navbar, SearchBar, Categories, ListingCard, ListingDetails, Footer
  listings/
  styles/
backend_authentication/
  auth.mjs
```
