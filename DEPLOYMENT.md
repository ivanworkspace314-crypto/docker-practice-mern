# Deployment Guide for Render

## Prerequisites
- GitHub repository with your code
- Render account (sign up at https://render.com)
- MongoDB Atlas database (already configured ✓)

## Deployment Steps

### Option 1: Using Blueprint (Recommended)

1. **Push your code to GitHub**
   ```bash
   git add .
   git commit -m "Add Render configuration"
   git push
   ```

2. **Create New Blueprint on Render**
   - Go to https://dashboard.render.com
   - Click "New" → "Blueprint"
   - Connect your GitHub repository
   - Render will detect `render.yaml` and create both services

3. **Configure Environment Variables**
   
   **For Backend (mern-backend):**
   - `DB_URL`: `mongodb+srv://ivanworkspace314_db_user:rYKQqeyTRTCeyYMK@cluster0.pvwzaya.mongodb.net/?appName=Cluster0`
   - `PORT`: `8000` (auto-set)
   
   **For Frontend (mern-frontend):**
   - `VITE_API_URL`: `https://mern-backend.onrender.com` (use your actual backend URL)

4. **Deploy**
   - Click "Apply" and Render will deploy both services

### Option 2: Manual Setup

#### Deploy Backend First:

1. Click "New" → "Web Service"
2. Connect your GitHub repo
3. Configure:
   - **Name**: mern-backend
   - **Runtime**: Docker
   - **Dockerfile Path**: ./backend/Dockerfile
   - **Docker Context**: ./backend
4. Add Environment Variables:
   - `DB_URL`: [Your MongoDB Atlas connection string]
   - `PORT`: 8000
5. Click "Create Web Service"
6. **Copy the backend URL** (e.g., https://mern-backend.onrender.com)

#### Deploy Frontend:

1. Click "New" → "Web Service"
2. Connect your GitHub repo
3. Configure:
   - **Name**: mern-frontend
   - **Runtime**: Docker
   - **Dockerfile Path**: ./frontend/Dockerfile
   - **Docker Context**: ./frontend
   - **Docker Build Context**: ./frontend
4. Add Environment Variables (Build-time):
   - `VITE_API_URL`: [Your backend URL from step above]
5. Click "Create Web Service"

## Important Notes

### Free Tier Limitations
- Services spin down after 15 minutes of inactivity
- First request after spin-down takes ~30 seconds
- Consider upgrading for production apps

### MongoDB Atlas
- Already configured ✓
- Whitelist Render IPs: Add `0.0.0.0/0` in MongoDB Atlas Network Access

### CORS
- Your backend already allows all origins (`origin: "*"`)
- For production, update to specific frontend URL:
  ```javascript
  cors({
    origin: process.env.FRONTEND_URL || "*",
    // ...
  })
  ```

### Health Checks
- Backend has `/` endpoint (working ✓)
- Render uses this for health checks

## After Deployment

1. **Test Backend**: Visit `https://your-backend.onrender.com/api/anime`
2. **Test Frontend**: Visit `https://your-frontend.onrender.com`
3. **Monitor Logs**: Check Render dashboard for any errors

## Common Issues

1. **Build Fails**: Check Dockerfile paths are correct
2. **Backend Can't Connect to DB**: Verify MongoDB Atlas network access
3. **Frontend Can't Reach Backend**: Ensure `VITE_API_URL` is set correctly
4. **404 on Routes**: Nginx config added for SPA routing ✓

## Updating Your App

Push changes to GitHub:
```bash
git add .
git commit -m "Your changes"
git push
```

Render auto-deploys on push (if auto-deploy is enabled).
