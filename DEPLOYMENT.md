# 🚀 Netlify Deployment Guide for EduNest

## ⚠️ Important Note
Netlify is primarily designed for static sites and serverless functions. Your EduNest app has:
- A persistent Express server
- SQLite database (needs persistent storage)
- Real-time features

**Recommended Approach: Split Deployment**

### Option 1: Netlify (Frontend) + Render (Backend) ✅ RECOMMENDED

**Step 1: Deploy Backend to Render**
1. Go to [render.com](https://render.com)
2. Sign up/Login with GitHub
3. Click "New +" → "Web Service"
4. Connect your GitHub repository
5. Configure:
   - **Name**: edunest-backend
   - **Root Directory**: Leave blank
   - **Build Command**: `npm install`
   - **Start Command**: `node server/index.js` (or `npx tsx server/index.ts`)
   - **Environment Variables**:
     ```
     NODE_ENV=production
     SESSION_SECRET=your-secret-key-here
     OPENAI_API_KEY=your-openai-key
     ```
6. Click "Create Web Service"
7. **Copy the deployed URL** (e.g., `https://edunest-backend.onrender.com`)

**Step 2: Deploy Frontend to Netlify**
1. Go to [netlify.com](https://netlify.com)
2. Click "Add new site" → "Import an existing project"
3. Connect your GitHub repository
4. Configure:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist/public`
   - **Environment variables**:
     ```
     VITE_API_URL=https://edunest-backend.onrender.com
     ```
5. Click "Deploy site"

**Step 3: Update Frontend API Calls**
Update your frontend to use the environment variable for API calls.

---

### Option 2: Deploy Everything to Render

1. Go to render.com
2. Create a single "Web Service"
3. It will serve both frontend and backend together
4. No code changes needed!

---

### Option 3: Deploy to Railway (Easiest)

```bash
npm i -g @railway/cli
railway login
railway up
```

Railway automatically detects your setup and deploys everything together.

---

## 📝 Quick Deploy Commands

### For Netlify CLI:
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod
```

### For Render:
Just connect via their web dashboard - no CLI needed!

---

## ✅ What I Recommend

**Use Render for the entire app** because:
- ✅ Supports persistent SQLite database
- ✅ Runs your Express server continuously
- ✅ Free tier available
- ✅ No code changes needed
- ✅ One-click deployment

Would you like me to create a Render configuration file instead?
