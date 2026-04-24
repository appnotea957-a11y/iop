# TryFit Railway MVP - Full Code

## `.env.example`

```bash
DATABASE_URL="postgresql://tryfit:tryfit@localhost:5432/tryfit?schema=public"
JWT_SECRET="change-this-to-a-long-random-secret-before-deploy"
NEXT_PUBLIC_APP_NAME="TryFit"
```

## `.gitignore`

```gitignore
node_modules
.next
.env
.env.local
*.log
.DS_Store
coverage
.vercel
.railway
```

## `.node-version`

```txt
20
```

## `RAILWAY_DEPLOY.md`

```md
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
```

## `README.md`

```md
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
```

## `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: tryfit
      POSTGRES_PASSWORD: tryfit
      POSTGRES_DB: tryfit
    ports:
      - "5432:5432"
    volumes:
      - tryfit_pg:/var/lib/postgresql/data
volumes:
  tryfit_pg:
```

## `next-env.d.ts`

```ts
/// <reference types="next" />
/// <reference types="next/image-types/global" />

// This file should not be edited
// see https://nextjs.org/docs/app/api-reference/config/typescript for more information.
```

## `next.config.ts`

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",
  outputFileTracingIncludes: {
    "/*": [
      "./prisma/**/*",
      "./node_modules/.prisma/client/**/*",
      "./node_modules/@prisma/client/**/*"
    ]
  }
};

export default nextConfig;
```

## `package.json`

```json
{
  "name": "tryfit-railway",
  "version": "1.0.0",
  "private": true,
  "description": "Railway-ready MVP for AI avatar clothing try-on.",
  "engines": {
    "node": ">=20.0.0"
  },
  "scripts": {
    "dev": "next dev",
    "build": "prisma generate && next build && node scripts/copy-standalone-assets.mjs",
    "start": "node .next/standalone/server.js",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:deploy": "prisma migrate deploy",
    "db:studio": "prisma studio"
  },
  "dependencies": {
    "@prisma/client": "latest",
    "bcryptjs": "latest",
    "clsx": "latest",
    "jsonwebtoken": "latest",
    "next": "latest",
    "react": "latest",
    "react-dom": "latest",
    "zod": "latest",
    "prisma": "latest"
  },
  "devDependencies": {
    "@types/bcryptjs": "latest",
    "@types/jsonwebtoken": "latest",
    "@types/node": "latest",
    "@types/react": "latest",
    "@types/react-dom": "latest",
    "typescript": "latest"
  }
}
```

## `prisma/migrations/20260424000000_init/migration.sql`

```sql
CREATE TABLE "User" (
    "id" TEXT NOT NULL,
    "email" TEXT NOT NULL,
    "name" TEXT,
    "passwordHash" TEXT NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT "User_pkey" PRIMARY KEY ("id")
);

CREATE TABLE "Avatar" (
    "id" TEXT NOT NULL,
    "userId" TEXT NOT NULL,
    "displayName" TEXT,
    "heightCm" DOUBLE PRECISION NOT NULL,
    "weightKg" DOUBLE PRECISION,
    "gender" TEXT,
    "preferredFit" TEXT NOT NULL DEFAULT 'regular',
    "measurements" JSONB NOT NULL,
    "estimates" JSONB NOT NULL,
    "confidence" JSONB NOT NULL,
    "frontImageDataUrl" TEXT,
    "sideImageDataUrl" TEXT,
    "selfieDataUrl" TEXT,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT "Avatar_pkey" PRIMARY KEY ("id")
);

CREATE TABLE "ClothingItem" (
    "id" TEXT NOT NULL,
    "userId" TEXT NOT NULL,
    "title" TEXT NOT NULL,
    "brand" TEXT,
    "sourceType" TEXT NOT NULL,
    "productUrl" TEXT,
    "barcode" TEXT,
    "imageDataUrl" TEXT,
    "color" TEXT,
    "material" TEXT,
    "desiredFit" TEXT NOT NULL DEFAULT 'regular',
    "category" TEXT NOT NULL,
    "analysis" JSONB NOT NULL,
    "sizeChart" JSONB NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT "ClothingItem_pkey" PRIMARY KEY ("id")
);

CREATE TABLE "TryOnSession" (
    "id" TEXT NOT NULL,
    "userId" TEXT NOT NULL,
    "avatarId" TEXT NOT NULL,
    "clothingItemId" TEXT NOT NULL,
    "selectedSize" TEXT NOT NULL,
    "fitIntent" TEXT NOT NULL DEFAULT 'regular',
    "result" JSONB NOT NULL,
    "overlay" JSONB NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT "TryOnSession_pkey" PRIMARY KEY ("id")
);

CREATE UNIQUE INDEX "User_email_key" ON "User"("email");
CREATE UNIQUE INDEX "Avatar_userId_key" ON "Avatar"("userId");

ALTER TABLE "Avatar" ADD CONSTRAINT "Avatar_userId_fkey" FOREIGN KEY ("userId") REFERENCES "User"("id") ON DELETE CASCADE ON UPDATE CASCADE;
ALTER TABLE "ClothingItem" ADD CONSTRAINT "ClothingItem_userId_fkey" FOREIGN KEY ("userId") REFERENCES "User"("id") ON DELETE CASCADE ON UPDATE CASCADE;
ALTER TABLE "TryOnSession" ADD CONSTRAINT "TryOnSession_userId_fkey" FOREIGN KEY ("userId") REFERENCES "User"("id") ON DELETE CASCADE ON UPDATE CASCADE;
ALTER TABLE "TryOnSession" ADD CONSTRAINT "TryOnSession_clothingItemId_fkey" FOREIGN KEY ("clothingItemId") REFERENCES "ClothingItem"("id") ON DELETE CASCADE ON UPDATE CASCADE;
```

## `prisma/migrations/migration_lock.toml`

```toml
# Please do not edit this file manually
# It should be added in your version-control system.
provider = "postgresql"
```

## `prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id           String         @id @default(cuid())
  email        String         @unique
  name         String?
  passwordHash String
  createdAt    DateTime       @default(now())
  updatedAt    DateTime       @updatedAt
  avatar       Avatar?
  clothing     ClothingItem[]
  tryOns       TryOnSession[]
}

model Avatar {
  id                String   @id @default(cuid())
  userId            String   @unique
  displayName       String?
  heightCm          Float
  weightKg          Float?
  gender            String?
  preferredFit      String   @default("regular")
  measurements      Json
  estimates         Json
  confidence        Json
  frontImageDataUrl String?  @db.Text
  sideImageDataUrl  String?  @db.Text
  selfieDataUrl     String?  @db.Text
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  user              User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model ClothingItem {
  id             String         @id @default(cuid())
  userId         String
  title          String
  brand          String?
  sourceType     String
  productUrl     String?        @db.Text
  barcode        String?
  imageDataUrl   String?        @db.Text
  color          String?
  material       String?
  desiredFit     String         @default("regular")
  category       String
  analysis       Json
  sizeChart      Json
  createdAt      DateTime       @default(now())
  updatedAt      DateTime       @updatedAt
  user           User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  tryOns         TryOnSession[]
}

model TryOnSession {
  id             String       @id @default(cuid())
  userId         String
  avatarId       String
  clothingItemId String
  selectedSize   String
  fitIntent      String       @default("regular")
  result         Json
  overlay        Json
  createdAt      DateTime     @default(now())
  user           User         @relation(fields: [userId], references: [id], onDelete: Cascade)
  clothingItem   ClothingItem @relation(fields: [clothingItemId], references: [id], onDelete: Cascade)
}
```

## `public/favicon.svg`

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64"><rect width="64" height="64" rx="18" fill="#7c3aed"/><path d="M18 18h28v8H36v22h-8V26H18z" fill="white"/></svg>
```

## `railway.json`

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

## `scripts/copy-standalone-assets.mjs`

```js
import fs from "fs";
import path from "path";

const root = process.cwd();
const standaloneRoot = path.join(root, ".next", "standalone");
const standaloneNext = path.join(standaloneRoot, ".next");

function copyIfExists(from, to) {
  if (!fs.existsSync(from)) return;
  fs.mkdirSync(path.dirname(to), { recursive: true });
  fs.cpSync(from, to, { recursive: true, force: true });
}

fs.mkdirSync(standaloneNext, { recursive: true });
copyIfExists(path.join(root, ".next", "static"), path.join(standaloneNext, "static"));
copyIfExists(path.join(root, "public"), path.join(standaloneRoot, "public"));
copyIfExists(path.join(root, "prisma"), path.join(standaloneRoot, "prisma"));
console.log("Standalone assets copied.");
```

## `src/app/api/auth/login/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";
import { prisma } from "@/lib/prisma";
import { createToken, setAuthCookie, verifyPassword } from "@/lib/auth";

export const runtime = "nodejs";

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(1)
});

export async function POST(request: NextRequest) {
  try {
    const body = schema.parse(await request.json());
    const account = await prisma.user.findUnique({ where: { email: body.email.toLowerCase() } });
    if (!account) return NextResponse.json({ error: "Invalid email or password" }, { status: 401 });

    const ok = await verifyPassword(body.password, account.passwordHash);
    if (!ok) return NextResponse.json({ error: "Invalid email or password" }, { status: 401 });

    const user = { id: account.id, email: account.email, name: account.name };
    const response = NextResponse.json({ user });
    setAuthCookie(response, createToken(user));
    return response;
  } catch (error) {
    return NextResponse.json({ error: error instanceof Error ? error.message : "Invalid login request" }, { status: 400 });
  }
}
```

## `src/app/api/auth/logout/route.ts`

```ts
import { NextResponse } from "next/server";
import { clearAuthCookie } from "@/lib/auth";

export const runtime = "nodejs";

export async function POST() {
  const response = NextResponse.json({ ok: true });
  clearAuthCookie(response);
  return response;
}
```

## `src/app/api/auth/me/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { getAuthUser } from "@/lib/auth";

export const runtime = "nodejs";

export async function GET(request: NextRequest) {
  const user = await getAuthUser(request);
  if (!user) return NextResponse.json({ user: null }, { status: 401 });
  return NextResponse.json({ user });
}
```

## `src/app/api/auth/signup/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";
import { prisma } from "@/lib/prisma";
import { createToken, hashPassword, setAuthCookie } from "@/lib/auth";

export const runtime = "nodejs";

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
  name: z.string().min(1).max(80).optional().or(z.literal(""))
});

