# TurfBook BD

A MERN turf-reservation application with protected user/admin dashboards, payment-proof uploads, review eligibility and collision-safe booking logic.

## Run locally

1. Copy `server/.env.example` to `server/.env` and set `MONGO_URI`, `JWT_SECRET`, `CLIENT_URL` and Cloudinary credentials.
2. `cd server && npm install && npm run seed && npm run dev`
3. `cd client && npm install && npm run dev`

## Deploy

- Deploy `server` to Render using `render.yaml`; set its environment variables in Render.
- Deploy `client` to Vercel (Root Directory: `client`) and set `VITE_API_URL` to the Render URL plus `/api`.

Seed admin: `admin@turfbook.bd` / `Admin123!` (change after first login).
