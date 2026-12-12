# The Bistro — Restaurant Reservation & Table Management System

A full-stack restaurant reservation and live floor management web application built with **React**, **React Router**, **Tailwind CSS**, and a **Node.js + Express** backend. Guests sign in with their name, email address, and phone number to view real-time table availability, reserve open tables, manage bookings, and monitor dining-zone utilization.

---

## Features

- **Customer Check-In Gate**: Authenticated entry screen collecting and validating customer **Full Name**, **Email Address**, and **Phone Number** before accessing the dashboard, with automatic pre-filling in the booking form.
- **Dining Room Overview (`/`)**: Live summary metrics (`Total Tables`, `Available Now`, `Active Bookings`, `Expected Guests`) paired with a split-pane reservation form and interactive floor layout.
- **Interactive Table Layout (`/tables`)**: Real-time table availability view (`Window Side`, `Main Floor`, `Patio`, `Private Room`) with custom SVG table-and-chair diagrams, zone/availability filters, quick availability toggles, and an **Add Floor Table** form.
- **Reservation Management (`/reservations`)**: Search bookings by guest name, email, phone, or reservation ID, filter by date or status (`confirmed`, `seated`, `completed`, `cancelled`), and update seating status or delete bookings.
- **Dedicated New Booking Flow (`/new-reservation`)**: Guided booking page pairing the reservation form with an interactive open-tables picker.
- **Floor & Booking Reports (`/reports`)**: Seat occupancy percentage, reservation status totals, per-zone utilization progress bars, and a one-click **Reset Demo Data** action.
- **Node.js Persistence & Session Auth**: Express REST API backed by atomic JSON persistence (`data/bistro-db.json`) and HMAC-signed `HttpOnly` session cookies.

---

## Tech Stack

- **Frontend**: React 19, React Router DOM 7, Vite 8, Tailwind CSS v4, CSS Modules (`ActionButton.module.css`), Lucide React, Motion
- **Backend**: Node.js (v22+ ESM), Express 4
- **Testing**: Node.js built-in test runner (`node --test`)

---

## Project Structure

```text
├── server.js                         # Node.js Express server, API routes, auth cookies & Vite middleware
├── vite.config.js                    # Vite configuration & static asset bundling
├── index.html                        # HTML entry point & Google Fonts
├── package.json                      # Scripts & dependencies
├── data/
│   └── bistro-db.json                # Persisted tables & reservations store (auto-seeded on first run)
└── src/
    ├── main.jsx                      # React root mount
    ├── App.jsx                       # Auth gate & React Router routes
    ├── index.css                     # Global Tailwind styles & typography tokens
    ├── context/
    │   └── ReservationContext.jsx    # Auth session & Bistro state provider wired to /api/*
    ├── lib/
    │   ├── bistroRules.js            # Shared validation, filtering, reducer & seed logic
    │   └── bistroRules.test.js       # Unit tests for validation, reducer & filtering
    └── components/
        ├── ActionButton.module.css   # Scoped button module styles
        ├── CustomerLoginPage.jsx     # Guest sign-in screen
        ├── Header.jsx                # Top navigation bar & mobile route strip
        ├── Footer.jsx                # Footer with guest sign-out / switch control
        ├── HomeWorkspace.jsx         # Overview metrics + split booking & floor layout workspace
        ├── ReservationForm.jsx       # Controlled reservation form with validation
        ├── ReservationList.jsx       # Searchable & filterable reservations list
        ├── ReservationItem.jsx       # Individual booking row with status actions
        ├── TableLayout.jsx           # Floor panel with zone/availability filters & Add Table form
        ├── TableCard.jsx             # Individual table status & assignment card
        ├── TableIconSvg.jsx          # Top-down SVG table & chair indicator
        ├── NewReservationPage.jsx    # Dedicated booking view with open-table selector
        └── ReportsView.jsx           # Occupancy metrics, zone breakdown & demo reset
