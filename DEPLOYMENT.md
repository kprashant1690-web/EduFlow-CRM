# Deployment Guide — EduFlow CRM

This guide covers a free/low-cost production deployment: **MongoDB Atlas** (database) + **Render or Railway** (backend API) + **Vercel or Netlify** (frontend). Any Node-compatible host works the same way.

---

## 1. Database — MongoDB Atlas

1. Create a free cluster at https://www.mongodb.com/cloud/atlas.
2. Add a database user (username/password) under **Database Access**.
3. Under **Network Access**, allow your deployment host's IP (or `0.0.0.0/0` for simplicity during setup).
4. Copy the connection string, e.g.
   `mongodb+srv://<user>:<password>@cluster0.mongodb.net/eduflow_crm?retryWrites=true&w=majority`

---

## 2. Backend — Render (or Railway/any Node host)

1. Push the `backend/` folder to a Git repository (or the whole monorepo — Render lets you set a root directory).
2. On Render: **New → Web Service** → connect your repo.
   - **Root directory:** `backend`
   - **Build command:** `npm install`
   - **Start command:** `npm start`
   - **Environment variables:**
     | Key | Value |
     |---|---|
     | `MONGO_URI` | your Atlas connection string |
     | `JWT_SECRET` | a long random string (`openssl rand -base64 32`) |
     | `JWT_EXPIRES_IN` | `7d` |
     | `CLIENT_URL` | your deployed frontend URL (set after step 3) |
     | `NODE_ENV` | `production` |
     | `PORT` | Render sets this automatically — no action needed |
3. Deploy. Once live, note the API URL, e.g. `https://eduflow-crm-api.onrender.com`.
4. Seed production data once (locally, pointing at Atlas):
   ```bash
   MONGO_URI="<atlas-uri>" npm run seed
   ```
   Or run it as a one-off job/shell on the host.

---

## 3. Frontend — Vercel (or Netlify)

1. Push `frontend/` to Git (same repo is fine).
2. On Vercel: **New Project** → set **Root Directory** to `frontend`.
3. Since the frontend calls relative `/api/...` paths (see `src/services/api.js`), either:
   - **Option A (recommended):** add a `vercel.json` rewrite so `/api/*` proxies to your Render backend:
     ```json
     {
       "rewrites": [
         { "source": "/api/:path*", "destination": "https://eduflow-crm-api.onrender.com/api/:path*" }
       ]
     }
     ```
   - **Option B:** change `baseURL` in `src/services/api.js` to your full backend URL and ensure `CORS`/`CLIENT_URL` on the backend matches your Vercel domain.
4. Build command: `npm run build`, output directory: `dist`.
5. Deploy. Update the backend's `CLIENT_URL` env var to this Vercel domain and redeploy the backend so CORS allows it.

---

## 4. Docker (alternative, self-hosted)

**backend/Dockerfile**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 5000
CMD ["node", "server.js"]
```

**frontend/Dockerfile**
```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Run with a `docker-compose.yml` that also spins up `mongo:6` for local/self-hosted deployments, wiring `MONGO_URI=mongodb://mongo:27017/eduflow_crm`.

---

## 5. Post-Deployment Checklist

- [ ] `/api/health` returns `200` on the deployed backend.
- [ ] Login works end-to-end from the deployed frontend.
- [ ] CORS: `CLIENT_URL` on backend exactly matches the frontend's deployed origin (no trailing slash).
- [ ] Rotate `JWT_SECRET` to a unique production value (never reuse the `.env.example` placeholder).
- [ ] Lock down `/auth/register` behind admin auth before going live (see README §7).
- [ ] Enable MongoDB Atlas automated backups.
- [ ] Add monitoring/alerting (e.g., UptimeRobot on `/api/health`, or your host's built-in metrics).
