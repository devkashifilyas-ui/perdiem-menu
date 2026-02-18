# Per Diem – Menu Platform

A full-stack menu display app built for the Per Diem coding challenge. Connects to Square's Catalog and Locations APIs with a secure backend proxy, Redis caching, and a mobile-first React frontend.

## Live Demo
> [Add your deployment URL here]

### Quick Demo (No Installation Required)
Open `demo.html` in any browser to see the UI and interactions without setting up the backend. This standalone demo shows:
- Location selector with persistence
- Category tabs and navigation
- Menu items with variations
- Search with highlighting
- Loading states, empty states, error states
- Dark mode toggle
- Mobile-first responsive design

## Stack

| Layer | Tech |
|---|---|
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| API | Square Catalog + Locations API |
| Cache | Redis (with in-memory fallback) |
| Tests | Jest, Supertest, React Testing Library, Playwright |
| Deploy | Docker + docker-compose |

## Quick Start

### Option 1 – Docker (recommended)

```bash
cp .env.example .env
# Add your SQUARE_ACCESS_TOKEN to .env
docker-compose up
```

App runs at http://localhost:3000

### Option 2 – Local dev

```bash
# Root
npm install

# Backend
cd backend && npm install && npm run dev

# Frontend (new terminal)
cd frontend && npm install && npm run dev
```

## Environment Variables

Copy `.env.example` to `.env` and fill in:

```
SQUARE_ACCESS_TOKEN=     # From Square Developer Dashboard (Sandbox)
SQUARE_ENVIRONMENT=      # sandbox or production
PORT=4000
FRONTEND_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:4000
REDIS_URL=               # Optional - falls back to in-memory cache
```

## API Endpoints

```
GET  /api/locations                          # All active Square locations
GET  /api/catalog?location_id=<ID>           # Menu items grouped by category
GET  /api/catalog/categories?location_id=<ID># Categories with item counts
POST /api/webhooks/square                    # Cache busting on catalog update
GET  /health                                 # Health check
```

All responses follow:
```json
{ "success": true, "data": { ... } }
{ "success": false, "error": { "code": "...", "message": "...", "statusCode": 400 } }
```

## Running Tests

```bash
# Backend unit + integration tests
cd backend && npm test

# Frontend component tests
cd frontend && npm test

# E2E tests (requires running app)
cd frontend && npm run test:e2e
```

## Architecture Decisions

**Monorepo structure** – Backend and frontend live in one repo for simpler deployment and shared type awareness. Easy to split if needed.

**Backend proxy pattern** – Square access token never touches the frontend. All API calls go through the Express proxy which handles auth, pagination, and data shaping.

**Pagination handled transparently** – The backend loops through Square's cursor-based pagination and returns a single flat response to the frontend. Frontend never sees pagination complexity.

**Caching strategy** – Redis when available, in-memory NodeCache as fallback. TTL is 5 minutes for catalog data, 10 minutes for locations. Cache keys are per-location so busting one location doesn't affect others.

**Webhook cache busting** – Square sends `catalog.version.updated` when a merchant updates their menu. The webhook handler verifies HMAC-SHA256 signature and busts all catalog cache keys, ensuring merchants see their changes without waiting for TTL expiry.

**Error mapping** – Square API errors are never passed raw to the frontend. Each error type maps to a clean, human-readable response with appropriate HTTP status codes.

**Mobile-first design** – Built and tested at 375px viewport first. Uses CSS custom properties for consistent theming with dark mode support.

## Trade-offs and Limitations

- No authentication/ACL as per the spec
- Search is client-side only (filtering already-fetched data)
- In-memory cache doesn't survive server restarts (Redis recommended for production)
- Square Sandbox data is limited; real merchant catalog may have edge cases

## Screenshots

> Add screenshots or Loom link here