export async function POST(request: NextRequest) {
  try {
    const body = schema.parse(await request.json());
    const existing = await prisma.user.findUnique({ where: { email: body.email.toLowerCase() } });
    if (existing) return NextResponse.json({ error: "Email already registered" }, { status: 409 });

    const user = await prisma.user.create({
      data: {
        email: body.email.toLowerCase(),
        name: body.name || null,
        passwordHash: await hashPassword(body.password)
      },
      select: { id: true, email: true, name: true }
    });

    const response = NextResponse.json({ user });
    setAuthCookie(response, createToken(user));
    return response;
  } catch (error) {
    return NextResponse.json({ error: error instanceof Error ? error.message : "Invalid signup request" }, { status: 400 });
  }
}
```

## `src/app/api/avatar/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/auth";
import { fileToDataUrl, toNumber, toText } from "@/lib/files";
import { estimateBody } from "@/lib/ai/body-estimation";

export const runtime = "nodejs";

export async function GET(request: NextRequest) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;

  const avatar = await prisma.avatar.findUnique({ where: { userId: user.id } });
  return NextResponse.json({ avatar });
}

export async function POST(request: NextRequest) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;

  try {
    const form = await request.formData();
    const heightCm = toNumber(form.get("heightCm"));
    if (!heightCm) return NextResponse.json({ error: "Height is required" }, { status: 400 });

    const frontImageDataUrl = await fileToDataUrl(form.get("frontImage"));
    const sideImageDataUrl = await fileToDataUrl(form.get("sideImage"));
    const selfieDataUrl = await fileToDataUrl(form.get("selfieImage"));

    const body = {
      heightCm,
      weightKg: toNumber(form.get("weightKg")),
      gender: toText(form.get("gender"), ""),
      preferredFit: toText(form.get("preferredFit"), "regular"),
      chestCm: toNumber(form.get("chestCm")),
      waistCm: toNumber(form.get("waistCm")),
      hipsCm: toNumber(form.get("hipsCm")),
      shoulderCm: toNumber(form.get("shoulderCm")),
      inseamCm: toNumber(form.get("inseamCm")),
      armLengthCm: toNumber(form.get("armLengthCm")),
      thighCm: toNumber(form.get("thighCm")),
      neckCm: toNumber(form.get("neckCm")),
      hasFrontImage: Boolean(frontImageDataUrl),
      hasSideImage: Boolean(sideImageDataUrl),
      hasSelfie: Boolean(selfieDataUrl)
    };

    const estimate = estimateBody(body);

    const avatar = await prisma.avatar.upsert({
      where: { userId: user.id },
      create: {
        userId: user.id,
        displayName: toText(form.get("displayName"), user.name || "My Avatar"),
        heightCm,
        weightKg: body.weightKg,
        gender: body.gender || null,
        preferredFit: body.preferredFit,
        measurements: estimate.measurements,
        estimates: estimate.estimates,
        confidence: estimate.confidence,
        frontImageDataUrl,
        sideImageDataUrl,
        selfieDataUrl
      },
      update: {
        displayName: toText(form.get("displayName"), user.name || "My Avatar"),
        heightCm,
        weightKg: body.weightKg,
        gender: body.gender || null,
        preferredFit: body.preferredFit,
        measurements: estimate.measurements,
        estimates: estimate.estimates,
        confidence: estimate.confidence,
        ...(frontImageDataUrl ? { frontImageDataUrl } : {}),
        ...(sideImageDataUrl ? { sideImageDataUrl } : {}),
        ...(selfieDataUrl ? { selfieDataUrl } : {})
      }
    });

    return NextResponse.json({ avatar });
  } catch (error) {
    return NextResponse.json({ error: error instanceof Error ? error.message : "Avatar creation failed" }, { status: 400 });
  }
}
```

## `src/app/api/clothing/[id]/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/auth";

export const runtime = "nodejs";

type Params = { params: Promise<{ id: string }> };

export async function GET(request: NextRequest, context: Params) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;
  const { id } = await context.params;

  const item = await prisma.clothingItem.findFirst({ where: { id, userId: user.id } });
  if (!item) return NextResponse.json({ error: "Not found" }, { status: 404 });
  return NextResponse.json({ item });
}

export async function DELETE(request: NextRequest, context: Params) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;
  const { id } = await context.params;

  await prisma.clothingItem.deleteMany({ where: { id, userId: user.id } });
  return NextResponse.json({ ok: true });
}
```

## `src/app/api/clothing/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/auth";
import { fileToDataUrl, toText } from "@/lib/files";
import { classifyClothing } from "@/lib/ai/clothing-classifier";

export const runtime = "nodejs";

export async function GET(request: NextRequest) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;

  const items = await prisma.clothingItem.findMany({
    where: { userId: user.id },
    orderBy: { createdAt: "desc" }
  });
  return NextResponse.json({ items });
}

export async function POST(request: NextRequest) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;

  try {
    const form = await request.formData();
    const title = toText(form.get("title"));
    if (!title) return NextResponse.json({ error: "Product title is required" }, { status: 400 });

    const imageEntry = form.get("image");
    const imageDataUrl = await fileToDataUrl(imageEntry);
    const imageName = imageEntry && typeof imageEntry !== "string" ? imageEntry.name : undefined;

    const sourceType = toText(form.get("sourceType"), "manual");
    const productUrl = toText(form.get("productUrl"), "");
    const barcode = toText(form.get("barcode"), "");
    const brand = toText(form.get("brand"), "");
    const material = toText(form.get("material"), "");
    const color = toText(form.get("color"), "");
    const desiredFit = toText(form.get("desiredFit"), "regular");

    const classified = classifyClothing({ title, productUrl, barcode, material, desiredFit, fileName: imageName });

    const item = await prisma.clothingItem.create({
      data: {
        userId: user.id,
        title,
        brand: brand || null,
        sourceType,
        productUrl: productUrl || null,
        barcode: barcode || null,
        imageDataUrl,
        color: color || null,
        material: material || null,
        desiredFit,
        category: classified.category,
        analysis: classified.analysis,
        sizeChart: classified.sizeChart
      }
    });

    return NextResponse.json({ item });
  } catch (error) {
    return NextResponse.json({ error: error instanceof Error ? error.message : "Could not create clothing item" }, { status: 400 });
  }
}
```

## `src/app/api/health/route.ts`

```ts
import { NextResponse } from "next/server";

export const runtime = "nodejs";

export async function GET() {
  return NextResponse.json({ ok: true, service: "tryfit-railway", timestamp: new Date().toISOString() });
}
```

## `src/app/api/tryon/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/auth";
import { recommendFit } from "@/lib/ai/fit-recommendation";
import { buildTryOnOverlay } from "@/lib/ai/tryon-overlay";
import type { MeasurementMap, SizeChart } from "@/types";

export const runtime = "nodejs";

const schema = z.object({
  clothingItemId: z.string().min(1),
  selectedSize: z.string().min(1),
  fitIntent: z.string().default("regular")
});

export async function GET(request: NextRequest) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;

  const sessions = await prisma.tryOnSession.findMany({
    where: { userId: user.id },
    orderBy: { createdAt: "desc" },
    include: { clothingItem: true },
    take: 20
  });
  return NextResponse.json({ sessions });
}

export async function POST(request: NextRequest) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;

  try {
    const body = schema.parse(await request.json());
    const avatar = await prisma.avatar.findUnique({ where: { userId: user.id } });
    if (!avatar) return NextResponse.json({ error: "Create an avatar first" }, { status: 400 });

    const clothing = await prisma.clothingItem.findFirst({ where: { id: body.clothingItemId, userId: user.id } });
    if (!clothing) return NextResponse.json({ error: "Clothing item not found" }, { status: 404 });

    const analysis = clothing.analysis as Record<string, unknown>;
    const result = recommendFit({
      measurements: avatar.measurements as MeasurementMap,
      category: clothing.category,
      sizeChart: clothing.sizeChart as SizeChart,
      selectedSize: body.selectedSize,
      fitIntent: body.fitIntent,
      materialStretch: String(analysis.materialStretch || "medium")
    });

    const overlay = buildTryOnOverlay({
      category: clothing.category,
      measurements: avatar.measurements as MeasurementMap,
      color: clothing.color || clothing.title,
      material: clothing.material,
      result
    });

    const session = await prisma.tryOnSession.create({
      data: {
        userId: user.id,
        avatarId: avatar.id,
        clothingItemId: clothing.id,
        selectedSize: body.selectedSize,
        fitIntent: body.fitIntent,
        result,
        overlay
      },
      include: { clothingItem: true }
    });

    return NextResponse.json({ session, avatar, clothing, result, overlay });
  } catch (error) {
    return NextResponse.json({ error: error instanceof Error ? error.message : "Try-on failed" }, { status: 400 });
  }
}
```

## `src/app/api/user/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";
import { requireAuth } from "@/lib/auth";

export const runtime = "nodejs";

export async function GET(request: NextRequest) {
  const { user, response } = await requireAuth(request);
  if (!user) return response;

  const profile = await prisma.user.findUnique({
    where: { id: user.id },
    select: {
      id: true,
      email: true,
      name: true,
      createdAt: true,
      _count: { select: { clothing: true, tryOns: true } }
    }
  });

  return NextResponse.json({ user: profile });
}
```

## `src/app/auth/page.tsx`

```tsx
import { PublicNav } from "@/components/PublicNav";
import { AuthForm } from "@/components/AuthForm";

export default function AuthPage() {
  return (
    <>
      <PublicNav />
      <main className="container"><AuthForm /></main>
    </>
  );
}
```

## `src/app/avatar/page.tsx`

```tsx
import { AppShell } from "@/components/AppShell";
import { AuthGuard } from "@/components/AuthGuard";
import { AvatarForm } from "@/components/AvatarForm";

export default function AvatarPage() {
  return (
    <AuthGuard>
      <AppShell>
        <div className="page-head"><div><h1 className="page-title">Avatar</h1><p>Create the measurement profile used by the fit engine.</p></div></div>
        <AvatarForm />
      </AppShell>
    </AuthGuard>
  );
}
```

## `src/app/clothing/page.tsx`

```tsx
import { AppShell } from "@/components/AppShell";
import { AuthGuard } from "@/components/AuthGuard";
import { ClothingForm } from "@/components/ClothingForm";

export default function ClothingPage() {
  return (
    <AuthGuard>
      <AppShell>
        <div className="page-head"><div><h1 className="page-title">Clothing</h1><p>Add products from links, images, barcodes, or manual details.</p></div></div>
        <ClothingForm />
      </AppShell>
    </AuthGuard>
  );
}
```

## `src/app/dashboard/page.tsx`

```tsx
"use client";

import { useEffect, useState } from "react";
import Link from "next/link";
import { AppShell } from "@/components/AppShell";
import { AuthGuard } from "@/components/AuthGuard";
import { api } from "@/lib/client-api";
import type { AvatarDTO, ClothingDTO, TryOnSessionDTO } from "@/types";

