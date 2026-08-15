# Infinity — Furniture, Perfected

A luxury furniture showcase platform with a public storefront for customers and a protected admin catalog & analytics workspace. Designed to showcase curated furniture collections and drive shoppers to marketplace listings (Amazon, Flipkart).

## Stack

- **Monorepo**: `pnpm` workspaces
- **Runtime**: Node.js 24, TypeScript 5.9
- **Frontend**: React 19, Vite 7, Tailwind CSS v4, Wouter, TanStack Query
- **Backend API**: Express 5
- **Database & ORM**: PostgreSQL + Drizzle ORM
- **Validation**: Zod
- **API Spec & Client**: OpenAPI 3.1 + Orval codegen

## Project Structure

```
.
├── artifacts/
│   ├── api-server/         # Express API server (port 8080)
│   └── furniture-store/    # React storefront & admin SPA (port 23155)
├── lib/
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-spec/           # OpenAPI spec (openapi.yaml)
│   ├── api-zod/            # Generated Zod validation schemas
│   └── db/                 # Drizzle ORM schema and DB connection
├── scripts/                # Utility scripts
└── pnpm-workspace.yaml     # Monorepo configuration
```

## Quick Start

### 1. Environment Setup
Copy `.env.example` to `.env` and set your PostgreSQL connection string:
```bash
cp .env.example .env
```

### 2. Install Dependencies
```bash
pnpm install
```

### 3. Database Schema Push
Push the database schema to your local or hosted PostgreSQL instance:
```bash
pnpm --filter @workspace/db run push
```

### 4. Development Servers

Run API server (port 8080):
```bash
pnpm --filter @workspace/api-server run dev
```

Run Storefront UI (port 23155):
```bash
PORT=23155 BASE_PATH=/ pnpm --filter @workspace/furniture-store run dev
```

### 5. Build & Typecheck
```bash
pnpm run build
```

## Admin Portal
Access the admin portal at `/admin/login` on the storefront.
Auth uses secure HTTP-only session cookies with password verification.
