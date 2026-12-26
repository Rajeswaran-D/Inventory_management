# Smart Inventory & Billing System

Inventory and billing system for an envelope manufacturing workflow. The active stack is:

- Backend: Node.js + Express
- Database: PostgreSQL
- Frontend: React + Vite

## Features

- Product master and product variant management
- Inventory tracking with stock-in / stock-out
- Billing with GST calculation
- Sales history and reporting exports
- Customer management
- Role-based authentication

## Project Structure

```text
Inventory_management/
├── backend/
│   ├── scripts/             # API & database test/debug scripts
│   ├── src/
│   │   ├── config/          # Catalog & product configurations
│   │   ├── controllers/     # Express route handlers
│   │   ├── data/            # Static product definitions
│   │   ├── lib/             # Database wrapper, auth & store helpers
│   │   ├── middleware/      # JWT & role-based auth middleware
│   │   ├── routes/          # API route definitions
│   │   ├── utils/           # Mailer & utility helpers
│   │   ├── autoSeed.js
│   │   ├── autoSeedUsers.js
│   │   └── seedPostgres.js
│   ├── .env.example
│   ├── package.json
│   ├── schema.sql
│   └── server.js
├── build/                   # Electron app icons & icon builder
├── docs/
│   ├── auth/                # Authentication & RBAC documentation
│   ├── guides/              # Setup, architecture & testing guides
│   ├── reports/             # Implementation summaries & audit reports
│   └── archive/             # Legacy Python prototype archive
├── frontend/
│   ├── public/
│   ├── src/
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
├── scripts/                 # Root database maintenance scripts
├── main.js                  # Electron main process
├── preload.js               # Electron preload bridge
├── package.json
└── README.md
```

## Backend Environment

Create `backend/.env`:

```env
PORT=5000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/inventory_management
JWT_SECRET=change_this_to_secure_key
FRONTEND_URL=http://localhost:5173
POSTGRES_SSL=false
```

## Install

Root:

```bash
npm install
```

Backend:

```bash
cd backend
npm install
```

Frontend:

```bash
cd frontend
npm install
```

## Seed PostgreSQL

```bash
cd backend
npm run seed
```

This creates tables and seeds:

- base product data
- inventory records
- pricing tiers
- default users

## Run

Root:

```bash
npm run dev
```

Or manually:

```bash
cd backend
npm run dev
```

```bash
cd frontend
npm run dev
```

## API Notes

Main backend routes:

- `/api/auth`
- `/api/products`
- `/api/inventory`
- `/api/sales`
- `/api/customers`
- `/api/reports`
- `/api/pricing-tiers`

## Verification

Useful backend scripts:

```bash
cd backend
npm run verify:api
npm run test:reports
npm run test:download
```

## Migration Status

The active Node backend uses PostgreSQL only. Old database runtime files have been removed from the backend codepath.
