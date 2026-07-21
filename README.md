# IIUTCStudy — Frontend

A standalone React frontend for the IIUTCStudy website (Create React App + Craco + Tailwind CSS).

This package is **frontend-only** — there is no backend/server code, API routes, or database
configuration included. It runs entirely on its own.

## Requirements

- Node.js 18+ and npm

## Getting Started

```bash
npm install
npm run dev      # or: npm start
```

Then open [http://localhost:3000](http://localhost:3000).

## Build for production

```bash
npm run build
```

Outputs a static, deployable site to the `build/` folder. Serve it with any static host
(Netlify, Vercel, S3/CloudFront, nginx, `serve -s build`, etc.).

## Forms (Contact / Newsletter)

The Contact form and Footer newsletter form work out of the box with **no backend required**:
submissions are validated in the browser and saved locally, so users always see a success
(or duplicate-email) response.

If you later stand up a backend, copy `.env.example` to `.env` and set:

```
REACT_APP_BACKEND_URL=https://your-backend.example.com
```

The forms will automatically start posting to `${REACT_APP_BACKEND_URL}/api/contact` and
`${REACT_APP_BACKEND_URL}/api/newsletter` instead of the local fallback — no other code changes
needed.

## Project structure

```
src/
  components/
    site/     # Page sections (Header, Hero, Courses, Contact, Footer, ...)
    ui/       # Shared UI primitives (accordion, dialog)
  data/       # Site content & course data
  constants/  # Shared constants
  lib/        # api.js (form submission), utils.js
  pages/      # Home.jsx (single-page site)
  assets/     # Images/logo
```

## Tech stack

React 19 · React Router · Tailwind CSS · Framer Motion · Radix UI (accordion, dialog) ·
Axios · Sonner (toasts) · Lucide icons
