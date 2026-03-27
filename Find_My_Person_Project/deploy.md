# Deploying Find My Person

This application is now ready for deployment. The project has been configured as a **Monolith**, meaning the Express API backend is setup to automatically serve the React frontend's static build files. This is the simplest and most cost-effective way to host a Node.js full-stack application.

## Prerequisites
1. You have already run `npm run build` in the `frontend` folder (this generates the `frontend/dist/` folder).

## Deploying to Render.com (Highly Recommended & Free)

Render is one of the easiest platforms to host Node.js apps.

1. Create a GitHub repository and push your entire `Find my person` project folder to it.
2. Sign up at [Render.com](https://render.com) and click **New > Web Service**.
3. Connect your GitHub account and select your repository.
4. **Configuration Settings**:
   - **Environment**: Node
   - **Build Command**: `cd frontend && npm install && npm run build && cd ../backend && npm install`
   - **Start Command**: `cd backend && node server.js`
5. Click **Deploy Web Service**!

Render will automatically install all dependencies, build the frontend, and start your Express server which will simultaneously host the API and the React website. You will be provided with a live `https://...onrender.com` URL within minutes.

## Important Note: Data Persistence
Since this prototype uses SQLite (`better-sqlite3`) as a local database, uploading it to a platform like Render means your database will be reset every time Render restarts the server (as cloud filesystems are ephemeral). For a true production application, you should migrate the database connection to a persistent cloud SQL database like **Neon (PostgreSQL)**, **AWS RDS**, or **Turso (LibSQL/SQLite-compatible)**.
