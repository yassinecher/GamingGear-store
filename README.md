# GamingGear Store

A full-stack gaming and PC hardware commerce application built with **Next.js**, **TypeScript**, **Prisma** and **PostgreSQL**.

The application models a product catalog and order workflow for gaming hardware, including PC components and configurable builds.

## Features represented in the application

- Product and category management.
- Product images and additional product attributes.
- Featured and archived product states.
- Stock, pricing and discount fields.
- Customer and order records.
- PC component categories and build-related data.
- Accessory bundles and product relationships.
- User accounts and role information.

## Tech stack

| Layer | Technology |
|---|---|
| Web framework | Next.js 13 |
| UI | React 18, TypeScript |
| Database access | Prisma 5 |
| Database | PostgreSQL |
| Authentication | NextAuth |
| Media | Cloudinary integration |
| Styling and components | Tailwind CSS, Radix UI, Mantine and related React libraries |

## Getting started

### Requirements

- Node.js and npm
- PostgreSQL
- A configured database connection

### Installation

```bash
git clone https://github.com/yassinecher/GamingGear-store.git
cd GamingGear-store
npm install
```

Create a local `.env` file and configure the variables required by the application, including the Prisma `DATABASE_URL` and authentication or media-provider credentials used by your setup.

Generate the Prisma client:

```bash
npx prisma generate
```

Start the development server:

```bash
npm run dev
```

Open http://localhost:3000.

### Available scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build the application |
| `npm run start` | Start the production server |
| `npm run lint` | Run the configured Next.js lint command |

## Database

The Prisma schema is in `prisma/schema.prisma`. It defines users, products, categories, images, orders, order items and PC hardware relationships.

Before deploying, review the schema and create a migration workflow appropriate for the target database. Do not use production credentials in committed files.

## Project status

This repository contains the application source and Prisma data model. Deployment details and production availability should be verified against the current environment.

## Author

Developed by [Yassine Cherni](https://github.com/yassinecher).
