# Gotechnicians

Gotechnicians is a service-booking and second-hand appliance website for Indian cities. Customers can book home and office repairs (AC, laptop, appliances, cleaning, plumbing, electrical), browse inspected second-hand products, read the blog, and leave reviews. Staff manage services, location pages, products, reviews, and blog posts from an admin dashboard.

Live site: [www.gotechnicians.com](https://www.gotechnicians.com)

## Features

- Service catalog with sub-services, inclusions/exclusions, duration, and per-city pricing.
- Location landing pages such as `/service/ac-repair-service-in-mumbai`, created for a service in each city or locality.
- Second-hand product catalog with filtering, sorting, availability, and product reviews.
- Reviews for services, sub-services, products, and second-hand categories.
- Blog with rich text content, FAQs, and optional custom JSON-LD.
- Booking flow with contact, address, and time-slot collection; confirmations are emailed through Brevo.
- Admin dashboard with CRUD screens for every content type.
- SEO: per-page metadata, canonical URLs, sitemap, robots rules, and Organization, LocalBusiness, Service, FAQ, and Breadcrumb structured data.

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router, React Server Components) |
| UI | React 19, Tailwind CSS v4, shadcn/ui (radix-nova), Lucide icons |
| Database | MongoDB via Prisma 6 |
| Auth | NextAuth v4 credentials provider (JWT sessions) |
| Media | Cloudinary |
| Email | Brevo transactional email API |
| Validation | Zod + React Hook Form |
| Rich text | Tiptap |
| Language | TypeScript |

## Requirements

- Node.js 20.9 or newer
- npm
- A MongoDB database (Atlas or self-hosted)
- A Cloudinary account for image uploads
- A Brevo account for transactional email

## Quick start

```bash
# 1. Install dependencies (also runs `prisma generate`)
npm install

# 2. Create .env in the project root and fill in the values
#    See the environment table below or copy .env.example

# 3. Sync the Prisma schema to MongoDB
npx prisma db push

# 4. Create an admin user (interactive prompt)
npm run user:register

# 5. Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Sign in at `/auth/signin` with the user created in step 4.

There is no public registration page. Accounts are created with the `user:register` script or directly in the database.

## Environment variables

Create `.env` in the repo root. A template is available at [.env.example](./.env.example).

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | MongoDB connection string, e.g. `mongodb+srv://user:pass@cluster/db` |
| `NEXTAUTH_URL` | Yes | Public site URL. `http://localhost:3000` in development |
| `NEXTAUTH_SECRET` | Yes | Secret used to sign sessions. Generate with `openssl rand -base64 32` |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` | For uploads | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | For uploads | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | For uploads | Cloudinary API secret (server only) |
| `BREVO_API_KEY` | For email | Brevo API key |
| `SMTP_EMAIL` | For email | Verified sender address in Brevo |
| `RECEIVER_MAIL` | For email | Inbox that receives contact, complaint, and booking notifications |

`NEXT_PUBLIC_UPLOAD_PRESET`, `BREVO_SMTP_KEY`, and `SMTP_LOGIN` appear in older env files but are not read by the current code.

The `DATABASE_URL` database is used directly, so point it at a dedicated database rather than a shared one.

## Available scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run user:register` | Create an admin user (interactive) |
| `npm run localities:add` | Bulk-add localities to a city (interactive) |
| `npm run location-pages-localities:add` | Create a location page for every service × active locality |
| `npx tsx scripts/migrate-services-to-location-pages.ts` | Create city-level location pages for every service × active city |
| `npx tsx scripts/fix-duplicate-city-slugs.ts` | Repair locality slugs that repeat the city slug |
| `npx prisma db push` | Apply the Prisma schema to MongoDB |
| `npx prisma generate` | Regenerate the Prisma client after model changes |
| `npx prisma studio` | Browse the database in Prisma Studio |

## Project structure

```text
app/                  App Router pages, API routes, sitemap
  (second-hand)/      Root-level category pages, e.g. /buy-second-hand-air-conditioner
  admin/              Protected admin dashboard and CRUD screens
  api/                Route handlers for CRUD, upload, and booking
  service/            Service listing, service pages, and location pages
components/           Feature components and shadcn/ui primitives (components/ui)
context/              Cart provider
lib/
  action/             Server actions for reads, writes, and email
  seo/                JSON-LD builders
  auth.ts             NextAuth configuration
  prisma.ts           Prisma client singleton
prisma/
  schema.prisma       Datasource, generator, and shared types
  models/             Multi-file Prisma models
public/               Static assets, robots.txt, logos
scripts/              One-off database utilities
types/                Shared TypeScript types
proxy.ts              Next 16 proxy (formerly middleware) guarding /admin
```

## Documentation

| Document | Contents |
| --- | --- |
| [Getting started](./docs/getting-started.md) | Local setup, environment, database, admin user, troubleshooting |
| [Architecture](./docs/architecture.md) | Rendering model, data flow, auth, caching, external services |
| [Data model](./docs/data-model.md) | Prisma models, relationships, pricing, publishing flags |
| [Routes](./docs/routes.md) | Public and admin URL map, slug conventions, route resolution |
| [API reference](./docs/api-reference.md) | HTTP endpoints and server actions |
| [SEO](./docs/seo.md) | Metadata, structured data, sitemap, URL strategy |
| [Admin guide](./docs/admin-guide.md) | Content workflow for editors and site managers |
| [Development guide](./docs/development.md) | Conventions, common tasks, known gaps |
| [Design system](./DESIGN.md) | Colors, typography, elevation, component rules |

## Deployment

The app deploys like a standard Next.js application; Vercel is the simplest target. Before going live:

1. Set every required environment variable in the hosting provider.
2. Ensure `postinstall` can run `prisma generate` during the build.
3. Allow the hosting provider's IPs in MongoDB Atlas.
4. Set `NEXTAUTH_URL` to the production URL.
5. Run `npx prisma db push` against the production database if the schema changed.
6. Create at least one admin user.

The production domain `https://www.gotechnicians.com` is hard-coded in several places: root metadata, the sitemap route, `public/robots.txt`, and the SEO builders in `lib/seo/`. Update those if the domain changes.

## Design

See [DESIGN.md](./DESIGN.md) for the visual language: "The Digital Atmosphere", surface layering, typography scale, and component rules.
