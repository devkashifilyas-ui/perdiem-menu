# Deployment Guide – Per Diem

## Option A: Railway (Backend + Frontend + Redis) – Recommended

### Step 1 – Push to GitHub first
```bash
cd perdiem
git init
git add .
git commit -m "feat: initial Per Diem menu platform"
# Create repo on github.com then:
git remote add origin https://github.com/YOUR_USERNAME/perdiem-menu.git
git push -u origin main
```

### Step 2 – Deploy Backend on Railway
1. Go to https://railway.app and sign in with GitHub
2. Click "New Project" → "Deploy from GitHub repo"
3. Select your repo → select the `backend` folder as root
4. Railway auto-detects Node.js and builds it
5. Go to "Variables" tab and add:
   ```
   SQUARE_ACCESS_TOKEN=EAAAlsb-sandbox-sq0idb-eBFWOg-KHw6-IAjykBfusw
   SQUARE_ENVIRONMENT=sandbox
   PORT=4000
   FRONTEND_URL=https://your-frontend.vercel.app
   ```
6. Go to "Settings" → "Networking" → click "Generate Domain"
7. Copy your backend URL e.g. `https://perdiem-backend.up.railway.app`

### Step 3 – Add Redis on Railway (bonus points)
1. In your Railway project click "New Service" → "Database" → "Redis"
2. Copy the Redis connection URL from Variables tab
3. Add to backend Variables: `REDIS_URL=redis://...`

### Step 4 – Deploy Frontend on Vercel
1. Go to https://vercel.com and sign in with GitHub
2. Click "Add New Project" → import your repo
3. Set Root Directory to `frontend`
4. Add Environment Variable:
   ```
   NEXT_PUBLIC_API_URL=https://perdiem-backend.up.railway.app
   ```
5. Click Deploy
6. Copy your frontend URL e.g. `https://perdiem-menu.vercel.app`

### Step 5 – Update Backend FRONTEND_URL
Go back to Railway backend Variables and update:
```
FRONTEND_URL=https://perdiem-menu.vercel.app
```
Railway auto-redeploys.

### Step 6 – Test live endpoints
```
https://perdiem-backend.up.railway.app/health
https://perdiem-backend.up.railway.app/api/locations
https://perdiem-menu.vercel.app
```

---

## Option B: Render (fully free)

### Backend on Render
1. Go to https://render.com → "New Web Service"
2. Connect GitHub repo, set root to `backend`
3. Build command: `npm install && npm run build`
4. Start command: `npm run start`
5. Add same environment variables as above
6. Free tier spins down after inactivity (add note in README)

### Frontend on Render (Static Site)
1. "New Static Site" → connect repo, root = `frontend`
2. Build: `npm install && npm run build && npm run export`
3. Or use Vercel for frontend (faster)

---

## After Deployment – Update README
Add to your README.md:
```
## Live Demo
Frontend: https://perdiem-menu.vercel.app
Backend API: https://perdiem-backend.up.railway.app
```

## Add Sandbox Test Data
Before sharing the URL with Doron:
1. Go to https://developer.squareup.com
2. Click "Open Sandbox Seller Dashboard"
3. Items → Create Category (Breakfast, Mains, Drinks, Desserts)
4. Items → Create Item for each category with name, description, price
5. Assign items to your sandbox location
6. Your live app will now show real Square data
