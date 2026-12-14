# Bookstore

A React and TypeScript frontend for browsing a book catalog and managing its entries. It connects to a separate Bookstore API.

- [Frontend deployment](https://bookstore-app-ts.vercel.app)
- [API deployment](https://bookstore-server-ts.vercel.app)
- [API source](https://github.com/shafiimam/bookstore-server-ts)

## Features

- Browse the catalog and open individual book details.
- Sign up or sign in to access protected book creation and editing screens.
- Use reusable forms and shared state across catalog and account views.

## Stack and dependencies

React 18, TypeScript, and Vite power the frontend. React Router handles navigation, Redux Toolkit manages shared state, Firebase handles authentication, Chakra UI provides interface components, and React Hook Form manages data entry.

## Run locally

```bash
git clone https://github.com/shafiimam/bookstore-app-ts.git
cd bookstore-app-ts
npm install
npm run dev
```

Open the URL printed by Vite. Catalog requests and authentication depend on the API and Firebase configuration used by the app. Run `npm run build` to check TypeScript and build the production bundle.

## Engineering decisions

- **Protected editing.** React Router guards the create and edit screens so sign-in is part of the editing flow.
- **Shared application state.** Redux Toolkit lets catalog views share data across routes. TypeScript makes component and state contracts explicit, while Chakra UI keeps form and navigation components consistent.
