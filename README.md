# L.A.B Website

Community website for Life After Bootcamp (L.A.B) -- a support network for coding bootcamp graduates.

## What It Does

- Community landing page with team info, events, and resources
- Countdown timers and animated stat counters
- Video modals and image carousels
- Responsive design with Bootstrap 4

## Tech Stack

- React 18 + TypeScript
- Vite
- React Router v7
- Bootstrap 4 + SCSS
- Font Awesome icons
- React Slick (carousels)
- Vitest + React Testing Library

## Getting Started

```bash
# Install dependencies (requires Node >= 20)
pnpm install

# Start dev server
pnpm dev

# Run tests
pnpm test

# Build for production
pnpm build

# Preview production build
pnpm preview
```

## Project Structure

```
src/
  components/   -- Reusable UI components
  containers/   -- Page section containers
  pages/        -- Full page components
  layouts/      -- Layout wrappers
  data/         -- Typed data files
  types/        -- Shared TypeScript interfaces
  hooks/        -- Custom React hooks
  utils/        -- Utility functions
  assets/scss/  -- SCSS stylesheets
```

## Deployment

Deployed to Netlify. SPA routing handled via `public/_redirects`.

## Notes

- Migrated from Create React App to Vite
- All new code is TypeScript; legacy JS is being converted
- Functional components only (no class components)
