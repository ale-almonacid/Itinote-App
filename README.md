<p align="center">
  <img src="src/assets/Itinote-logo.svg" alt="Itinote logo" height="56" />
</p>

<h1 align="center">Itinote</h1>

<p align="center">
  A calm, day-by-day trip planner that keeps flights, stays, transit and notes in one place.
  <br />
  <a href="https://itinote.vercel.app/"><strong>Live demo</strong></a> ·
  <a href="https://www.alejandraalmonacid.com">Portfolio</a>
</p>

<!-- Add a screenshot here: put it in docs/ and uncomment the line below -->
<!-- ![Itinote on desktop and mobile](docs/hero.png) -->

## Why I built it

Planning a trip usually means juggling a notes app, booking emails, a maps list and a spreadsheet. Itinote turns a trip into a simple timeline: every day of the trip gets its own card, with where you sleep, how you get there and what you want to do.

I designed and built Itinote on my own in six days (August 2026) as my front-end project at the Ironhack Web Development Bootcamp. As a product designer, my goal was to take a product from low-fi wireframes to a working, responsive app, and to make the design system live in code rather than only in Figma.

## Features

- **Trips:** create, edit and delete trips with a date range, flights and a cover photo.
- **Cover photo search:** find a cover image for your destination through the Unsplash API.
- **Day-by-day itinerary:** each day is generated from the trip dates and tagged (for example, arrival day), with its own notes.
- **Transit:** toggle a transit field on any day (ferry, train, flight) so travel days stand out.
- **Accommodations:** add, edit and delete stays with check-in/out dates and times, address and booking link; each day shows where you're sleeping.
- **Search:** filter your trips from the home page.
- **Responsive:** designed mobile-first and adjusted for tablet and desktop.

## Design to code

Itinote is built on [shadcn/ui](https://ui.shadcn.com/) and Tailwind CSS v4, so the visual language is controlled by design tokens defined as CSS variables in [`src/index.css`](src/index.css).

- **Tokens:** colour, radius and typography tokens are defined once in `:root` (light) and `.dark`, and exposed to Tailwind through `@theme inline`. The brand primary colour is a custom token on top of the shadcn base.
- **Base components:** 15 shadcn primitives (button, dialog, calendar, popover, tabs, field and more) in [`src/components/ui`](src/components/ui).
- **Custom components:** product components grouped by page, such as `TripCard`, `DaysCard`, `DayBadge`, `AccomodationCard` and the create/edit modals.

## Tech stack

| Area | Tools |
| --- | --- |
| Design | Figma (wireframes, hi-fi, variables) |
| Front end | React 19, Vite, React Router, Tailwind CSS v4, shadcn/ui (Radix), lucide-react, date-fns, react-day-picker, Axios |
| Back end | [json-server](https://github.com/typicode/json-server) with a small Node proxy for the Unsplash and Pexels APIs (separate repo, not public yet) |
| Deployment | Vercel (front end) |

API keys stay on the server; the browser only calls the Itinote back end.

## Run it locally

You need Node 20 or newer, and the Itinote back end running (its repo is not public yet).

```bash
git clone https://github.com/ale-almonacid/Itinote-App.git
cd Itinote-App
npm install
echo "VITE_API_URL=http://localhost:5005" > .env.local
npm run dev            # opens on http://localhost:5173
```

## Project structure

```
src/
├── pages/                      # HomePage, TripDetailsPage, NotFoundPage
├── components/
│   ├── ui/                     # shadcn base components
│   ├── HomePage-Components/    # TripCard, Searchbar, CreateTripModal, DatePickerWithRange
│   ├── TripDetailsPageComponents/  # DaysCard, DayBadge, EditTripModal, ToggleButton
│   └── accommodationComponents/    # AccomodationCard, Create/Edit/Delete modals
├── lib/utils.js
└── index.css                   # design tokens
```

## What I'd do next

- Finish the token layer so no component uses hard-coded colours or sizes.
- Document every custom component in Storybook.
- Add accounts so trips are private and can be shared with travel companions.
- Offline access for travel days without signal.

## Author

**Alejandra Almonacid**, Product Designer in Berlin · [Portfolio](https://www.alejandraalmonacid.com) · [LinkedIn](https://www.linkedin.com/in/alejandraalmonacid/)
