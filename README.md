# TryFit Railway MVP

A Railway-first, single-service full-stack MVP for avatar-based clothing try-on.

This version is intentionally rebuilt as **one Next.js application** with API routes and Prisma. It avoids the previous monorepo service/root-directory issue on Railway.

## What it does

- User signup/login with HTTP-only JWT cookie
- Avatar creation with measurements and optional image uploads
- Clothing ingestion by manual input, product URL, barcode, and image
- Mock AI body estimation
- Mock AI clothing classification
- Fit recommendation logic
- 2.5D visual try-on overlay
- PostgreSQL persistence with Prisma
- Railway config included

## Tech stack

- Next.js full-stack app
- React + TypeScript
- Prisma ORM
- PostgreSQL
- JWT auth
- Railway Railpack deployment

## Local setup

```bash
cp .env.example .env
docker compose up -d
npm install
npm run db:migrate
npm run dev
```

Open:

```txt
http://localhost:3000
```

## Railway deployment

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "Initial TryFit Railway MVP"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/tryfit-railway.git
git push -u origin main
```

### 2. Create Railway project

1. New Project
2. Deploy from GitHub repo
3. Select this repo
4. Add PostgreSQL database
5. In the app service, add reference variable:

```env
DATABASE_URL=${{Postgres.DATABASE_URL}}
```

6. Add:

```env
JWT_SECRET=replace-with-a-long-random-secret
NODE_ENV=production
```

7. Generate a public domain for the app service.

## Railway config

`railway.json` is included:

```json
{
  "$schema": "https://railway.com/railway.schema.json",
  "build": {
    "builder": "RAILPACK",
    "buildCommand": "npm run build"
  },
  "deploy": {
    "preDeployCommand": "npm run db:deploy",
    "startCommand": "npm run start",
    "healthcheckPath": "/api/health",
    "healthcheckTimeout": 300,
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

## Scripts

```bash
npm run dev         # local dev server
npm run build       # production build
npm run start       # production standalone server
npm run db:migrate  # local migration creation/apply
npm run db:deploy   # production migration apply
npm run db:studio   # inspect database
```

## MVP limitations

- Images are stored as data URLs in Postgres for easy Railway deployment. For production, move images to S3, Cloudflare R2, Supabase Storage, or Railway Object Storage when available.
- Clothing classification is keyword-based.
- Body estimation is deterministic from measurements.
- Try-on is 2.5D SVG overlay, not real 3D cloth physics.

## Upgrade path

- Add real product URL scraping
- Add OCR size-chart extraction
- Use S3/R2 for uploads
- Add feedback loop after purchase
- Add brand-specific size profiles
- Replace body estimator with SMPL/SMPL-X pipeline
- Replace 2.5D renderer with Three.js
- Add cloth simulation for supported categories
