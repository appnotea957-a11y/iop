# Railway Deployment

This repo is designed to avoid Railway monorepo start-command problems.

## Railway services

Create only these:

1. App service from this GitHub repo
2. PostgreSQL database service

Do not split frontend/backend. This app is full-stack Next.js.

## Required variables on the app service

```env
DATABASE_URL=${{Postgres.DATABASE_URL}}
JWT_SECRET=generate-a-long-random-string
NODE_ENV=production
```

## Commands

Already defined in `railway.json`:

```txt
Build command: npm run build
Pre-deploy command: npm run db:deploy
Start command: npm run start
Healthcheck: /api/health
```

## If Railway still complains about start command

In the Railway service settings, manually set:

```bash
npm run start
```

The root `package.json` has a valid start script:

```json
"start": "node .next/standalone/server.js"
```

## If migrations fail

Check that `DATABASE_URL` is attached to the app service, not only to the Postgres service.

## If uploaded images disappear

They should not disappear in this MVP because images are stored as data URLs in Postgres. For production, move images to object storage.
