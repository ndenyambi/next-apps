# Next Apps — Task Tracker

A Next.js + Prisma practice project for a simple task tracker backed by MongoDB.

## What it does

- Create tasks with a date and a "remember" flag (`pages/create.tsx`, `pages/task-tracker.tsx`)
- List and manage tasks through a Next.js API route backed by Prisma
- A `Products` model also exists in the schema from an earlier product-listing exercise in the same sandbox

## Tech stack

- Next.js (Pages Router)
- Prisma ORM
- MongoDB
- Axios for client-side API calls

## Setup

```bash
npm install
```

Create a `.env` with:

```
DATABASE_URL="your-mongodb-connection-string"
```

Then:

```bash
npx prisma generate
npm run dev
```

> Note: an earlier `.env` with a live database credential was committed to this repo's history and has been removed from history — rotate that database credential if you have not already. Always keep `.env` out of version control (see `.gitignore`).

---

Developed by Nfor Nde Nyambi — https://nde.ndetek.com
