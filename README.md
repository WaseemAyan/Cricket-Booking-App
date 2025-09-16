## Indoor Cricket Booking System (Next.js + Express + Postgres)

Docker-ready full-stack app for booking an indoor cricket court. MVP uses local file storage for payment screenshots and manual admin verification.

### Stack
- Frontend: Next.js (React) + TailwindCSS
- Backend: Node.js (Express with TypeScript)
- Database: PostgreSQL
- File uploads: local folder storage (`backend/uploads`)
- Deployment: Docker Compose

### Quick Start (Docker)
1. Copy environment templates and adjust if needed:
   - Backend env: see `backend/.env.example`
   - Frontend env: see `frontend/.env.example`

2. Build and start all services:
```bash
docker compose up -d --build
```

3. Services:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:4000
   - Postgres: localhost:5432 (user: `postgres`, pass: `postgres`, db: `cricket`)

The backend runs DB migrations automatically on container start.

### Development (optional, without Docker)
Prereqs: Node 20+, pnpm/npm, local Postgres.

1. Start Postgres and create DB `cricket`.
2. Backend:
```bash
cd backend
cp .env.example .env
npm install
npm run migrate:dev
npm run dev
```
3. Frontend:
```bash
cd ../frontend
cp .env.example .env.local
npm install
npm run dev
```

### Booking Rules
- Day section: 10:00–18:00
  - Rates: 1h = Rs1500, 2h = Rs2800
- Night section: 18:00–24:00
  - Rate: 1h = Rs1800
- Only 1h or 2h bookings allowed
- Status flow: PENDING_PAYMENT → CONFIRMED → CANCELLED
- Overlaps prevented at DB level via exclusion constraint
- Payments: user uploads Easypaisa transaction ID + screenshot; admin confirms/cancels

### API Summary
- POST `/bookings` → create (PENDING_PAYMENT)
- GET `/bookings/:id` → fetch booking
- POST `/bookings/:id/upload` → upload txn ID + screenshot
- POST `/admin/bookings/:id/confirm` → confirm
- POST `/admin/bookings/:id/cancel` → cancel
- GET `/availability?date=YYYY-MM-DD` → available slots
- (Admin) GET `/admin/bookings?date=YYYY-MM-DD` → list bookings (MVP)

### Notes
- Times stored/processed in UTC. Frontend displays local times.
- Screenshots saved under `backend/uploads`. In Docker, this is a named volume.
- Rates and a default court are seeded via migrations.
