# Track It Now

A real-time parcel delivery and live-tracking platform. Senders request a delivery, receivers accept it, nearby agents appear on a live map, and the customer follows the agent's location until the parcel arrives.

> **Learning project.** Built to understand how a full-stack, real-time system fits together (WebSockets, Redis, async Python, Docker). It is not production-ready; known gaps are listed below.

## What It Does

- **Two-step parcel flow:** the sender creates a request, the receiver accepts and shares their drop-off location, and the parcel is created.
- **Live agent discovery:** online agents are shown on a map within 3 km of the customer.
- **Assignment and tracking code:** the customer picks an agent, and a tracking code is issued to everyone involved.
- **Live location tracking:** the agent's position is streamed to the customer in real time.
- **Status lifecycle:** `created → assigned → picked_up → in_transit → delivered`, enforced at the database level.
- **Real-time notifications** for requests, assignments and status changes.
- **Role-based access** for two roles: customer and agent.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, Vite, React Router, React-Leaflet |
| Backend | FastAPI, asyncpg, Pydantic, JWT (access + refresh), Argon2 |
| Data | PostgreSQL (triggers for status rules), Redis (GEO index, Pub/Sub, refresh tokens) |
| Real-time | WebSockets |
| Infra | Docker Compose, Nginx reverse proxy |

## Architecture

```
Browser (React SPA)
      │
   Nginx :80  ── /        → Frontend
      │       ── /api,/ws → FastAPI
      ▼
FastAPI  ──► PostgreSQL   (users, parcels, deliveries, location history)
      └────► Redis        (online agents, live-location Pub/Sub, sessions)
```

Backend layers: **routers → services → repositories → PostgreSQL**, with dependency injection and role guards.

**How the real-time part works**
- Agents publish their position to Redis (`GEOADD`) and to a grid-region Pub/Sub channel, so customers only receive updates from nearby cells.
- Live delivery tracking uses one Pub/Sub channel per tracking code, fanned out to viewers over WebSockets and saved to the database.

## Run It

```bash
git clone https://github.com/Dheerajll/Track-It-Now-v1.git
cd Track-It-Now-v1
docker compose up --build
```

Open **http://localhost**. Register one account as a customer and another as an agent to try the full flow.

## Known Limitations

- WebSocket connections are held in process memory, so the backend can't scale horizontally yet.
- Authorization is incomplete (e.g. ownership checks on parcels and tracking codes).
- Secrets are committed in `docker-compose.yaml`, and JWTs are passed in WebSocket query strings.
- Notifications are not persisted server-side.
- No automated tests, CI or database migrations.

## Future Improvements

- Fix token expiry and tighten authorization
- Move secrets to environment variables
- Persistent notifications and an agent accept/decline flow
- Automated tests, CI and migrations
- Scale WebSockets through a shared broker; add routing and ETA
