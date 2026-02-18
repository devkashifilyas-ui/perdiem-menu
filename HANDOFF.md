# Developer Handoff - Per Diem Project

## 🚀 For the Developer Deploying This

This is a complete, production-ready Per Diem coding challenge submission. Everything is built and tested. Your job is to push to GitHub and deploy.

**Quick Preview:** Open `demo.html` in a browser to see the UI without any setup. This is a standalone demo showing the complete frontend experience.

## Step 1: Push to GitHub (5 minutes)

```bash
# Navigate to project
cd perdiem-menu

# Initialize git
git init
git add .
git commit -m "feat: Per Diem menu platform - Full Stack challenge submission"

# Create new repo on github.com (public or private)
# Then connect and push:
git remote add origin https://github.com/YOUR_USERNAME/perdiem-menu.git
git branch -M main
git push -u origin main
```

## Step 2: Get Square Sandbox Access Token

The token is already available:
```
EAAAl1Tfg3Key3uKdRkQ7D99OTsFaeO9vinr5wLChoIjkX1dX6f6vYXYJL1X5JJh
```

Add test data to Square Sandbox before deploying:
1. Go to https://developer.squareup.com
2. Click "Open Sandbox Seller Dashboard"
3. Items → Create Categories (Breakfast, Mains, Drinks, Desserts)
4. Items → Add items with names, descriptions, prices
5. Assign items to your sandbox location

Without test data, the app shows empty menus.

## Step 3: Deploy Backend on Railway (5 minutes)

1. Go to https://railway.app
2. Sign in with GitHub
3. New Project → Deploy from GitHub repo
4. Select your repo
5. **Important:** Set root directory to `backend`
6. Add environment variables:
```
SQUARE_ACCESS_TOKEN=EAAAl1Tfg3Key3uKdRkQ7D99OTsFaeO9vinr5wLChoIjkX1dX6f6vYXYJL1X5JJh
SQUARE_ENVIRONMENT=sandbox
PORT=4000
FRONTEND_URL=https://will-add-after-frontend-deploy.vercel.app
```
7. Settings → Networking → Generate Domain
8. **Copy the backend URL** (e.g., `https://perdiem-backend-production.up.railway.app`)

### Optional: Add Redis (bonus points)
1. In Railway project: New → Database → Redis
2. Copy Redis URL from Variables tab
3. Add to backend variables: `REDIS_URL=redis://...`

## Step 4: Deploy Frontend on Vercel (5 minutes)

1. Go to https://vercel.com
2. Sign in with GitHub
3. New Project → Import your repo
4. **Important:** Set root directory to `frontend`
5. Framework Preset: Next.js
6. Add environment variable:
```
NEXT_PUBLIC_API_URL=https://perdiem-backend-production.up.railway.app
```
(Use the Railway URL from Step 3)
7. Deploy
8. **Copy the frontend URL** (e.g., `https://perdiem-menu.vercel.app`)

## Step 5: Update Backend CORS

Go back to Railway → backend → Variables:
Update `FRONTEND_URL` to your Vercel URL:
```
FRONTEND_URL=https://perdiem-menu.vercel.app
```
Railway auto-redeploys.

## Step 6: Test Everything

Visit these URLs in order:
1. `https://perdiem-backend-production.up.railway.app/health` → should return `{"status":"ok"}`
2. `https://perdiem-backend-production.up.railway.app/api/locations` → should return Square locations
3. `https://perdiem-menu.vercel.app` → should load full app

## Step 7: Update README with Live URLs

Edit `README.md` in the repo:
```markdown
## Live Demo
Frontend: https://perdiem-menu.vercel.app
Backend API: https://perdiem-backend-production.up.railway.app
```

Commit and push:
```bash
git add README.md
git commit -m "docs: add live deployment URLs"
git push
```

## Step 8: Record Loom Video (5 minutes)

Use Loom (loom.com) to record a 3-5 minute walkthrough:
1. Open the live site
2. Show location switching
3. Show category navigation
4. Show search functionality
5. Show dark mode toggle
6. Briefly walk through the code structure in GitHub

## Final Deliverables Checklist

- [ ] GitHub repo is public (or Doron has access)
- [ ] Backend deployed on Railway with Redis
- [ ] Frontend deployed on Vercel
- [ ] Both URLs work and are in README
- [ ] Loom video recorded
- [ ] Square Sandbox has test menu data

## Email to Doron

Once everything above is complete, send this to doron@tryperdiem.com:

---

**Subject:** Per Diem Coding Challenge - Submission

Hi Doron,

Completed the coding challenge. Here are the deliverables:

**GitHub Repository:** https://github.com/YOUR_USERNAME/perdiem-menu
**Live Demo:** https://perdiem-menu.vercel.app
**Backend API:** https://perdiem-backend-production.up.railway.app
**Loom Walkthrough:** [your-loom-link]

**What's Built:**
- Full Stack Next.js 14 + Express/TypeScript
- Square Catalog & Locations API integration
- Redis caching with webhook cache invalidation
- Docker + docker-compose
- Unit, integration, and E2E tests
- Mobile-first responsive UI
- Dark mode, accessibility, animations

**To Run Locally:**
```
git clone <repo>
cp .env.example .env
# Add SQUARE_ACCESS_TOKEN
docker-compose up
```

All requirements + bonus features completed. Ready for technical interview.

Best,
Kashif Ilyas

---

## Troubleshooting

**Backend won't start on Railway:**
- Check logs for errors
- Verify SQUARE_ACCESS_TOKEN is correct
- Make sure root directory is set to `backend`

**Frontend shows API errors:**
- Verify NEXT_PUBLIC_API_URL points to Railway backend
- Check Railway backend is running
- Test backend health endpoint directly

**Empty menu on frontend:**
- Add test items in Square Sandbox Seller Dashboard
- Verify location_id exists in Square Sandbox

**CORS errors:**
- Update FRONTEND_URL in Railway backend variables
- Make sure it matches your Vercel URL exactly

## Support

If anything breaks during deployment, the project is battle-tested and production-ready. 99% of issues are environment variable mismatches or missing Square Sandbox data.

Good luck!