type DashboardState = {
  avatar: AvatarDTO | null;
  items: ClothingDTO[];
  sessions: TryOnSessionDTO[];
};

export default function DashboardPage() {
  const [state, setState] = useState<DashboardState>({ avatar: null, items: [], sessions: [] });

  useEffect(() => {
    Promise.all([
      api<{ avatar: AvatarDTO | null }>("/api/avatar").catch(() => ({ avatar: null })),
      api<{ items: ClothingDTO[] }>("/api/clothing").catch(() => ({ items: [] })),
      api<{ sessions: TryOnSessionDTO[] }>("/api/tryon").catch(() => ({ sessions: [] }))
    ]).then(([avatar, clothing, tryons]) => setState({ avatar: avatar.avatar, items: clothing.items, sessions: tryons.sessions }));
  }, []);

  return (
    <AuthGuard>
      <AppShell>
        <div className="page-head">
          <div><h1 className="page-title">Dashboard</h1><p>Your Railway-ready TryFit MVP.</p></div>
          <Link className="btn btn-primary" href="/tryon">Generate try-on</Link>
        </div>
        <div className="grid grid-3">
          <div className="card flat stat"><span className="small">Avatar</span><strong>{state.avatar ? "Ready" : "Missing"}</strong><Link href="/avatar" className="small">Manage avatar</Link></div>
          <div className="card flat stat"><span className="small">Clothing items</span><strong>{state.items.length}</strong><Link href="/clothing" className="small">Add clothing</Link></div>
          <div className="card flat stat"><span className="small">Try-ons</span><strong>{state.sessions.length}</strong><Link href="/tryon" className="small">Open try-on</Link></div>
        </div>
        <div className="grid grid-2" style={{ marginTop: 20 }}>
          <div className="card">
            <h2>Next action</h2>
            {!state.avatar ? <p>Create your avatar first.</p> : state.items.length === 0 ? <p>Add a clothing item.</p> : <p>You are ready to generate a try-on.</p>}
            <div className="hero-actions">
              <Link className="btn btn-secondary" href="/avatar">Avatar</Link>
              <Link className="btn btn-secondary" href="/clothing">Clothing</Link>
              <Link className="btn btn-primary" href="/tryon">Try-on</Link>
            </div>
          </div>
          <div className="card">
            <h2>Recent try-ons</h2>
            <div className="grid">
              {state.sessions.length === 0 && <div className="panel">No try-ons yet.</div>}
              {state.sessions.slice(0, 5).map((session) => (
                <div className="panel" key={session.id}>
                  <strong>{session.clothingItem?.title || "Clothing item"}</strong>
                  <p className="small">Selected {session.selectedSize} · recommended {session.result.recommendedSize} · {session.result.returnRisk} risk</p>
                </div>
              ))}
            </div>
          </div>
        </div>
      </AppShell>
    </AuthGuard>
  );
}
```

## `src/app/globals.css`

```css
:root {
  --bg: #09090b;
  --panel: #111118;
  --panel-2: #181822;
  --text: #f8fafc;
  --muted: #a1a1aa;
  --line: rgba(255, 255, 255, 0.09);
  --accent: #7c3aed;
  --accent-2: #06b6d4;
  --good: #22c55e;
  --warn: #f59e0b;
  --bad: #ef4444;
  --shadow: 0 24px 80px rgba(0,0,0,.36);
}

* { box-sizing: border-box; }
html { min-height: 100%; background: var(--bg); color: var(--text); }
body { margin: 0; font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; background: radial-gradient(circle at top left, rgba(124,58,237,.25), transparent 28rem), radial-gradient(circle at 90% 10%, rgba(6,182,212,.18), transparent 26rem), var(--bg); color: var(--text); }
a { color: inherit; text-decoration: none; }
button, input, select { font: inherit; }

.container { width: min(1180px, calc(100% - 32px)); margin: 0 auto; }
.nav { display: flex; align-items: center; justify-content: space-between; padding: 22px 0; }
.brand { display: flex; align-items: center; gap: 10px; font-weight: 800; letter-spacing: -.03em; }
.logo { width: 34px; height: 34px; border-radius: 13px; background: linear-gradient(135deg, var(--accent), var(--accent-2)); box-shadow: 0 12px 30px rgba(124,58,237,.35); }
.nav-links { display: flex; align-items: center; gap: 12px; color: var(--muted); }
.nav-links a, .nav-links button { border: 1px solid var(--line); background: rgba(255,255,255,.04); color: var(--text); border-radius: 999px; padding: 10px 14px; cursor: pointer; }
.nav-links a:hover, .nav-links button:hover { border-color: rgba(255,255,255,.22); }

