---
title: "Project Greenfly"
description: "A web app for logging flights on RC aircraft: track drones, battery packs, locations, flight time, and per-drone and per-battery statistics."
pubDate: "2025-10-10"
badge: "MVP"
heroImage: "./drones.webp"
tags: ["web", "app", "rc", "drones"]
---

## Overview

I am a data geek, and for a long time now I have logged every flight: which pack, how long, where, and on which
airframe. Most RC pilots, even the serious ones, do not do this. You can buy apps for it, but I have always used a
Google spreadsheet. I kept daydreaming about turning it into a web app, opening it up to other pilots, and then running
some statistics on everyone's data.

Project Greenfly is a web app for doing this properly. You log each flight, and the app keeps a history of every
drone and battery pack you own. "Drone" covers any RC aircraft: multirotor, fixed-wing, or heli.

The web app is live at [projectgreenfly.com](https://projectgreenfly.com), with Google sign-in.

## What works today

### Log Flight
Logging a flight is the main job, so the Log Flight form is the home page, and a "+ Log Flight" button sits on every screen.
A new account with no drones or batteries gets a two-step setup screen instead, because you cannot log a flight without both.

Each flight records:
- Date and duration (type bare digits and it formats them as `MM:SS`)
- Which drone
- One or more battery packs, each with its own end voltage
- Location (optional; your locations are private to you)
- Wind, temperature, and notes

The battery picker shows only packs that are compatible with the selected drone. Packs you fly most often with that drone come first.
After you save, the form resets for the next pack.

![The Log Flight form: drone, location, battery and end voltage, date, duration, wind, temperature, and notes](./log-flight.webp)

### Drones
- Pick the manufacturer and model from a shared catalog, or add one if it is missing
- Upload a photo; the app resizes and crops it to a square before upload
- Set which batteries the drone can use (cell count and capacity ranges)
- Search, sort, and filter the fleet by manufacturer
- A details page for each drone with its flight count, total flight time, and last flight
- Decommission a drone (crashed, sold, retired) and recommission it if you change your mind.
  For a crash, the date defaults to the drone's last flight.

### Batteries
- Cell count and chemistry (Li-Ion, Li-Ion HV, LiFePO4, or NiCad) instead of a raw voltage field
- Purchase date, and an auto-suggested nickname
- Search and sort the list
- A details page for each pack with its flight count, total flight time, and last flight
- Decommission a worn-out or damaged pack

![The Batteries list, with manufacturer, model, cells, voltage, capacity, C rating, purchase date, and flight count](./batteries.webp)

### Flights, Stats, and Settings
- Browse, edit, and delete flights, and filter by drone or battery (type-to-filter, sorted A–Z)
- A **My Stats** page with totals across all your flying
- Metric or imperial units for temperature and wind
- A bulk CSV import for drones, batteries, and flights, so an existing spreadsheet does not have to be typed in again

![The My Stats page: total flights, time in the air, favorite drone, flights per drone, year by year, and flights per location](./my-stats.webp)

## Technical Approach

The project is a monorepo with three apps that deploy separately, backed by hosted services for data and sign-in:

| Part | Stack | Runs on |
|---|---|---|
| App | React + TypeScript (Vite, Redux Toolkit, Bulma) | Azure Static Web Apps |
| API | Python, FastAPI, SQLModel, Alembic | Azure Container Apps (scales to zero) |
| Marketing site | Eleventy | Azure Static Web Apps |
| Database | Serverless Postgres | Neon |
| Drone photos | Object storage | Neon |
| Sign-in | Auth0 | Auth0 |

GitHub Actions builds and deploys each part. Azure Application Insights collects telemetry from both the frontend and the backend.

The UI is designed for a phone first, since you log flights at the field. On mobile there is a bottom tab bar with Log Flight one tap away.
Forms switch to a two-column layout on desktop.

## Status

The web MVP feature set is built and deployed. Recent work went into the drone and battery details pages,
decommissioning, and polishing the forms for desktop.

Next up:
- **Clubs**: create or join a club, with a scoreboard of flights per member
- Battery-health statistics
- A maintenance and repair log for each drone
- Data export (CSV/PDF)
- Native iPhone and Android apps on the same API, with offline logging and sync
