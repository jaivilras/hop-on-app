# HopOn — Community Rideshare (Frontend Prototype)

A front-end prototype of a community rideshare app, built with React, TypeScript,
Tailwind CSS and shadcn/ui. Users can post rides they offer or request, search and
filter trips, and book a seat.

**Live demo:** https://jaivilras.github.io/hop-on-app/

> **Prototype scope.** This is a front-end-only demo. There is no backend: all
> data lives in the browser's `localStorage`, and the "login" accepts any email
> and password without real authentication. See
> [Current limitations](#current-limitations) and [Roadmap](#roadmap) below.

## Features

- **Post a trip** — offer a ride or request one, with origin, destination, date,
  time, seats, price and notes
- **Search & filter** trips by origin, destination, date and type
- **Book a seat**, which decrements availability
- **City autocomplete** with keyboard navigation
- **Responsive UI** with light/dark styling and accessible shadcn/ui components

## Tech stack

- **React 18 + TypeScript**, built with **Vite**
- **Tailwind CSS** and **shadcn/ui** (Radix UI primitives)
- **React Router** for routing, **React Context** for state
- Data persisted in **localStorage**

## Getting started

```bash
git clone https://github.com/jaivilras/hop-on-app.git
cd hop-on-app
npm install
npm run dev
```

Open http://localhost:8080. Sign up with any email and password to try the flows.

### Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Current limitations

This is a prototype, and it is honest about what it does **not** do yet:

- **No real authentication.** Any email/password is accepted; the user only exists
  in `localStorage`. Nothing is secured and routes are not truly protected.
- **No backend or database.** Trips and users live only in the browser, are not
  shared between devices, and are lost if storage is cleared.
- **Bookings are not tracked per user** — booking only decrements the seat count.

## Roadmap

- [ ] Real authentication and a backend (e.g. Supabase) for users and trips
- [ ] Per-user bookings and trip history
- [ ] Input validation and server-side checks
- [ ] Map-based route display

## Project structure

```
src/
├── components/     UI components (incl. shadcn/ui in components/ui/)
├── contexts/       AuthContext and TripContext (app state)
├── pages/          Index, FindRides, PostTrip, NotFound
├── hooks/          custom hooks
└── lib/            utilities
```

## License

MIT — see [LICENSE](LICENSE).
