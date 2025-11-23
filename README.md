# Tax Records App

This is a production-ready React + TypeScript frontend project built with Vite, using Tailwind CSS, shadcn/ui components, axios, and @tanstack/react-table. It displays a table of tax records fetched from mock APIs and allows editing each record via a modal.

## Features

- Pixel-perfect UI matching the provided Figma design
- Table displaying tax records with columns: Name, Country, Rate, Actions
- Edit modal to update tax record with name and country dropdown from API
- Smooth modal animations using Headless UI
- API integration with parallel fetch for taxes and countries
- Local state sync on updates
- Loading and error handling states
- Clean and maintainable code architecture

## Tech Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- shadcn/ui components
- axios for API calls
- @tanstack/react-table v8
- Headless UI for modal

## Setup & Run

1. Install dependencies:

```sh
npm install
```

2. Start the development server:

```sh
npm run dev
```

3. Open your browser at:

```
http://localhost:3000
```

## Project Structure

- `src/`
  - `components/` - Table and EditModal UI components
  - `hooks/` - Custom hooks for fetching taxes and countries and updating tax data
  - `services/` - Axios API client and endpoints
  - `types/` - TypeScript types
  - `pages/` - Main Home page component
  - `App.tsx` - Root component
  - `main.tsx` - ReactDOM entry point
  - `index.css` - Tailwind global styles

## API Endpoints Used

- GET https://685013d7e7c42cfd17974a33.mockapi.io/taxes
- GET https://685013d7e7c42cfd17974a33.mockapi.io/countries
- PUT https://685013d7e7c42cfd17974a33.mockapi.io/taxes/:id

## Notes

- Ensure your environment supports ES Modules.
- The project assumes an internet connection for API requests.

Enjoy!
