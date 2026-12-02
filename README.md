# VECTRA Aerospace — Next-Generation Autonomous Drone Delivery Platform

Full-stack autonomous drone delivery management platform built with React, TypeScript, Tailwind CSS, Framer Motion, Three.js / React Three Fiber, Node.js, Express.js, and PostgreSQL (supports both external PostgreSQL via `DATABASE_URL` and zero-config embedded PostgreSQL via PGlite).

## Quick Start

```bash
npm run dev
```

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:4000

## Demo Accounts

### Customer Portal (`/login`)
- **Customer ID / Email**: `CUST-1001` or `elena.vance@horizonmed.io`
- **Password**: `Vectra@2026`
- **OTP Verification**: Generated per login; shown in the UI banner when no external SMTP provider is configured.

### Admin Portal (`/login?tab=admin`)
- **Admin ID**: `ADM-001`
- **Password**: `AdminOps@2026`
- **CAPTCHA**: Solved interactively on the login screen
- **Email OTP**: Generated per login (shown in simulated demo banner unless SMTP is configured)
- **Hardware MFA Pin**: `882410`

## Optional Environment Variables (`server/.env` & `client/.env`)

- `DATABASE_URL`: Standard PostgreSQL connection string (falls back to embedded PGlite at `server/data/pgdata` automatically).
- `JWT_SECRET`: JWT signing key.
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`: Live email OTP delivery.
- `VITE_GOOGLE_MAPS_API_KEY`: Optional Google Maps JavaScript API key (can also be entered directly in the Map Tracking UI).

## Telemetry Notice

All map coordinates, flight velocities, and battery curves use explicitly labeled **simulated demo telemetry** unless connected to an authorized telemetry source. Real-world autonomous flight commands are intentionally disabled.