.hero { padding: 80px 0 50px; display: grid; grid-template-columns: 1.1fr .9fr; gap: 48px; align-items: center; }
.eyebrow { color: #c4b5fd; font-weight: 700; letter-spacing: .14em; text-transform: uppercase; font-size: 12px; }
h1 { font-size: clamp(44px, 8vw, 86px); line-height: .92; letter-spacing: -.08em; margin: 14px 0 20px; }
h2 { font-size: clamp(28px, 4vw, 44px); letter-spacing: -.05em; margin: 0 0 16px; }
h3 { letter-spacing: -.03em; margin: 0 0 10px; }
p { color: var(--muted); line-height: 1.7; }
.hero-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 28px; }
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; border: 0; border-radius: 16px; padding: 13px 18px; font-weight: 800; cursor: pointer; transition: transform .15s ease, opacity .15s ease, border-color .15s ease; }
.btn:hover { transform: translateY(-1px); }
.btn-primary { color: #fff; background: linear-gradient(135deg, var(--accent), #2563eb); }
.btn-secondary { background: rgba(255,255,255,.06); border: 1px solid var(--line); color: var(--text); }
.btn-danger { background: rgba(239,68,68,.16); color: #fecaca; border: 1px solid rgba(239,68,68,.3); }
.btn:disabled { opacity: .55; cursor: not-allowed; transform: none; }

.grid { display: grid; gap: 18px; }
.grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.grid-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.card { background: linear-gradient(180deg, rgba(255,255,255,.07), rgba(255,255,255,.035)); border: 1px solid var(--line); border-radius: 28px; padding: 24px; box-shadow: var(--shadow); }
.card.flat { box-shadow: none; }
.panel { background: rgba(255,255,255,.045); border: 1px solid var(--line); border-radius: 22px; padding: 18px; }
.stat { display: flex; flex-direction: column; gap: 4px; }
.stat strong { font-size: 26px; letter-spacing: -.04em; }
.small { font-size: 13px; color: var(--muted); }
.badge { display: inline-flex; align-items: center; width: fit-content; gap: 8px; border: 1px solid var(--line); background: rgba(255,255,255,.05); color: var(--text); border-radius: 999px; padding: 7px 10px; font-size: 13px; }

.form { display: grid; gap: 16px; }
.field { display: grid; gap: 8px; }
.field label { color: #d4d4d8; font-size: 13px; font-weight: 700; }
.input, .select { width: 100%; border: 1px solid var(--line); background: rgba(0,0,0,.22); color: var(--text); border-radius: 16px; padding: 13px 14px; outline: none; }
.input:focus, .select:focus { border-color: rgba(124,58,237,.8); box-shadow: 0 0 0 4px rgba(124,58,237,.13); }
input[type="file"].input { padding: 10px; }
.error { color: #fecaca; background: rgba(239,68,68,.12); border: 1px solid rgba(239,68,68,.25); border-radius: 16px; padding: 12px 14px; }
.success { color: #bbf7d0; background: rgba(34,197,94,.12); border: 1px solid rgba(34,197,94,.22); border-radius: 16px; padding: 12px 14px; }

.shell { display: grid; grid-template-columns: 250px 1fr; min-height: 100vh; }
.sidebar { border-right: 1px solid var(--line); background: rgba(255,255,255,.035); padding: 24px; position: sticky; top: 0; height: 100vh; }
.sidebar .brand { margin-bottom: 28px; }
.side-links { display: grid; gap: 8px; }
.side-links a, .side-links button { text-align: left; width: 100%; border: 1px solid transparent; background: transparent; color: var(--muted); border-radius: 14px; padding: 12px 14px; cursor: pointer; }
.side-links a:hover, .side-links button:hover { color: var(--text); background: rgba(255,255,255,.055); border-color: var(--line); }
.main { padding: 32px; }
.page-head { display: flex; justify-content: space-between; align-items: flex-start; gap: 20px; margin-bottom: 24px; }
.page-title { margin: 0; font-size: 38px; letter-spacing: -.06em; }

.preview-img { width: 100%; max-height: 260px; object-fit: cover; border-radius: 18px; border: 1px solid var(--line); background: rgba(255,255,255,.04); }
.avatar-stage { display: grid; place-items: center; min-height: 520px; background: radial-gradient(circle at 50% 20%, rgba(255,255,255,.06), transparent 20rem), rgba(255,255,255,.035); border: 1px solid var(--line); border-radius: 28px; overflow: hidden; }
.fit-list { display: grid; gap: 10px; }
.fit-zone { border: 1px solid var(--line); background: rgba(255,255,255,.045); border-radius: 16px; padding: 12px; }
.fit-zone strong { display: block; margin-bottom: 4px; }
.meter { width: 100%; height: 10px; background: rgba(255,255,255,.08); border-radius: 999px; overflow: hidden; }
.meter span { display: block; height: 100%; background: linear-gradient(90deg, var(--accent), var(--accent-2)); }
.table { width: 100%; border-collapse: collapse; }
.table th, .table td { text-align: left; padding: 12px; border-bottom: 1px solid var(--line); color: var(--muted); }
.table th { color: var(--text); font-size: 13px; }

@media (max-width: 920px) {
  .hero, .grid-2, .grid-3 { grid-template-columns: 1fr; }
  .shell { grid-template-columns: 1fr; }
  .sidebar { height: auto; position: relative; border-right: 0; border-bottom: 1px solid var(--line); }
  .side-links { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .main { padding: 20px; }
}
```

## `src/app/layout.tsx`

```tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "TryFit MVP",
  description: "Avatar-based clothing try-on and fit recommendation MVP."
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

## `src/app/page.tsx`

```tsx
import Link from "next/link";
import { PublicNav } from "@/components/PublicNav";

export default function HomePage() {
  return (
    <>
      <PublicNav />
      <main className="container">
        <section className="hero">
          <div>
            <div className="eyebrow">Railway-ready MVP</div>
            <h1>Avatar-based clothing try-on that actually runs.</h1>
            <p>
              Create a body profile, add clothing by link/image/barcode, generate a visual 2.5D try-on, and get a practical fit recommendation.
            </p>
            <div className="hero-actions">
              <Link className="btn btn-primary" href="/auth">Launch app</Link>
              <Link className="btn btn-secondary" href="/api/health">API health</Link>
            </div>
          </div>
          <div className="card">
            <span className="badge">MVP stack</span>
            <h2>One service. One database. No monorepo pain.</h2>
            <div className="grid">
              <div className="panel"><strong>Next.js full-stack</strong><p className="small">Frontend and API routes in one deployable app.</p></div>
              <div className="panel"><strong>Postgres + Prisma</strong><p className="small">Railway Postgres compatible with migrations.</p></div>
              <div className="panel"><strong>2.5D try-on</strong><p className="small">Works now. Replace with 3D later.</p></div>
            </div>
          </div>
        </section>
        <section className="grid grid-3" style={{ padding: "20px 0 80px" }}>
          <div className="card flat"><h3>1. Create avatar</h3><p>Upload optional images and add measurements. The app estimates missing values.</p></div>
          <div className="card flat"><h3>2. Add clothing</h3><p>Use a title, URL, barcode, image, material, and desired fit.</p></div>
          <div className="card flat"><h3>3. Generate try-on</h3><p>Compare selected size against body measurements and see a visual overlay.</p></div>
        </section>
      </main>
    </>
  );
}
```

## `src/app/tryon/page.tsx`

```tsx
"use client";

import { FormEvent, useEffect, useMemo, useState } from "react";
import Link from "next/link";
import { AppShell } from "@/components/AppShell";
import { AuthGuard } from "@/components/AuthGuard";
import { FitResultCard } from "@/components/FitResultCard";
import { TryOnRenderer } from "@/components/TryOnRenderer";
import { api } from "@/lib/client-api";
import type { AvatarDTO, ClothingDTO, FitRecommendation, TryOnOverlay, TryOnSessionDTO } from "@/types";

type TryOnResponse = {
  session: TryOnSessionDTO;
  avatar: AvatarDTO;
  clothing: ClothingDTO;
  result: FitRecommendation;
  overlay: TryOnOverlay;
};

export default function TryOnPage() {
  const [avatar, setAvatar] = useState<AvatarDTO | null>(null);
  const [items, setItems] = useState<ClothingDTO[]>([]);
  const [selectedId, setSelectedId] = useState("");
  const [selectedSize, setSelectedSize] = useState("M");
  const [fitIntent, setFitIntent] = useState("regular");
  const [result, setResult] = useState<TryOnResponse | null>(null);
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    Promise.all([
      api<{ avatar: AvatarDTO | null }>("/api/avatar"),
      api<{ items: ClothingDTO[] }>("/api/clothing")
    ]).then(([avatarRes, clothingRes]) => {
      setAvatar(avatarRes.avatar);
      setItems(clothingRes.items);
      if (clothingRes.items[0]) {
        setSelectedId(clothingRes.items[0].id);
        setFitIntent(String(clothingRes.items[0].desiredFit || "regular"));
      }
    }).catch((err) => setError(err instanceof Error ? err.message : "Could not load try-on data"));
  }, []);

  const selectedItem = useMemo(() => items.find((item) => item.id === selectedId) || null, [items, selectedId]);
  const sizes = useMemo(() => selectedItem ? Object.keys(selectedItem.sizeChart || {}) : ["XS", "S", "M", "L", "XL", "XXL"], [selectedItem]);

  useEffect(() => {
    if (selectedItem) {
      const nextSizes = Object.keys(selectedItem.sizeChart || {});
      if (nextSizes.length && !nextSizes.includes(selectedSize)) setSelectedSize(nextSizes[Math.min(2, nextSizes.length - 1)]);
      setFitIntent(String(selectedItem.desiredFit || "regular"));
    }
  }, [selectedItem, selectedSize]);

  async function submit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    setError("");
    setLoading(true);
    try {
      const data = await api<TryOnResponse>("/api/tryon", {
        method: "POST",
        body: JSON.stringify({ clothingItemId: selectedId, selectedSize, fitIntent })
      });
      setResult(data);
    } catch (err) {
      setError(err instanceof Error ? err.message : "Try-on failed");
    } finally {
      setLoading(false);
    }
  }

  return (
    <AuthGuard>
      <AppShell>
        <div className="page-head">
          <div><h1 className="page-title">Try-on</h1><p>Generate a visual overlay and fit recommendation.</p></div>
        </div>

        {!avatar && <div className="error">Create an avatar first. <Link href="/avatar">Go to Avatar</Link></div>}
        {items.length === 0 && <div className="error" style={{ marginTop: 12 }}>Add clothing first. <Link href="/clothing">Go to Clothing</Link></div>}

        <div className="grid grid-2" style={{ marginTop: 20 }}>
          <div className="card">
            <h2>Try-on controls</h2>
            <form className="form" onSubmit={submit}>
              <div className="field">
                <label>Clothing item</label>
                <select className="select" value={selectedId} onChange={(e) => setSelectedId(e.target.value)}>
                  {items.map((item) => <option key={item.id} value={item.id}>{item.title} · {item.category}</option>)}
                </select>
              </div>
              <div className="grid grid-2">
                <div className="field"><label>Size</label><select className="select" value={selectedSize} onChange={(e) => setSelectedSize(e.target.value)}>{sizes.map((size) => <option key={size} value={size}>{size}</option>)}</select></div>
                <div className="field"><label>Fit intent</label><select className="select" value={fitIntent} onChange={(e) => setFitIntent(e.target.value)}><option value="snug">Snug</option><option value="regular">Regular</option><option value="relaxed">Relaxed</option><option value="oversized">Oversized</option></select></div>
              </div>
              {selectedItem && (
                <div className="panel">
                  <strong>{selectedItem.title}</strong>
                  <p className="small">{selectedItem.brand || "No brand"} · {selectedItem.material || "material unknown"} · {selectedItem.category}</p>
                </div>
              )}
              {error && <div className="error">{error}</div>}
              <button className="btn btn-primary" disabled={!avatar || !selectedItem || loading}>{loading ? "Generating..." : "Generate try-on"}</button>
            </form>
          </div>

          <div className="card">
            <h2>Size chart</h2>
            {!selectedItem && <p>No item selected.</p>}
            {selectedItem && (
              <table className="table">
                <thead><tr><th>Size</th><th>Chest</th><th>Waist</th><th>Hips</th><th>Shoulder</th></tr></thead>
                <tbody>
                  {Object.entries(selectedItem.sizeChart).map(([size, spec]) => (
                    <tr key={size}><td>{size}</td><td>{spec.chestCm || "-"}</td><td>{spec.waistCm || "-"}</td><td>{spec.hipsCm || "-"}</td><td>{spec.shoulderCm || "-"}</td></tr>
                  ))}
                </tbody>
              </table>
            )}
          </div>
        </div>

        {result && avatar && selectedItem && (
          <div className="grid grid-2" style={{ marginTop: 20 }}>
            <div className="card"><TryOnRenderer avatar={result.avatar} clothing={result.clothing} overlay={result.overlay} /></div>
            <FitResultCard result={result.result} />
          </div>
        )}
      </AppShell>
    </AuthGuard>
  );
}
```

## `src/components/AppShell.tsx`

```tsx
"use client";

import Link from "next/link";
import { useRouter } from "next/navigation";
import { api } from "@/lib/client-api";

export function AppShell({ children }: { children: React.ReactNode }) {
  const router = useRouter();

  async function logout() {
    await api("/api/auth/logout", { method: "POST" });
    router.push("/");
  }

  return (
    <div className="shell">
      <aside className="sidebar">
        <Link href="/dashboard" className="brand">
          <span className="logo" />
          <span>TryFit</span>
        </Link>
        <div className="side-links">
          <Link href="/dashboard">Dashboard</Link>
          <Link href="/avatar">Avatar</Link>
          <Link href="/clothing">Clothing</Link>
          <Link href="/tryon">Try-on</Link>
          <button onClick={logout}>Logout</button>
        </div>
      </aside>
      <main className="main">{children}</main>
    </div>
  );
}
```

## `src/components/AuthForm.tsx`

```tsx
"use client";

import { FormEvent, useState } from "react";
import { useRouter } from "next/navigation";
import { api } from "@/lib/client-api";

export function AuthForm() {
  const router = useRouter();
  const [mode, setMode] = useState<"login" | "signup">("signup");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function submit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    setError("");
    setLoading(true);
    const form = new FormData(event.currentTarget);
    try {
      await api(mode === "signup" ? "/api/auth/signup" : "/api/auth/login", {
        method: "POST",
        body: JSON.stringify({
          name: String(form.get("name") || ""),
          email: String(form.get("email") || ""),
          password: String(form.get("password") || "")
        })
      });
      router.push("/dashboard");
    } catch (err) {
      setError(err instanceof Error ? err.message : "Authentication failed");
    } finally {
      setLoading(false);
    }
  }

  return (
    <div className="card" style={{ maxWidth: 520, margin: "50px auto" }}>
      <span className="badge">{mode === "signup" ? "Create account" : "Login"}</span>
      <h1 style={{ fontSize: 46, marginBottom: 10 }}>{mode === "signup" ? "Build your fitting profile" : "Welcome back"}</h1>
      <p>Use this MVP to create an avatar, add clothing, and generate a fit recommendation.</p>

      <form className="form" onSubmit={submit}>
        {mode === "signup" && (
          <div className="field">
            <label>Name</label>
            <input className="input" name="name" placeholder="TK" />
          </div>
        )}
        <div className="field">
          <label>Email</label>
          <input className="input" name="email" type="email" required placeholder="you@example.com" />
        </div>
        <div className="field">
          <label>Password</label>
          <input className="input" name="password" type="password" required minLength={8} placeholder="Minimum 8 characters" />
        </div>
        {error && <div className="error">{error}</div>}
        <button className="btn btn-primary" disabled={loading}>{loading ? "Working..." : mode === "signup" ? "Create account" : "Login"}</button>
      </form>

      <button className="btn btn-secondary" style={{ marginTop: 14, width: "100%" }} onClick={() => setMode(mode === "signup" ? "login" : "signup")}>
        {mode === "signup" ? "Already have an account? Login" : "Need an account? Sign up"}
      </button>
    </div>
  );
}
```

## `src/components/AuthGuard.tsx`

```tsx
"use client";

import { useEffect, useState } from "react";
import { useRouter } from "next/navigation";
import { api } from "@/lib/client-api";

type MeResponse = { user: { id: string; email: string; name: string | null } | null };

export function AuthGuard({ children }: { children: React.ReactNode }) {
  const router = useRouter();
  const [ready, setReady] = useState(false);

  useEffect(() => {
    api<MeResponse>("/api/auth/me")
      .then(() => setReady(true))
      .catch(() => router.replace("/auth"));
  }, [router]);

  if (!ready) {
    return (
      <div className="container" style={{ padding: 40 }}>
        <div className="card">Checking session...</div>
      </div>
    );
  }

  return <>{children}</>;
}
```

## `src/components/AvatarForm.tsx`

```tsx
"use client";

import { FormEvent, useEffect, useState } from "react";
import { api } from "@/lib/client-api";
import type { AvatarDTO } from "@/types";
import { DemoAvatar } from "@/components/DemoAvatar";

type AvatarResponse = { avatar: AvatarDTO | null };

export function AvatarForm() {
  const [avatar, setAvatar] = useState<AvatarDTO | null>(null);
  const [error, setError] = useState("");
  const [success, setSuccess] = useState("");
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    api<AvatarResponse>("/api/avatar").then((data) => setAvatar(data.avatar)).catch(() => null);
  }, []);

  async function submit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    setError("");
    setSuccess("");
    setLoading(true);
    try {
      const form = new FormData(event.currentTarget);
      const data = await api<AvatarResponse>("/api/avatar", { method: "POST", body: form });
      setAvatar(data.avatar);
      setSuccess("Avatar saved. You can now generate try-ons.");
    } catch (err) {
      setError(err instanceof Error ? err.message : "Avatar save failed");
    } finally {
      setLoading(false);
    }
  }

  return (
    <div className="grid grid-2">
      <div className="card">
        <h2>Create avatar</h2>
        <p>For the MVP, the app stores measurements and optional images. Real body reconstruction can replace this later.</p>
        <form key={avatar?.id || "new-avatar"} className="form" onSubmit={submit}>
          <div className="grid grid-2">
            <div className="field"><label>Display name</label><input className="input" name="displayName" defaultValue={avatar?.displayName || "My Avatar"} /></div>
            <div className="field"><label>Preferred fit</label><select className="select" name="preferredFit" defaultValue={avatar?.preferredFit || "regular"}><option value="snug">Snug</option><option value="regular">Regular</option><option value="relaxed">Relaxed</option><option value="oversized">Oversized</option></select></div>
          </div>
          <div className="grid grid-2">
            <div className="field"><label>Height cm *</label><input className="input" name="heightCm" type="number" step="0.1" required defaultValue={avatar?.heightCm || 178} /></div>
            <div className="field"><label>Weight kg</label><input className="input" name="weightKg" type="number" step="0.1" defaultValue={avatar?.weightKg || ""} /></div>
          </div>
          <div className="grid grid-2">
            <div className="field"><label>Chest cm</label><input className="input" name="chestCm" type="number" step="0.1" defaultValue={avatar?.measurements?.chestCm || ""} /></div>
            <div className="field"><label>Waist cm</label><input className="input" name="waistCm" type="number" step="0.1" defaultValue={avatar?.measurements?.waistCm || ""} /></div>
            <div className="field"><label>Hips cm</label><input className="input" name="hipsCm" type="number" step="0.1" defaultValue={avatar?.measurements?.hipsCm || ""} /></div>
            <div className="field"><label>Shoulder cm</label><input className="input" name="shoulderCm" type="number" step="0.1" defaultValue={avatar?.measurements?.shoulderCm || ""} /></div>
            <div className="field"><label>Inseam cm</label><input className="input" name="inseamCm" type="number" step="0.1" defaultValue={avatar?.measurements?.inseamCm || ""} /></div>
            <div className="field"><label>Arm length cm</label><input className="input" name="armLengthCm" type="number" step="0.1" defaultValue={avatar?.measurements?.armLengthCm || ""} /></div>
          </div>
          <div className="grid grid-3">
            <div className="field"><label>Front body photo</label><input className="input" name="frontImage" type="file" accept="image/*" /></div>
            <div className="field"><label>Side body photo</label><input className="input" name="sideImage" type="file" accept="image/*" /></div>
            <div className="field"><label>Selfie</label><input className="input" name="selfieImage" type="file" accept="image/*" /></div>
          </div>
          <p className="small">Images are stored as database data URLs for this Railway MVP. Keep files under 2MB.</p>
          {error && <div className="error">{error}</div>}
          {success && <div className="success">{success}</div>}
          <button className="btn btn-primary" disabled={loading}>{loading ? "Saving..." : "Save avatar"}</button>
        </form>
      </div>

      <div className="card">
        <h2>Avatar preview</h2>
        <div className="avatar-stage"><DemoAvatar avatar={avatar} /></div>
        {avatar && (
          <div className="grid grid-2" style={{ marginTop: 18 }}>
            {Object.entries(avatar.measurements).map(([key, value]) => (
              <div className="panel" key={key}><div className="small">{key}</div><strong>{String(value)} cm</strong></div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
```

## `src/components/ClothingForm.tsx`

```tsx
"use client";

import { FormEvent, useEffect, useState } from "react";
import { api } from "@/lib/client-api";
import type { ClothingDTO } from "@/types";

type ClothingResponse = { item: ClothingDTO };
type ClothingListResponse = { items: ClothingDTO[] };

export function ClothingForm() {
  const [items, setItems] = useState<ClothingDTO[]>([]);
  const [error, setError] = useState("");
  const [success, setSuccess] = useState("");
  const [loading, setLoading] = useState(false);

  function load() {
    api<ClothingListResponse>("/api/clothing").then((data) => setItems(data.items)).catch(() => null);
  }

  useEffect(() => load(), []);

  async function submit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    setError("");
    setSuccess("");
    setLoading(true);
    try {
      const form = new FormData(event.currentTarget);
      const data = await api<ClothingResponse>("/api/clothing", { method: "POST", body: form });
      setItems((current) => [data.item, ...current]);
      setSuccess("Clothing item added and classified.");
      event.currentTarget.reset();
    } catch (err) {
      setError(err instanceof Error ? err.message : "Could not add clothing");
    } finally {
      setLoading(false);
    }
  }

  async function remove(id: string) {
    await api(`/api/clothing/${id}`, { method: "DELETE" });
    setItems((current) => current.filter((item) => item.id !== id));
  }

  return (
    <div className="grid grid-2">
      <div className="card">
        <h2>Add clothing</h2>
        <p>Use a product title plus optional link, barcode, material, and image. The MVP classifier converts this into a garment category and size chart.</p>
        <form className="form" onSubmit={submit}>
          <div className="field"><label>Product title *</label><input className="input" name="title" required placeholder="Oversized black cotton hoodie" /></div>
          <div className="grid grid-2">
            <div className="field"><label>Brand</label><input className="input" name="brand" placeholder="Nike" /></div>
            <div className="field"><label>Source type</label><select className="select" name="sourceType"><option value="manual">Manual</option><option value="url">Product link</option><option value="barcode">Barcode</option><option value="image">Image upload</option></select></div>
          </div>
          <div className="field"><label>Product URL</label><input className="input" name="productUrl" placeholder="https://store.com/product" /></div>
          <div className="grid grid-2">
            <div className="field"><label>Barcode</label><input className="input" name="barcode" placeholder="012345678" /></div>
            <div className="field"><label>Desired fit</label><select className="select" name="desiredFit"><option value="snug">Snug</option><option value="regular">Regular</option><option value="relaxed">Relaxed</option><option value="oversized">Oversized</option></select></div>
          </div>
          <div className="grid grid-2">
            <div className="field"><label>Color</label><input className="input" name="color" placeholder="black" /></div>
            <div className="field"><label>Material</label><input className="input" name="material" placeholder="cotton, denim, leather" /></div>
          </div>
          <div className="field"><label>Product image</label><input className="input" name="image" type="file" accept="image/*" /></div>
          {error && <div className="error">{error}</div>}
          {success && <div className="success">{success}</div>}
          <button className="btn btn-primary" disabled={loading}>{loading ? "Adding..." : "Add clothing"}</button>
        </form>
      </div>

      <div className="card">
        <h2>Saved clothing</h2>
        <div className="grid">
          {items.length === 0 && <div className="panel">No clothing added yet.</div>}
          {items.map((item) => (
            <div className="panel" key={item.id}>
              <div className="grid" style={{ gridTemplateColumns: item.imageDataUrl ? "90px 1fr" : "1fr", alignItems: "center" }}>
                {item.imageDataUrl && <img className="preview-img" src={item.imageDataUrl} alt="Clothing" style={{ height: 90 }} />}
                <div>
                  <span className="badge">{item.category}</span>
                  <h3>{item.title}</h3>
                  <p className="small">{item.brand || "No brand"} · {item.material || "material unknown"} · {item.desiredFit}</p>
                  <div style={{ display: "flex", gap: 8, marginTop: 10 }}>
                    <button className="btn btn-secondary" onClick={() => location.assign("/tryon")}>Try on</button>
                    <button className="btn btn-danger" onClick={() => remove(item.id)}>Delete</button>
                  </div>
                </div>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

## `src/components/DemoAvatar.tsx`

```tsx
import type { AvatarDTO } from "@/types";

export function DemoAvatar({ avatar }: { avatar?: Partial<AvatarDTO> | null }) {
  const chest = Number(avatar?.measurements?.chestCm || 104);
  const hips = Number(avatar?.measurements?.hipsCm || 104);
  const chestWidth = Math.max(105, Math.min(170, chest * 1.28));
  const hipWidth = Math.max(100, Math.min(170, hips * 1.2));

  return (
    <svg viewBox="0 0 400 560" width="100%" height="100%" role="img" aria-label="Generated avatar silhouette">
      <defs>
        <linearGradient id="skin" x1="0" x2="1" y1="0" y2="1">
          <stop stopColor="#f4c9a2" />
          <stop offset="1" stopColor="#b77752" />
        </linearGradient>
        <filter id="softShadow" x="-20%" y="-20%" width="140%" height="140%">
          <feDropShadow dx="0" dy="20" stdDeviation="18" floodOpacity="0.35" />
        </filter>
      </defs>
      <ellipse cx="200" cy="530" rx="105" ry="18" fill="rgba(0,0,0,.28)" />
      <g filter="url(#softShadow)">
        <circle cx="200" cy="68" r="38" fill="url(#skin)" />
        <path d={`M ${200 - chestWidth / 2} 123 C ${200 - chestWidth / 2 - 18} 160 ${200 - chestWidth / 2 + 4} 220 ${200 - hipWidth / 2} 270 C ${175} 340 ${172} 420 ${158} 500 L 188 500 C 196 415 199 355 200 300 C 201 355 204 415 212 500 L 242 500 C 228 420 225 340 ${200 + hipWidth / 2} 270 C ${200 + chestWidth / 2 - 4} 220 ${200 + chestWidth / 2 + 18} 160 ${200 + chestWidth / 2} 123 Z`} fill="url(#skin)" />
        <path d={`M ${200 - chestWidth / 2} 128 C 94 180 85 260 99 337`} stroke="url(#skin)" strokeWidth="28" strokeLinecap="round" fill="none" />
        <path d={`M ${200 + chestWidth / 2} 128 C 306 180 315 260 301 337`} stroke="url(#skin)" strokeWidth="28" strokeLinecap="round" fill="none" />
      </g>
      <text x="200" y="542" textAnchor="middle" fill="#a1a1aa" fontSize="13">MVP body profile</text>
    </svg>
  );
}
```

## `src/components/FitResultCard.tsx`

```tsx
import type { FitRecommendation } from "@/types";

export function FitResultCard({ result }: { result: FitRecommendation }) {
  const riskClass = result.returnRisk === "high" ? "error" : result.returnRisk === "medium" ? "panel" : "success";

  return (
    <div className="card flat">
      <div className="grid grid-2">
        <div>
          <span className="badge">{result.verdict}</span>
          <h2 style={{ marginTop: 10 }}>Buy {result.recommendedSize}</h2>
          <p>{result.summary}</p>
        </div>
        <div className="panel">
          <div className="small">Confidence</div>
          <strong>{result.confidence}%</strong>
          <div className="meter" style={{ marginTop: 10 }}><span style={{ width: `${result.confidence}%` }} /></div>
        </div>
      </div>
      <div className={riskClass} style={{ marginTop: 14 }}>Return risk: <strong>{result.returnRisk}</strong></div>
      <div className="fit-list" style={{ marginTop: 16 }}>
        {result.zones.map((zone) => (
          <div className="fit-zone" key={zone.zone}>
            <strong>{zone.zone} · {zone.status}</strong>
            <span className="small">{zone.message}</span>
            <div className="meter" style={{ marginTop: 10 }}><span style={{ width: `${Math.round(zone.severity * 100)}%` }} /></div>
          </div>
        ))}
      </div>
      {result.alternatives.length > 0 && (
        <div style={{ marginTop: 16 }}>
          <h3>Alternatives</h3>
          <div className="grid">
            {result.alternatives.map((item) => <div className="panel" key={item.size}><strong>{item.size}</strong><p className="small">{item.reason}</p></div>)}
          </div>
        </div>
      )}
    </div>
  );
}
```

## `src/components/PublicNav.tsx`

```tsx
import Link from "next/link";

export function PublicNav() {
  return (
    <nav className="nav container">
      <Link href="/" className="brand">
        <span className="logo" />
        <span>TryFit</span>
      </Link>
      <div className="nav-links">
        <Link href="/auth">Login</Link>
        <Link href="/auth">Start MVP</Link>
      </div>
    </nav>
  );
}
```

## `src/components/TryOnRenderer.tsx`

```tsx
import { DemoAvatar } from "@/components/DemoAvatar";
import type { AvatarDTO, ClothingDTO, TryOnOverlay } from "@/types";

function garmentPath(overlay: TryOnOverlay) {
  const { x, y, width, height, shape } = overlay;
  if (shape === "bottom") {
    return `M ${x + width * 0.18} ${y} L ${x + width * 0.82} ${y} L ${x + width * 0.72} ${y + height} L ${x + width * 0.55} ${y + height} L ${x + width * 0.5} ${y + height * 0.35} L ${x + width * 0.45} ${y + height} L ${x + width * 0.28} ${y + height} Z`;
  }
  if (shape === "dress") {
    return `M ${x + width * 0.18} ${y + 12} C ${x + width * 0.28} ${y} ${x + width * 0.72} ${y} ${x + width * 0.82} ${y + 12} L ${x + width} ${y + height} L ${x} ${y + height} Z`;
  }
  if (shape === "shoes") {
    return `M ${x} ${y + height * 0.55} C ${x + 20} ${y + 10} ${x + 56} ${y + 12} ${x + 66} ${y + height * 0.55} Z M ${x + 76} ${y + height * 0.55} C ${x + 96} ${y + 10} ${x + 132} ${y + 12} ${x + width} ${y + height * 0.55} Z`;
  }
  return `M ${x + width * 0.18} ${y} L ${x + width * 0.82} ${y} C ${x + width * 0.98} ${y + 24} ${x + width} ${y + 74} ${x + width * 0.88} ${y + height} L ${x + width * 0.12} ${y + height} C ${x} ${y + 74} ${x + width * 0.02} ${y + 24} ${x + width * 0.18} ${y} Z`;
}

export function TryOnRenderer({ avatar, clothing, overlay }: { avatar: AvatarDTO; clothing: ClothingDTO; overlay: TryOnOverlay }) {
  const patternId = `cloth-${clothing.id}`;
  return (
    <div className="avatar-stage">
      <svg viewBox="0 0 400 560" width="100%" height="100%" role="img" aria-label="Try-on preview">
        <foreignObject x="0" y="0" width="400" height="560">
          <div style={{ width: "400px", height: "560px" }}><DemoAvatar avatar={avatar} /></div>
        </foreignObject>
        <defs>
          <clipPath id={`${patternId}-clip`}>
            <path d={garmentPath(overlay)} />
          </clipPath>
          {clothing.imageDataUrl && (
            <pattern id={patternId} patternUnits="objectBoundingBox" width="1" height="1">
              <image href={clothing.imageDataUrl} width="400" height="400" preserveAspectRatio="xMidYMid slice" />
            </pattern>
          )}
        </defs>
        <path d={garmentPath(overlay)} fill={clothing.imageDataUrl ? `url(#${patternId})` : overlay.color} opacity={overlay.opacity} stroke="rgba(255,255,255,.52)" strokeWidth="2" />
        <path d={garmentPath(overlay)} fill={overlay.color} opacity={clothing.imageDataUrl ? 0.28 : 0.08} />
        {overlay.tension.map((line, index) => (
          <line key={index} x1={line.x1} y1={line.y1} x2={line.x2} y2={line.y2} stroke={line.severity > 0.5 ? "#ef4444" : "#f59e0b"} strokeWidth="4" strokeLinecap="round" opacity="0.86" />
        ))}
        <text x="200" y="34" textAnchor="middle" fill="#f8fafc" fontSize="18" fontWeight="800">{clothing.title}</text>
      </svg>
    </div>
  );
}
```

## `src/lib/ai/body-estimation.ts`

```ts
import type { FitIntent, MeasurementMap } from "@/types";

export type BodyInput = {
  heightCm: number;
  weightKg?: number;
  gender?: string;
  preferredFit?: FitIntent | string;
  chestCm?: number;
  waistCm?: number;
  hipsCm?: number;
  shoulderCm?: number;
  inseamCm?: number;
  armLengthCm?: number;
  thighCm?: number;
  neckCm?: number;
  hasFrontImage?: boolean;
  hasSideImage?: boolean;
  hasSelfie?: boolean;
};

function round1(n: number) {
  return Math.round(n * 10) / 10;
}

function clamp(n: number, min: number, max: number) {
  return Math.max(min, Math.min(max, n));
}

export function estimateBody(input: BodyInput) {
  const heightCm = clamp(input.heightCm || 175, 120, 230);
  const heightM = heightCm / 100;
  const estimatedWeight = input.weightKg || 22.5 * heightM * heightM;
  const bmi = estimatedWeight / (heightM * heightM);
  const bmiDelta = bmi - 22;

  const measurements: MeasurementMap = {
    chestCm: round1(input.chestCm ?? heightCm * 0.525 + bmiDelta * 1.15),
    waistCm: round1(input.waistCm ?? heightCm * 0.435 + bmiDelta * 1.45),
    hipsCm: round1(input.hipsCm ?? heightCm * 0.535 + bmiDelta * 1.15),
    shoulderCm: round1(input.shoulderCm ?? heightCm * 0.255 + bmiDelta * 0.25),
    inseamCm: round1(input.inseamCm ?? heightCm * 0.455),
    armLengthCm: round1(input.armLengthCm ?? heightCm * 0.36),
    thighCm: round1(input.thighCm ?? heightCm * 0.305 + bmiDelta * 0.65),
    neckCm: round1(input.neckCm ?? heightCm * 0.205 + bmiDelta * 0.2)
  };

  const captureScore = (input.hasFrontImage ? 0.22 : 0) + (input.hasSideImage ? 0.22 : 0) + (input.hasSelfie ? 0.04 : 0);
  const confidence = {
    heightCm: 0.96,
    chestCm: clamp((input.chestCm ? 0.96 : 0.58) + captureScore, 0, 0.96),
    waistCm: clamp((input.waistCm ? 0.96 : 0.52) + captureScore, 0, 0.96),
    hipsCm: clamp((input.hipsCm ? 0.96 : 0.54) + captureScore, 0, 0.96),
    shoulderCm: clamp((input.shoulderCm ? 0.94 : 0.55) + captureScore, 0, 0.95),
    inseamCm: clamp((input.inseamCm ? 0.94 : 0.48) + captureScore, 0, 0.92),
    armLengthCm: clamp((input.armLengthCm ? 0.94 : 0.5) + captureScore, 0, 0.92),
    thighCm: clamp((input.thighCm ? 0.92 : 0.47) + captureScore, 0, 0.9),
    neckCm: clamp((input.neckCm ? 0.9 : 0.5) + captureScore, 0, 0.88)
  };

  const bodyShape = bmi < 20 ? "lean" : bmi < 25 ? "balanced" : bmi < 30 ? "solid" : "strong";
  const overallConfidence = round1(
    (Object.values(confidence).reduce((sum, value) => sum + value, 0) / Object.values(confidence).length) * 100
  );

  return {
    measurements,
    estimates: {
      bmi: round1(bmi),
      estimatedWeightKg: round1(estimatedWeight),
      bodyShape,
      preferredFit: input.preferredFit || "regular",
      note: "MVP deterministic estimate. Replace with SMPL/photo reconstruction later."
    },
    confidence: {
      ...confidence,
      overall: overallConfidence / 100
    }
  };
}
```

## `src/lib/ai/clothing-classifier.ts`

```ts
import type { ClothingCategory, FitIntent, SizeChart } from "@/types";

type ClothingInput = {
  title: string;
  productUrl?: string;
  barcode?: string;
  material?: string;
  desiredFit?: string;
  fileName?: string;
};

const categories: Array<{ category: ClothingCategory; keys: string[] }> = [
  { category: "hoodie", keys: ["hoodie", "hooded", "sweatshirt", "pullover"] },
  { category: "jacket", keys: ["jacket", "coat", "parka", "blazer", "bomber", "windbreaker"] },
  { category: "shirt", keys: ["shirt", "button", "oxford", "flannel"] },
  { category: "tshirt", keys: ["t-shirt", "tee", "tshirt", "top"] },
  { category: "dress", keys: ["dress", "gown"] },
  { category: "jeans", keys: ["jeans", "denim"] },
  { category: "trousers", keys: ["trouser", "pants", "chino", "cargo"] },
  { category: "shorts", keys: ["shorts"] },
  { category: "skirt", keys: ["skirt"] },
  { category: "shoes", keys: ["shoe", "sneaker", "trainer", "boot", "loafer"] }
];

const materialPresets = [
  { key: "denim", family: "denim", stretch: "low", drape: "structured" },
  { key: "leather", family: "leather", stretch: "low", drape: "structured" },
  { key: "cotton", family: "cotton", stretch: "medium", drape: "soft" },
  { key: "jersey", family: "jersey", stretch: "high", drape: "soft" },
  { key: "wool", family: "wool", stretch: "medium", drape: "medium" },
  { key: "linen", family: "linen", stretch: "low", drape: "crisp" },
  { key: "polyester", family: "synthetic", stretch: "medium", drape: "medium" },
  { key: "nylon", family: "technical", stretch: "medium", drape: "light" },
  { key: "silk", family: "silk", stretch: "low", drape: "fluid" },
  { key: "satin", family: "satin", stretch: "low", drape: "fluid" }
];

function normalize(text: string) {
  return text.toLowerCase().replace(/[^a-z0-9\s-]/g, " ");
}

function inferCategory(text: string): ClothingCategory {
  for (const item of categories) {
    if (item.keys.some((key) => text.includes(key))) return item.category;
  }
  return "unknown";
}

function inferMaterial(text: string) {
  const found = materialPresets.find((preset) => text.includes(preset.key));
  return found || { family: "unknown", stretch: "medium", drape: "medium" };
}

function fitEase(intent: string) {
  switch (intent) {
    case "snug":
      return -2;
    case "relaxed":
      return 6;
    case "oversized":
      return 12;
    default:
      return 2;
  }
}

export function buildDefaultSizeChart(category: ClothingCategory, desiredFit: FitIntent | string = "regular"): SizeChart {
  const sizes = ["XS", "S", "M", "L", "XL", "XXL"];
  const baseTop = [88, 96, 104, 112, 122, 132];
  const baseWaist = [68, 76, 84, 92, 102, 112];
  const baseHip = [88, 96, 104, 112, 122, 132];
  const ease = fitEase(desiredFit);
  const chart: SizeChart = {};

  sizes.forEach((size, i) => {
    if (["jeans", "trousers", "shorts", "skirt"].includes(category)) {
      chart[size] = {
        waistCm: baseWaist[i] + Math.max(ease / 2, 0),
        hipsCm: baseHip[i] + ease,
        thighCm: Math.round((baseHip[i] * 0.31 + ease / 2) * 10) / 10,
        inseamCm: category === "shorts" ? 22 + i : 78 + i
      };
    } else if (category === "dress") {
      chart[size] = {
        chestCm: baseTop[i] + ease,
        waistCm: baseWaist[i] + ease / 2,
        hipsCm: baseHip[i] + ease,
        lengthCm: 92 + i * 2,
        shoulderCm: 37 + i * 1.5
      };
    } else if (category === "shoes") {
      chart[size] = { lengthCm: 23.5 + i * 0.8 };
    } else {
      chart[size] = {
        chestCm: baseTop[i] + ease,
        shoulderCm: 39 + i * 1.8,
        waistCm: baseWaist[i] + ease,
        lengthCm: category === "jacket" ? 66 + i * 1.4 : 62 + i * 1.2,
        sleeveCm: 60 + i * 1.1
      };
    }
  });

  return chart;
}

export function classifyClothing(input: ClothingInput) {
  const joined = normalize([input.title, input.productUrl, input.barcode, input.material, input.fileName].filter(Boolean).join(" "));
  const category = inferCategory(joined);
  const material = inferMaterial(joined);
  const desiredFit = input.desiredFit || "regular";
  const categoryConfidence = category === "unknown" ? 0.38 : 0.84;
  const materialConfidence = material.family === "unknown" ? 0.3 : 0.72;

  return {
    category,
    desiredFit,
    analysis: {
      category,
      categoryConfidence,
      materialFamily: material.family,
      materialStretch: material.stretch,
      materialDrape: material.drape,
      materialConfidence,
      inputSignals: {
        hasTitle: Boolean(input.title),
        hasUrl: Boolean(input.productUrl),
        hasBarcode: Boolean(input.barcode),
        hasImage: Boolean(input.fileName)
      },
      note: "MVP classifier uses keywords. Replace with image/text model later."
    },
    sizeChart: buildDefaultSizeChart(category, desiredFit)
  };
}
```

## `src/lib/ai/fit-recommendation.ts`

```ts
import type { ClothingCategory, FitRecommendation, MeasurementMap, SizeChart, SizeSpec } from "@/types";

type FitInput = {
  measurements: MeasurementMap;
  category: ClothingCategory | string;
  sizeChart: SizeChart;
  selectedSize: string;
  fitIntent?: string;
  materialStretch?: string;
};

function clamp(n: number, min: number, max: number) {
  return Math.max(min, Math.min(max, n));
}

function round1(n: number) {
  return Math.round(n * 10) / 10;
}

function targetEase(category: string, zone: string, intent = "regular") {
  const base: Record<string, Record<string, number>> = {
    snug: { chestCm: 0, waistCm: 0, hipsCm: 1, shoulderCm: -0.5, thighCm: 0 },
    regular: { chestCm: 5, waistCm: 3, hipsCm: 4, shoulderCm: 1.5, thighCm: 3 },
    relaxed: { chestCm: 9, waistCm: 7, hipsCm: 8, shoulderCm: 3, thighCm: 6 },
    oversized: { chestCm: 16, waistCm: 13, hipsCm: 13, shoulderCm: 6, thighCm: 10 }
  };
  const value = base[intent]?.[zone] ?? base.regular[zone] ?? 3;
  if (["jeans", "trousers", "shorts", "skirt"].includes(category) && zone === "waistCm") return value - 2;
  return value;
}

function zoneStatus(ease: number, target: number) {
  const delta = ease - target;
  if (delta < -5) return { status: "tight" as const, severity: clamp(Math.abs(delta) / 12, 0.45, 1), label: "too tight" };
  if (delta < -1.5) return { status: "close" as const, severity: clamp(Math.abs(delta) / 10, 0.2, 0.72), label: "close fit" };
  if (delta <= 6) return { status: "good" as const, severity: 0.08, label: "good fit" };
  if (delta <= 14) return { status: "relaxed" as const, severity: clamp(delta / 20, 0.18, 0.66), label: "relaxed" };
  return { status: "oversized" as const, severity: clamp(delta / 26, 0.4, 1), label: "very loose" };
}

function relevantZones(category: string): Array<keyof SizeSpec & keyof MeasurementMap> {
  if (["jeans", "trousers", "shorts", "skirt"].includes(category)) return ["waistCm", "hipsCm", "thighCm", "inseamCm"];
  if (category === "dress") return ["chestCm", "waistCm", "hipsCm", "shoulderCm"];
  if (category === "shoes") return [];
  return ["chestCm", "shoulderCm", "waistCm"];
}

function scoreSize(measurements: MeasurementMap, category: string, spec: SizeSpec, intent: string) {
  const zones = relevantZones(category).filter((zone) => spec[zone] != null && measurements[zone] != null);
  if (!zones.length) return 0;
  const total = zones.reduce((sum, zone) => {
    const ease = Number(spec[zone]) - Number(measurements[zone]);
    const target = targetEase(category, zone, intent);
    return sum + Math.abs(ease - target);
  }, 0);
  return total / zones.length;
}

export function recommendFit(input: FitInput): FitRecommendation {
  const { measurements, category, sizeChart, selectedSize } = input;
  const fitIntent = input.fitIntent || "regular";
  const sizes = Object.keys(sizeChart);
  const selectedSpec = sizeChart[selectedSize] || sizeChart[sizes[0]] || {};

  let bestSize = selectedSize;
  let bestScore = Number.POSITIVE_INFINITY;
  for (const size of sizes) {
    const score = scoreSize(measurements, category, sizeChart[size], fitIntent);
    if (score < bestScore) {
      bestScore = score;
      bestSize = size;
    }
  }

  const zones = relevantZones(category)
    .filter((zone) => selectedSpec[zone] != null)
    .map((zone) => {
      const bodyCm = Number(measurements[zone]);
      const garmentCm = Number(selectedSpec[zone]);
      const easeCm = round1(garmentCm - bodyCm);
      const target = targetEase(category, zone, fitIntent);
      const status = zoneStatus(easeCm, target);
      const readable = zone.replace("Cm", "").replace(/([A-Z])/g, " $1").toLowerCase();
      return {
        zone: readable,
        status: status.status,
        severity: round1(status.severity),
        message: `${readable}: ${status.label} (${easeCm > 0 ? "+" : ""}${easeCm}cm ease)`,
        bodyCm,
        garmentCm,
        easeCm
      };
    });

  if (category === "shoes") {
    zones.push({ zone: "shoe length", status: "unknown", severity: 0.5, message: "Shoe fit needs foot length input in V2." });
  }

  const critical = zones.filter((zone) => zone.status === "tight").length;
  const loose = zones.filter((zone) => zone.status === "oversized").length;
  const averageSeverity = zones.length ? zones.reduce((sum, zone) => sum + zone.severity, 0) / zones.length : 0.35;
  const confidence = clamp(1 - averageSeverity * 0.42 - critical * 0.08, 0.42, 0.94);
  const returnRisk = critical > 0 || averageSeverity > 0.64 ? "high" : averageSeverity > 0.32 || loose > 0 ? "medium" : "low";

  const verdict = selectedSize === bestSize ? "Recommended" : `Try ${bestSize}`;
  const summary =
    selectedSize === bestSize
      ? `Size ${selectedSize} is the best match for a ${fitIntent} fit.`
      : `Size ${selectedSize} may work, but ${bestSize} better matches your ${fitIntent} preference.`;

  const alternatives = sizes
    .filter((size) => size !== selectedSize)
    .map((size) => ({ size, score: scoreSize(measurements, category, sizeChart[size], fitIntent) }))
    .sort((a, b) => a.score - b.score)
    .slice(0, 2)
    .map((item) => ({
      size: item.size,
      reason: item.size === bestSize ? "Best mathematical fit based on your avatar measurements." : "Secondary option if you want a different silhouette."
    }));

  return {
    selectedSize,
    recommendedSize: bestSize,
    confidence: round1(confidence * 100),
    verdict,
    summary,
    returnRisk,
    zones,
    alternatives
  };
}
```

## `src/lib/ai/tryon-overlay.ts`

```ts
import type { ClothingCategory, FitRecommendation, MeasurementMap, TryOnOverlay } from "@/types";

const colorMap: Record<string, string> = {
  black: "#111827",
  white: "#f8fafc",
  red: "#b91c1c",
  blue: "#1d4ed8",
  green: "#15803d",
  grey: "#64748b",
  gray: "#64748b",
  beige: "#d6c3a3",
  brown: "#7c2d12",
  pink: "#db2777",
  purple: "#7e22ce",
  yellow: "#eab308",
  orange: "#ea580c",
  navy: "#1e3a8a",
  denim: "#315f8c"
};

function clamp(n: number, min: number, max: number) {
  return Math.max(min, Math.min(max, n));
}

function inferColor(input?: string | null, material?: string | null) {
  const text = `${input || ""} ${material || ""}`.toLowerCase();
  for (const [key, value] of Object.entries(colorMap)) {
    if (text.includes(key)) return value;
  }
  return "#475569";
}

export function buildTryOnOverlay(args: {
  category: ClothingCategory | string;
  measurements: MeasurementMap;
  color?: string | null;
  material?: string | null;
  result: FitRecommendation;
}): TryOnOverlay {
  const { category, measurements, result } = args;
  const chestScale = clamp(measurements.chestCm / 104, 0.82, 1.26);
  const hipScale = clamp(measurements.hipsCm / 104, 0.82, 1.28);
  const waistScale = clamp(measurements.waistCm / 84, 0.82, 1.28);
  const widthTop = Math.round(150 * chestScale);
  const widthBottom = Math.round(128 * hipScale);
  const isLoose = result.zones.some((zone) => zone.status === "oversized" || zone.status === "relaxed");
  const looseness = isLoose ? 1.08 : 1;
  const color = inferColor(args.color, args.material);

  if (["jeans", "trousers", "shorts", "skirt"].includes(category)) {
    return {
      category,
      shape: "bottom",
      x: Math.round(200 - (widthBottom * looseness) / 2),
      y: 244,
      width: Math.round(widthBottom * looseness),
      height: category === "shorts" || category === "skirt" ? 112 : 230,
      color,
      opacity: 0.9,
      tension: result.zones
        .filter((zone) => zone.status === "tight" || zone.status === "close")
        .slice(0, 3)
        .map((zone, index) => ({ x1: 150 + index * 35, y1: 275 + index * 30, x2: 250 - index * 20, y2: 282 + index * 30, severity: zone.severity }))
    };
  }

  if (category === "dress") {
    return {
      category,
      shape: "dress",
      x: Math.round(200 - (widthTop * looseness) / 2),
      y: 118,
      width: Math.round(widthTop * looseness),
      height: 270,
      color,
      opacity: 0.9,
      tension: result.zones
        .filter((zone) => zone.status === "tight" || zone.status === "close")
        .slice(0, 3)
        .map((zone, index) => ({ x1: 154 + index * 30, y1: 160 + index * 35, x2: 246 - index * 20, y2: 168 + index * 35, severity: zone.severity }))
    };
  }

  if (category === "shoes") {
    return {
      category,
      shape: "shoes",
      x: 129,
      y: 498,
      width: 142,
      height: 44,
      color,
      opacity: 0.92,
      tension: []
    };
  }

  const height = category === "jacket" ? 168 : category === "hoodie" ? 154 : 140;
  const shoulderBoost = category === "jacket" || category === "hoodie" ? 18 : 6;

  return {
    category,
    shape: "top",
    x: Math.round(200 - (widthTop * looseness + shoulderBoost) / 2),
    y: 112,
    width: Math.round(widthTop * looseness + shoulderBoost),
    height,
    color,
    opacity: 0.9,
    tension: result.zones
      .filter((zone) => zone.status === "tight" || zone.status === "close")
      .slice(0, 3)
      .map((zone, index) => ({ x1: 145 + index * 28, y1: 150 + index * 28, x2: 255 - index * 22, y2: 158 + index * 28, severity: zone.severity }))
  };
}
```

## `src/lib/auth.ts`

```ts
import jwt from "jsonwebtoken";
import bcrypt from "bcryptjs";
import { NextRequest, NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";

const COOKIE_NAME = "tryfit_token";
const THIRTY_DAYS = 60 * 60 * 24 * 30;

export type AuthUser = {
  id: string;
  email: string;
  name: string | null;
};

function getJwtSecret() {
  const secret = process.env.JWT_SECRET;
  if (!secret && process.env.NODE_ENV === "production") {
    throw new Error("JWT_SECRET is required in production.");
  }
  return secret || "development-only-secret-change-me";
}

export async function hashPassword(password: string) {
  return bcrypt.hash(password, 12);
}

export async function verifyPassword(password: string, hash: string) {
  return bcrypt.compare(password, hash);
}

export function createToken(user: AuthUser) {
  return jwt.sign({ sub: user.id, email: user.email }, getJwtSecret(), { expiresIn: "30d" });
}

export function setAuthCookie(response: NextResponse, token: string) {
  response.cookies.set(COOKIE_NAME, token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: THIRTY_DAYS
  });
}

export function clearAuthCookie(response: NextResponse) {
  response.cookies.set(COOKIE_NAME, "", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 0
  });
}

export async function getAuthUser(request: NextRequest): Promise<AuthUser | null> {
  const token = request.cookies.get(COOKIE_NAME)?.value;
  if (!token) return null;

  try {
    const decoded = jwt.verify(token, getJwtSecret()) as { sub?: string };
    if (!decoded.sub) return null;

    const user = await prisma.user.findUnique({
      where: { id: decoded.sub },
      select: { id: true, email: true, name: true }
    });

    return user;
  } catch {
    return null;
  }
}

export async function requireAuth(request: NextRequest) {
  const user = await getAuthUser(request);
  if (!user) {
    return { user: null, response: NextResponse.json({ error: "Unauthorized" }, { status: 401 }) };
  }
  return { user, response: null };
}
```

## `src/lib/client-api.ts`

```ts
export async function api<T>(path: string, options: RequestInit = {}): Promise<T> {
  const res = await fetch(path, {
    ...options,
    headers: {
      ...(options.body instanceof FormData ? {} : { "Content-Type": "application/json" }),
      ...(options.headers || {})
    },
    credentials: "include"
  });

  const data = await res.json().catch(() => ({}));
  if (!res.ok) {
    throw new Error(data.error || `Request failed: ${res.status}`);
  }
  return data as T;
}
```

## `src/lib/files.ts`

```ts
export async function fileToDataUrl(value: FormDataEntryValue | null, maxBytes = 2_500_000) {
  if (!value || typeof value === "string") return null;
  const file = value as File;
  if (!file.size) return null;
  if (file.size > maxBytes) {
    throw new Error(`File ${file.name} is too large. Max size is ${Math.round(maxBytes / 1_000_000)}MB.`);
  }
  const buffer = Buffer.from(await file.arrayBuffer());
  const base64 = buffer.toString("base64");
  return `data:${file.type || "application/octet-stream"};base64,${base64}`;
}

export function toNumber(value: FormDataEntryValue | null, fallback?: number) {
  if (value == null || typeof value !== "string" || value.trim() === "") return fallback;
  const n = Number(value);
  return Number.isFinite(n) ? n : fallback;
}

export function toText(value: FormDataEntryValue | null, fallback = "") {
  if (value == null || typeof value !== "string") return fallback;
  return value.trim();
}
```

## `src/lib/prisma.ts`

```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["query", "error", "warn"] : ["error"]
  });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

## `src/types/index.ts`

```ts
export type FitIntent = "snug" | "regular" | "relaxed" | "oversized";

export type MeasurementMap = {
  chestCm: number;
  waistCm: number;
  hipsCm: number;
  shoulderCm: number;
  inseamCm: number;
  armLengthCm: number;
  thighCm: number;
  neckCm: number;
};

export type AvatarDTO = {
  id: string;
  displayName?: string | null;
  heightCm: number;
  weightKg?: number | null;
  gender?: string | null;
  preferredFit: FitIntent | string;
  measurements: MeasurementMap;
  estimates: Record<string, unknown>;
  confidence: Record<string, number>;
  frontImageDataUrl?: string | null;
  sideImageDataUrl?: string | null;
  selfieDataUrl?: string | null;
};

export type ClothingCategory =
  | "tshirt"
  | "shirt"
  | "hoodie"
  | "jacket"
  | "dress"
  | "jeans"
  | "trousers"
  | "shorts"
  | "skirt"
  | "shoes"
  | "unknown";

export type SizeSpec = {
  chestCm?: number;
  waistCm?: number;
  hipsCm?: number;
  shoulderCm?: number;
  lengthCm?: number;
  sleeveCm?: number;
  inseamCm?: number;
  thighCm?: number;
};

export type SizeChart = Record<string, SizeSpec>;

export type ClothingDTO = {
  id: string;
  title: string;
  brand?: string | null;
  sourceType: string;
  productUrl?: string | null;
  barcode?: string | null;
  imageDataUrl?: string | null;
  color?: string | null;
  material?: string | null;
  desiredFit: FitIntent | string;
  category: ClothingCategory | string;
  analysis: Record<string, unknown>;
  sizeChart: SizeChart;
  createdAt: string;
};

export type FitZone = {
  zone: string;
  status: "tight" | "close" | "good" | "relaxed" | "oversized" | "unknown";
  severity: number;
  message: string;
  bodyCm?: number;
  garmentCm?: number;
  easeCm?: number;
};

export type FitRecommendation = {
  selectedSize: string;
  recommendedSize: string;
  confidence: number;
  verdict: string;
  summary: string;
  returnRisk: "low" | "medium" | "high";
  zones: FitZone[];
  alternatives: Array<{ size: string; reason: string }>;
};

export type TryOnOverlay = {
  category: string;
  shape: "top" | "bottom" | "dress" | "shoes";
  x: number;
  y: number;
  width: number;
  height: number;
  color: string;
  opacity: number;
  tension: Array<{ x1: number; y1: number; x2: number; y2: number; severity: number }>;
};

export type TryOnSessionDTO = {
  id: string;
  selectedSize: string;
  fitIntent: string;
  result: FitRecommendation;
  overlay: TryOnOverlay;
  createdAt: string;
  clothingItem?: ClothingDTO;
};
```

## `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": false,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

