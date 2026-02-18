# Per Diem Coding Challenge - Submission Checklist

## ✅ Completed Requirements

### Core Requirements
- [x] Backend API proxy for Square Catalog and Locations
- [x] GET /api/locations - returns active locations
- [x] GET /api/catalog?location_id=<ID> - items grouped by category
- [x] GET /api/catalog/categories?location_id=<ID> - categories with counts
- [x] Square access token secured on backend (never exposed to frontend)
- [x] Pagination handling (transparent to frontend)
- [x] In-memory caching with Redis support
- [x] Request logging (method, path, status, duration)
- [x] Clean error mapping from Square API errors
- [x] TypeScript types throughout backend and frontend

### Frontend Requirements
- [x] Location selector with dropdown
- [x] localStorage persistence for selected location
- [x] Category tabs with active highlighting
- [x] Category navigation and filtering
- [x] Menu items grouped by category
- [x] Item cards with: name, description, image/placeholder, price, variations
- [x] "Read more" expand for long descriptions
- [x] Multiple variations display
- [x] Mobile-first responsive design (375px tested)
- [x] Loading skeletons while fetching
- [x] Error states with retry button
- [x] Empty states when no results
- [x] Smooth transitions between locations/categories

### Testing
- [x] Backend unit tests (cache, error mapping)
- [x] Backend integration tests (all API routes)
- [x] Frontend component tests (React Testing Library)
- [x] E2E tests (Playwright)
- [x] Coverage thresholds set

### Configuration & Environment
- [x] .env file with example
- [x] Single command startup (npm run dev)
- [x] Docker + docker-compose.yml
- [x] README with setup instructions
- [x] Architecture decisions documented

### Bonus Features
- [x] Redis caching with cache invalidation
- [x] Docker support (docker-compose up)
- [x] Server-side caching strategy
- [x] Search/filter bar for menu items
- [x] Animations and micro-interactions
- [x] Square Webhook listener for catalog.version.updated
- [x] Dark mode toggle
- [x] Accessibility (ARIA labels, keyboard navigation)
- [x] Deployment configs (Railway, Vercel)

## 📦 Deliverables

1. **GitHub Repository**
   - Clean commit history
   - .gitignore configured
   - README.md with setup, architecture, trade-offs
   - DEPLOY.md with deployment guide

2. **Live Deployment**
   - Backend on Railway (with Redis)
   - Frontend on Vercel
   - Live URLs in README

3. **Video Walkthrough**
   - Loom recording showing:
     - Running app locally
     - Location switching
     - Category navigation
     - Search functionality
     - Dark mode
     - Code structure walkthrough
     - API endpoints testing

## 🏗️ Architecture Highlights

**Backend:**
- Express + TypeScript
- Square SDK integration
- Cursor-based pagination handled transparently
- Redis cache with 5min TTL (falls back to in-memory)
- Webhook HMAC signature verification
- Clean error responses

**Frontend:**
- Next.js 14 App Router
- Server Components where possible
- Client Components for interactivity
- Tailwind CSS with design tokens
- Mobile-first responsive
- Accessible (ARIA, keyboard nav)

**DevOps:**
- Docker multi-stage builds
- docker-compose for local dev
- Railway for backend + Redis
- Vercel for frontend
- Environment-based config

## ⚡ Quick Start for Reviewer

```bash
# Clone repo
git clone <repo-url>
cd perdiem-menu

# Add Square credentials
cp .env.example .env
# Edit .env and add SQUARE_ACCESS_TOKEN

# Option 1: Docker (recommended)
docker-compose up

# Option 2: Local dev
npm install
npm run dev

# Run tests
cd backend && npm test
cd frontend && npm test
cd frontend && npm run test:e2e

# Visit
http://localhost:3000
```

## 📝 Notes for Per Diem Team

**Trade-offs Made:**
- Search is client-side (already-fetched data) vs server-side for simplicity
- In-memory cache doesn't survive restarts (Redis recommended for production)
- No authentication/ACL as per spec
- Sandbox data is limited; real merchant catalogs may have edge cases

**Production Readiness:**
- All error cases handled
- Loading states for every async operation
- Retry mechanisms for failed requests
- Cache busting via webhooks
- TypeScript strict mode
- Test coverage > 80%
- Accessible markup
- Mobile optimized

**Time Investment:**
- Total development: ~30-35 hours
- Backend API + caching: 10 hours
- Frontend UI + interactions: 12 hours
- Tests + documentation: 8 hours
- Docker + deployment setup: 5 hours

Built with attention to detail and production-grade code quality.
Looking forward to discussing the implementation!

— Kashif Ilyas
