---
title: "Project Greenfly"
description: "A web app for logging flights on RC aircraft: track drones, battery packs, locations, flight time, and per-drone and per-battery statistics."
pubDate: "2025-10-10"
badge: "WIP"
tags: ["web", "app", "rc", "drones"]
---

## Overview

If you fly RC aircraft seriously, you build up data: which packs you flew, how long, where, and on which airframe.
Most pilots track this in a spreadsheet or not at all.

Project Greenfly is a web app for doing this properly. You log each flight, and the app keeps a history of every
drone and battery pack you own. "Drone" covers any RC aircraft: multirotor, fixed-wing, or heli.

The web app is live at [projectgreenfly.com](https://projectgreenfly.com), with Google sign-in.

## What works today

### Log Flight
Logging a flight is the main job, so the Log Flight form is the home page, and a "+ Log Flight" button sits on every screen.
A new account with no drones or batteries gets a two-step setup screen instead, because you can't log a flight without both.

Each flight records:
- Date and duration (type bare digits and it formats them as `MM:SS`)
- Which drone
- One or more battery packs, each with its own end voltage
- Location (optional; your locations are private to you)
- Wind, temperature, and notes

The battery picker shows only packs that are compatible with the selected drone. Packs you fly most often with that drone come first.
After you save, the form resets for the next pack.

### Drones
- Pick the manufacturer and model from a shared catalog, or add one if it's missing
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

### Flights, Stats, and Settings
- Browse, edit, and delete flights, and filter by drone or battery (type-to-filter, sorted A–Z)
- A **My Stats** page with totals across all your flying
- Metric or imperial units for temperature and wind
- A bulk CSV import for drones, batteries, and flights, so an existing spreadsheet doesn't have to be typed in again

## Technical Approach

The project is a monorepo with three apps that deploy separately:

| Part | Stack | Runs on |
|---|---|---|
| App | React + TypeScript (Vite, Redux Toolkit, Bulma) | Azure Static Web Apps |
| API | Python, FastAPI, SQLModel, Alembic | Azure Container Apps (scales to zero) |
| Marketing site | Eleventy | Azure Static Web Apps |

Data lives in **Neon** serverless Postgres, and drone photos live in Neon Object Storage. **Auth0** handles sign-in.
GitHub Actions builds and deploys each part. Azure Application Insights collects telemetry from both the frontend and the backend.

The UI is designed for a phone first, since you log flights at the field. On mobile there's a bottom tab bar with Log Flight one tap away.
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
