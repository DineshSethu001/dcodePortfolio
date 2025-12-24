# Deploying to Vercel - Complete Guide

## Prerequisites
- Vercel account (sign up at https://vercel.com)
- Git repository (GitHub, GitLab, or Bitbucket)
- Environment variables ready

## Method 1: Deploy via Vercel CLI (Quickest)

### Step 1: Login to Vercel
```bash
cd client
npx vercel login
```

### Step 2: Deploy
```bash
npx vercel
```

Follow the prompts:
- **Set up and deploy?** → Yes
- **Which scope?** → Select your account
- **Link to existing project?** → No (for first deployment)
- **What's your project's name?** → Enter a name (e.g., `portfolio`)
- **In which directory is your code located?** → `./` (current directory)
- **Want to override the settings?** → No

### Step 3: Set Environment Variables
After deployment, add your environment variable:
```bash
npx vercel env add NEXT_PUBLIC_WEB3FORMS_KEY
```
Enter your Web3Forms API key when prompted.

### Step 4: Redeploy with Environment Variables
```bash
npx vercel --prod
```

---

## Method 2: Deploy via GitHub Integration (Recommended)

### Step 1: Push Code to GitHub
```bash
# Make sure you're in the project root
cd /run/media/dcode/primary/p

# Stage and commit your changes
git add .
git commit -m "Ready for Vercel deployment"

# Push to GitHub
git push origin main
```

### Step 2: Import Project on Vercel
1. Go to https://vercel.com/new
2. Click **Import Git Repository**
3. Select your GitHub repository
4. Click **Import**

### Step 3: Configure Project Settings
- **Framework Preset:** Next.js (auto-detected)
- **Root Directory:** `client` (important!)
- **Build Command:** `npm run build` (default)
- **Output Directory:** `.next` (default)
- **Install Command:** `npm install` (default)

### Step 4: Add Environment Variables
In the Vercel dashboard:
1. Go to **Settings** → **Environment Variables**
2. Add:
   - **Name:** `NEXT_PUBLIC_WEB3FORMS_KEY`
   - **Value:** Your Web3Forms API key
   - **Environment:** Production, Preview, Development (select all)
3. Click **Save**

### Step 5: Deploy
Click **Deploy** button. Vercel will:
- Install dependencies
- Build your Next.js app
- Deploy to production

---

## Important Configuration

### Root Directory Setup
Since your Next.js app is in the `client` folder, you need to configure Vercel:

**Option A: Using vercel.json (Recommended)**
Create `vercel.json` in the project root with:
```json
{
  "buildCommand": "cd client && npm run build",
  "outputDirectory": "client/.next",
  "installCommand": "cd client && npm install",
  "devCommand": "cd client && npm run dev"
}
```

**Option B: In Vercel Dashboard**
Set **Root Directory** to `client` in project settings.

---

## Environment Variables Required

Make sure to add these in Vercel Dashboard → Settings → Environment Variables:

- `NEXT_PUBLIC_WEB3FORMS_KEY` - Your Web3Forms API key

---

## Post-Deployment

### Custom Domain (Optional)
1. Go to **Settings** → **Domains**
2. Add your custom domain
3. Follow DNS configuration instructions

### Automatic Deployments
- Every push to `main` branch → Production deployment
- Every pull request → Preview deployment

---

## Troubleshooting

### Build Fails
- Check build logs in Vercel dashboard
- Ensure all dependencies are in `package.json`
- Verify environment variables are set

### Environment Variables Not Working
- Make sure variable names start with `NEXT_PUBLIC_` for client-side access
- Redeploy after adding environment variables
- Check variable is added to correct environment (Production/Preview/Development)

### Root Directory Issues
- Ensure `Root Directory` is set to `client` in Vercel settings
- Or use `vercel.json` configuration file

---

## Quick Commands Reference

```bash
# Deploy to preview
npx vercel

# Deploy to production
npx vercel --prod

# View deployments
npx vercel ls

# View logs
npx vercel logs

# Remove deployment
npx vercel remove
```

