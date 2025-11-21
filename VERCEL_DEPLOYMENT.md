# Vercel Deployment Guide

This guide will help you deploy AgroOx AI to Vercel.

## Prerequisites

- A Vercel account (sign up at [vercel.com](https://vercel.com))
- Git repository (GitHub, GitLab, or Bitbucket)
- Node.js 18+ installed locally (for testing)

## Quick Deployment

### Option 1: Deploy via Vercel Dashboard (Recommended)

1. **Push your code to GitHub/GitLab/Bitbucket**
   ```bash
   git add .
   git commit -m "Prepare for Vercel deployment"
   git push origin main
   ```

2. **Import Project in Vercel**
   - Go to [vercel.com/new](https://vercel.com/new)
   - Click "Import Git Repository"
   - Select your repository
   - Vercel will auto-detect Vite configuration

3. **Configure Build Settings**
   - **Framework Preset:** Vite
   - **Root Directory:** `agroox-innovations-main` (if your project is in a subdirectory)
   - **Build Command:** `npm run build` (auto-detected)
   - **Output Directory:** `dist` (auto-detected)
   - **Install Command:** `npm install` (auto-detected)

4. **Deploy**
   - Click "Deploy"
   - Wait for build to complete
   - Your app will be live at `https://your-project.vercel.app`

### Option 2: Deploy via Vercel CLI

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Navigate to project directory**
   ```bash
   cd agroox-innovations-main
   ```

3. **Login to Vercel**
   ```bash
   vercel login
   ```

4. **Deploy**
   ```bash
   vercel
   ```
   - Follow the prompts
   - For production: `vercel --prod`

## Configuration Files

### vercel.json
Already configured with:
- Build command: `npm run build`
- Output directory: `dist`
- Framework: `vite`
- SPA routing: All routes redirect to `/index.html`

### .vercelignore
Excludes unnecessary files from deployment:
- Python service files
- Docker files
- Development documentation

## Environment Variables (Optional)

If you need to connect to a backend API, add these in Vercel Dashboard:

1. Go to Project Settings → Environment Variables
2. Add variables (if needed):
   - `VITE_API_URL` - Your backend API URL
   - `VITE_FIREBASE_API_KEY` - Firebase API key (if using Firebase)
   - `VITE_FIREBASE_AUTH_DOMAIN` - Firebase auth domain

**Note:** All Vite environment variables must be prefixed with `VITE_`

## Build Verification

Before deploying, test the build locally:

```bash
cd agroox-innovations-main
npm install
npm run build
npm run preview
```

Visit `http://localhost:4173` to verify the build works.

## Troubleshooting

### Build Fails

1. **Check Node.js version**
   - Vercel uses Node.js 18.x by default
   - You can specify version in `package.json`:
     ```json
     "engines": {
       "node": ">=18.0.0"
     }
     ```

2. **Clear cache and rebuild**
   - In Vercel Dashboard: Settings → General → Clear Build Cache

3. **Check build logs**
   - View detailed logs in Vercel Dashboard → Deployments → Click on failed deployment

### Routes Not Working (404 errors)

- The `vercel.json` already includes SPA routing configuration
- All routes should redirect to `/index.html`
- If issues persist, verify `vercel.json` is in the root directory

### Assets Not Loading

- Ensure all assets are in `public/` or imported in components
- Check that image paths are correct
- Verify `vite.config.ts` has correct path aliases

### TypeScript Errors

- The project uses relaxed TypeScript settings for faster development
- If you see type errors, they won't block the build
- To enable strict checking, update `tsconfig.app.json`

## Post-Deployment

1. **Custom Domain** (Optional)
   - Go to Project Settings → Domains
   - Add your custom domain
   - Update DNS records as instructed

2. **Analytics** (Optional)
   - Enable Vercel Analytics in Project Settings
   - Track page views and performance

3. **Preview Deployments**
   - Every push to a branch creates a preview deployment
   - Perfect for testing before merging to main

## Continuous Deployment

Vercel automatically deploys:
- **Production:** Every push to `main` branch
- **Preview:** Every push to other branches
- **Pull Requests:** Creates preview deployment with comments

## Support

For issues:
- Check [Vercel Documentation](https://vercel.com/docs)
- View build logs in Vercel Dashboard
- Contact: Sadman Sakib (01685071811)

---

**Your app is now live on Vercel! 🚀**

