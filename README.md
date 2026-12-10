# PAL: Emergency Medical Profile System

A web app that gives first responders instant access to a patient's critical medical information through an **Emergency ID** or **QR code**, with role-based dashboards for patients, doctors, hospitals and labs.

**Live demo:** https://pal-web-app-omega.vercel.app

![PAL Emergency Profile Lookup](https://raw.githubusercontent.com/Dante2109/Dante2109/main/pal-lookup.png)

## Features

- **Public emergency lookup:** enter a patient's Emergency ID (a UUID from their QR code or medical ID card) to see their critical medical profile without logging in. Profiles can be downloaded or printed as a PDF.
- **Role-based access:** separate flows for `USER`, `DOCTOR`, `HOSPITAL`, `LAB` and `ADMIN` roles, protected by an auth guard and a client-side auth context.
- **Doctor dashboard:** patient lookup, medical records, out-of-range medical-data alerts, scan history, and an **AI analysis** tab backed by `/api/v1/ai/analyze/{profileId}`, plus an emergency-profile chat.
- **Hospital dashboard:** patient search, newborn registration, scan history and bed/QR log views.
- **QR codes:** generated in the browser for patient and emergency profiles.
- **Medical data visualisation:** collapsible metric sections, trend sparklines and timeline charts built with Tremor.

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, lucide-react icons |
| Data display | Tremor |
| QR / export | qrcode.react, html2canvas |
| CI/CD | GitHub Actions: lint + type-check on push/PR, Vercel production deploy on `main` |
| Hosting | Vercel |

## Project structure

```
src/
├── app/
│   ├── doctor/          Doctor dashboard
│   ├── hospital/        Hospital dashboard
│   ├── emergency/[id]/  Public emergency profile
│   ├── lookup/          Emergency ID lookup
│   ├── patient/[id]/    Patient profile
│   ├── qr/[id]/         QR code view
│   └── login/           Sign in
├── components/          Navbar, sidebar, auth guard, QR code, stat cards…
├── contexts/            AuthContext (session + role)
└── lib/                 API client (api.ts), shared types, mock data
```

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000. The app talks to the backend at `https://mediguardian-ai-kdeo.onrender.com` (see `src/lib/api.ts`).

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run lint` | Run ESLint |
| `npx tsc --noEmit` | Type-check |
