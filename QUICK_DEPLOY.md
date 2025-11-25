# ⚡ Quick Deploy Guide - Render

## 🎯 5-Minute Quick Start

### Step 1: Push to Git
```bash
git add .
git commit -m "Ready for deployment"
git push origin main
```

### Step 2: Create Static Site on Render
1. Go to [render.com](https://render.com) → **New +** → **Static Site**
2. Connect your repository
3. Configure:
   - **Name:** `montra-restaurant`
   - **Build Command:** `npm install && npm run build`
   - **Publish Directory:** `build`

### Step 3: Add Environment Variables
In Render dashboard → Environment tab, add:
- `REACT_APP_FIREBASE_API_KEY`
- `REACT_APP_FIREBASE_AUTH_DOMAIN`
- `REACT_APP_FIREBASE_DB_URL`
- `REACT_APP_FIREBASE_PROJECT_ID`
- `REACT_APP_FIREBASE_STORAGE_BUCKET`
- `REACT_APP_FIREBASE_MESSAGING_ID`
- `REACT_APP_FIREBASE_APP_ID`
- `REACT_APP_FIREBASE_MEASUREMENT_ID`

### Step 4: Deploy
Click **"Create Static Site"** and wait for build to complete!

### Step 5: Update Firebase
Add your Render URL to Firebase Console → Authentication → Settings → Authorized domains

---

## 📋 Required Settings Summary

| Setting | Value |
|---------|-------|
| **Service Type** | Static Site |
| **Build Command** | `npm install && npm run build` |
| **Publish Directory** | `build` |
| **Branch** | `main` |
| **Auto-Deploy** | ✅ Enabled |

---

## 🔗 Your App Will Be Live At:
`https://montra-restaurant.onrender.com`

*(or your custom domain if configured)*

---

For detailed instructions, see [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)

