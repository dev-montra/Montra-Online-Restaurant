# 🚀 Deployment Guide: Montra Restaurant to Render

This guide will walk you through deploying your React application to Render step by step.

## 📋 Prerequisites

Before starting, ensure you have:
- ✅ A Render account (sign up at [render.com](https://render.com))
- ✅ Your project pushed to a Git repository (GitHub, GitLab, or Bitbucket)
- ✅ Firebase project configured with all credentials
- ✅ Node.js installed locally (for testing builds)

---

## 📝 Step 1: Prepare Your Project

### 1.1 Create Environment Variables File (Optional but Recommended)

Create a `.env.example` file in your project root to document required environment variables:

```env
REACT_APP_FIREBASE_API_KEY=your_api_key_here
REACT_APP_FIREBASE_AUTH_DOMAIN=your_auth_domain_here
REACT_APP_FIREBASE_DB_URL=your_database_url_here
REACT_APP_FIREBASE_PROJECT_ID=your_project_id_here
REACT_APP_FIREBASE_STORAGE_BUCKET=your_storage_bucket_here
REACT_APP_FIREBASE_MESSAGING_ID=your_messaging_id_here
REACT_APP_FIREBASE_APP_ID=your_app_id_here
REACT_APP_FIREBASE_MEASUREMENT_ID=your_measurement_id_here
```

**Note:** Add `.env` to your `.gitignore` file (if not already present) to keep your secrets safe.

### 1.2 Test Your Build Locally

Before deploying, test that your build works:

```bash
npm install
npm run build
```

If the build succeeds, you're ready to deploy!

### 1.3 Commit and Push to Git

Make sure all your changes are committed and pushed to your repository:

```bash
git add .
git commit -m "Prepare for deployment"
git push origin main
```

---

## 🌐 Step 2: Create Render Account and Connect Repository

### 2.1 Sign Up/Login to Render

1. Go to [render.com](https://render.com)
2. Click **"Get Started for Free"** or **"Sign In"**
3. Sign up using GitHub, GitLab, or email

### 2.2 Connect Your Git Repository

1. After logging in, click **"New +"** in the top right
2. Select **"Static Site"** (for React apps)
3. Connect your Git provider (GitHub/GitLab/Bitbucket)
4. Authorize Render to access your repositories
5. Select your **Montra-Online-Restaurant** repository

---

## ⚙️ Step 3: Configure Static Site on Render

### 3.1 Basic Configuration

Fill in the following details:

- **Name:** `montra-restaurant` (or your preferred name)
- **Branch:** `main` (or your default branch)
- **Root Directory:** Leave empty (or specify if your React app is in a subdirectory)
- **Build Command:** `npm install && npm run build`
- **Publish Directory:** `build`

### 3.2 Environment Variables Configuration

Click on **"Environment"** tab and add all your Firebase environment variables:

1. Click **"Add Environment Variable"**
2. Add each variable one by one:

```
REACT_APP_FIREBASE_API_KEY = [Your Firebase API Key]
REACT_APP_FIREBASE_AUTH_DOMAIN = [Your Firebase Auth Domain]
REACT_APP_FIREBASE_DB_URL = [Your Firebase Database URL]
REACT_APP_FIREBASE_PROJECT_ID = [Your Firebase Project ID]
REACT_APP_FIREBASE_STORAGE_BUCKET = [Your Firebase Storage Bucket]
REACT_APP_FIREBASE_MESSAGING_ID = [Your Firebase Messaging Sender ID]
REACT_APP_FIREBASE_APP_ID = [Your Firebase App ID]
REACT_APP_FIREBASE_MEASUREMENT_ID = [Your Firebase Measurement ID]
```

**Where to find Firebase credentials:**
- Go to [Firebase Console](https://console.firebase.google.com/)
- Select your project
- Click the gear icon ⚙️ → **Project Settings**
- Scroll down to **"Your apps"** section
- Click on the web app (or create one if needed)
- Copy the `firebaseConfig` values

### 3.3 Advanced Settings (Optional)

- **Node Version:** Render will auto-detect, but you can specify (e.g., `18.x` or `20.x`)
- **Auto-Deploy:** Enable to automatically deploy on every push to main branch
- **Pull Request Previews:** Enable to create preview deployments for PRs

---

## 🚀 Step 4: Deploy

### 4.1 Start Deployment

1. Review all your settings
2. Click **"Create Static Site"**
3. Render will start building your application
4. You'll see a build log in real-time

### 4.2 Monitor Build Process

Watch the build log for:
- ✅ Dependencies installation
- ✅ Build compilation
- ✅ Any errors or warnings

**Common build issues:**
- If build fails, check the logs for missing dependencies or TypeScript errors
- Ensure all environment variables are set correctly
- Verify Node.js version compatibility

---

## 🔗 Step 5: Configure Custom Domain (Optional)

### 5.1 Get Your Render URL

After successful deployment, Render provides a URL like:
```
https://montra-restaurant.onrender.com
```

### 5.2 Add Custom Domain

1. Go to your site settings
2. Click **"Custom Domains"**
3. Add your domain name
4. Follow Render's DNS configuration instructions
5. Update your domain's DNS records as instructed

---

## 🔧 Step 6: Post-Deployment Configuration

### 6.1 Update Firebase Authorized Domains

1. Go to Firebase Console → Authentication → Settings
2. Add your Render URL to **"Authorized domains"**:
   - `montra-restaurant.onrender.com`
   - Your custom domain (if applicable)

### 6.2 Test Your Application

Visit your deployed URL and test:
- ✅ Homepage loads correctly
- ✅ Firebase authentication works
- ✅ Database operations function properly
- ✅ Image uploads work (Firebase Storage)
- ✅ All routes are accessible

### 6.3 Fix Routing Issues (If Any)

If you encounter 404 errors on direct route access:

Create a `_redirects` file in your `public` folder:

```
/*    /index.html   200
```

Then rebuild and redeploy.

---

## 🔄 Step 7: Continuous Deployment Setup

### 7.1 Enable Auto-Deploy

1. Go to your site settings
2. Under **"Auto-Deploy"**, ensure it's enabled
3. Every push to your main branch will trigger a new deployment

### 7.2 Manual Deploy

To manually trigger a deployment:
1. Go to your site dashboard
2. Click **"Manual Deploy"**
3. Select the branch/commit to deploy

---

## 📊 Step 8: Monitoring and Maintenance

### 8.1 View Deployment History

- All deployments are logged in the **"Events"** tab
- You can view build logs for each deployment
- Rollback to previous deployments if needed

### 8.2 Update Environment Variables

1. Go to **Environment** tab
2. Edit or add new variables
3. Changes take effect on next deployment

### 8.3 View Analytics

- Monitor site performance in the **"Metrics"** tab
- Track build times and deployment frequency

---

## 🐛 Troubleshooting Common Issues

### Issue 1: Build Fails
**Solution:**
- Check build logs for specific errors
- Ensure all dependencies are in `package.json`
- Verify Node.js version compatibility
- Test build locally first: `npm run build`

### Issue 2: Environment Variables Not Working
**Solution:**
- Ensure variable names start with `REACT_APP_`
- Restart deployment after adding variables
- Check for typos in variable names
- Verify values are correct

### Issue 3: 404 Errors on Routes
**Solution:**
- Add `_redirects` file in `public` folder (see Step 6.3)
- Ensure React Router is configured correctly
- Check that routes use HashRouter or BrowserRouter correctly

### Issue 4: Firebase Connection Issues
**Solution:**
- Verify all Firebase environment variables are set
- Check Firebase console for API restrictions
- Ensure Render URL is in authorized domains
- Verify Firebase project is active

### Issue 5: Images/Assets Not Loading
**Solution:**
- Check that assets are in `public` folder
- Use relative paths starting with `/` (e.g., `/img/logo.png`)
- Verify build includes all assets

---

## 📝 Quick Reference: Render Configuration Summary

```
Service Type: Static Site
Build Command: npm install && npm run build
Publish Directory: build
Node Version: Auto-detect (or specify like 18.x)
Auto-Deploy: Yes
Branch: main
```

**Required Environment Variables:**
- REACT_APP_FIREBASE_API_KEY
- REACT_APP_FIREBASE_AUTH_DOMAIN
- REACT_APP_FIREBASE_DB_URL
- REACT_APP_FIREBASE_PROJECT_ID
- REACT_APP_FIREBASE_STORAGE_BUCKET
- REACT_APP_FIREBASE_MESSAGING_ID
- REACT_APP_FIREBASE_APP_ID
- REACT_APP_FIREBASE_MEASUREMENT_ID

---

## ✅ Deployment Checklist

Before deploying, ensure:
- [ ] All code is committed and pushed to Git
- [ ] Build works locally (`npm run build`)
- [ ] All Firebase credentials are ready
- [ ] Environment variables are documented
- [ ] `.env` is in `.gitignore`
- [ ] No linter errors
- [ ] All routes tested locally
- [ ] Firebase project is active

After deployment:
- [ ] Site loads successfully
- [ ] Firebase authentication works
- [ ] Database operations function
- [ ] Images/assets load correctly
- [ ] All routes accessible
- [ ] Mobile responsiveness checked
- [ ] Custom domain configured (if applicable)
- [ ] Firebase authorized domains updated

---

## 🎉 Success!

Once deployed, your Montra Restaurant app will be live on Render!

**Next Steps:**
- Share your deployment URL
- Monitor performance and errors
- Set up custom domain (optional)
- Configure analytics (optional)
- Set up error tracking (optional)

---

## 📚 Additional Resources

- [Render Documentation](https://render.com/docs)
- [Render Static Sites Guide](https://render.com/docs/static-sites)
- [Firebase Console](https://console.firebase.google.com/)
- [React Deployment Guide](https://create-react-app.dev/docs/deployment/)

---

**Need Help?**
- Check Render's [Community Forum](https://community.render.com/)
- Review [Render Status Page](https://status.render.com/)
- Contact Render Support through dashboard

