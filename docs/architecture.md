# Architecture

## Overview

Gotechnicians is a single Next.js 16 application. There is no separate backend: pages read from MongoDB through Prisma on the server, mutations run through server actions or route handlers, and a small set of client components owns interactive state.

```text
Browser
  |
  |  HTML / RSC payload, fetch()
  v
Next.js App Router
  |-- Server Components ------> Prisma ------> MongoDB
  |-- Server Actions ---------> Prisma ------> MongoDB
  |-- Route Handlers ---------> Prisma ------> MongoDB
  |                         \-> Cloudinary (uploads)
  |                         \-> Brevo (email)
  |
  |-- proxy.ts -> NextAuth -> protects /admin/*
```

External services:

| Service | Used for | Code |
| --- | --- | --- |
| MongoDB | All persistent data | `prisma/`, `lib/prisma.ts` |
| Cloudinary | Admin image uploads | `app/api/upload/route.ts`, `components/ImageUpload.tsx` |
| Brevo | Contact, complaint, and booking email | `lib/action/send-email.ts` |
| NextAuth | Admin authentication | `lib/auth.ts`, `app/api/auth/[...nextauth]/route.ts`, `proxy.ts` |
| Google Analytics, Tag Manager, Google Ads, Meta Pixel | Analytics and conversion tracking | `app/layout.tsx` |

## Rendering model

The app uses the App Router with React Server Components.

- Pages are async server components by default. They fetch data directly through `lib/action/*` or Prisma, so no HTTP round trip is needed for the initial render.
- Client components are used only where interactivity requires them: the cart, booking dialog, admin forms and tables, filters, carousels, review forms, and the rich text editor. They are marked with `"use client"`.
- Next.js 16 passes `params` and `searchParams` as promises. Route components and `generateMetadata` await them, for example `const { slug } = await params;`.
- `proxy.ts` is the Next.js 16 replacement for `middleware.ts`. It always runs on the Node.js runtime and matches `/admin/:path*`.

There is no global admin layout. Admin pages render inside the root layout, so the public navbar, footer, and sticky contact buttons still appear. Each admin page supplies its own page heading and spacing.

## Directory layout

| Path | Responsibility |
| --- | --- |
| `app/` | Routes, layouts, metadata, API handlers |
| `app/(second-hand)/[slug]` | Second-hand category pages at the site root |
| `app/admin/` | Protected dashboard and content CRUD screens |
| `app/api/` | Route handlers for CRUD, upload, auth, and booking |
| `components/` | Feature components; `components/ui/` holds shadcn primitives |
| `context/CartContext.tsx` | In-memory cart shared by service and product pages |
| `lib/action/` | Server actions for queries, mutations, and email |
| `lib/seo/` | JSON-LD builders (organization, service, FAQ, breadcrumb) |
| `lib/prisma.ts` | Prisma client singleton, reused across hot reloads |
| `prisma/schema.prisma` | Datasource, generator, and shared composite types |
| `prisma/models/*.prisma` | Multi-file model definitions |
| `scripts/` | Interactive and one-off database utilities |
| `types/` | Shared TypeScript types and NextAuth augmentation |
| `proxy.ts` | Auth guard for `/admin/*` |

## Data flow

### Service and location pages

Both live under `app/service/[service]/page.tsx`.

1. The page awaits `params` and gets the slug.
2. If the slug contains `-in-`, it is treated as a location page.
3. The page looks up `LocationPage` by slug. If found, it loads the parent service via `LocationPage.serviceSlug`, reviews by the parent service slug, related location pages for the same service, the city, and recent blogs, then renders `LocationPageContent`.
4. If no location page matches, or the slug is a normal service slug, it renders the regular service page.
5. The service lookup is wrapped in `unstable_cache` with a 60-second revalidation window and the `service` tag.

The location page is served at `/service/<location-slug>`. It is not nested under the city.

### Booking

1. Customers add sub-services or products to the cart. `CartContext` keeps the cart in React state; it is not persisted to local storage or the database.
2. `CartDialog` collects contact details, address, date, and time slot in four steps and validates with Zod.
3. It posts the payload to `/api/booking`.
4. `sendBookingEmail` sends an admin notification and, when an email was provided, a customer confirmation through Brevo.
5. No booking document is created. The inbox is the system of record.

Taxes and fees are calculated client-side at 18% of the subtotal in `getCheckoutTotals`.

### Reviews

- Public review forms call server actions directly: `createReview` (services, sub-services, and categories) and `createProductReview` (products and categories). Neither requires a session.
- The actions create the review and call `revalidatePath` for the affected service, category, or product review page.
- Admin update and delete go through `updateReview` and `deleteReview`, which do check the session.
- Ratings are stored as strings and parsed with `Number()` when averages are calculated.

### Admin CRUD

Admin list and form pages are client components. They call route handlers such as `/api/service`, `/api/second-hand/product`, or `/api/location-page`, and use server actions for the blog and review forms. Mutations call `revalidatePath` for the affected public and admin paths.

## Authentication and authorization

- **Provider:** NextAuth credentials. `authorize` looks up the user by email and compares the password with bcrypt.
- **Sessions:** JWT strategy. The user id is copied into the token and session in the callbacks.
- **Page protection:** `proxy.ts` wraps `/admin/:path*` with `next-auth/middleware`.
- **API protection:** Mutating handlers call `getServerSession(authOptions)` and return `401` when there is no session.
- **Server actions:** Most admin mutations check the session. `deleteLocationPage` and `togglePublishLocationPage` do not; they currently rely on the admin pages being behind the proxy.

Public endpoints are intentionally open:

- Service, blog, category, city, locality, and location-page reads.
- Review reads.
- Booking submission.
- Review creation through server actions.

Admin accounts are created with `npm run user:register`. There is no sign-up route.

## Caching and revalidation

- `getCachedServiceBySlug` in `app/service/[service]/page.tsx` uses `unstable_cache` for 60 seconds with the tag `service`.
- Direct Prisma reads are not cached by Next.js.
- Mutations call `revalidatePath` for the pages they affect, for example `/service`, `/service/<slug>`, `/admin/service`, and `/blog`.
- The sitemap is generated on each request from published and visible content.

## Error handling

- Server actions return a discriminated result: `{ success: true, data }` or `{ success: false, error }`. Some actions return `null` on failure, and the email actions return `{ status, message }`.
- Route handlers return JSON with conventional status codes (`200`, `201`, `400`, `401`, `404`, `500`).
- Pages call `notFound()` when a slug does not resolve.
- Failures are logged with `console.error` or `console.log` on the server. There is no centralized error boundary, logging service, or error reporting integration beyond the Next.js defaults.

## SEO

SEO is handled in code rather than by an SEO plugin:

- Root metadata in `app/layout.tsx` sets `metadataBase`, the title template, default description, Open Graph, Twitter, and robots.
- Individual pages export `metadata` or `generateMetadata` with canonical paths.
- JSON-LD is rendered inline from builders in `lib/seo/`.
- `/sitemap.xml` is a route handler that collects published content.
- `public/robots.txt` disallows admin, API, and auth paths.

See [SEO](./seo.md) for the full inventory.

## Known limitations

These are current behaviors to be aware of when changing the app:

- **Bookings are not stored.** Email delivery is the only output. If email fails, the booking is lost.
- **Cart is ephemeral.** A refresh clears it; there is no abandoned-cart tracking.
- **Editing a service replaces its sub-services and FAQs.** The update handler deletes existing sub-services and recreates them, which also cascades to reviews attached to those sub-services.
- **Unpublishing does not block direct access.** Detail lookups for services, location pages, blogs, and categories do not filter on their publish flag. Unpublished content is hidden from listings and the sitemap but still renders at its direct URL.
- **Location pages use a soft link.** `LocationPage.serviceSlug` is a string, not a foreign key. Renaming a service slug can orphan location pages.
- **Ratings are strings.** This keeps MongoDB flexible but pushes parsing to every consumer.
- **Domain and business details are hard-coded.** The production URL, phone number, email, address, and social links appear in `app/layout.tsx`, `public/robots.txt`, `app/sitemap.xml/route.ts`, and `lib/seo/*`.
- **Upload limit is 1 MB.** The comment in the upload route says 10 MB, but the enforced value is 1 MB.
- **No automated tests.** There is no test runner, test folder, or CI configuration in the repo.
- **No pagination on admin lists.** Tables load all records for a content type.

## Where to change what

| Task | Start here |
| --- | --- |
| Change global metadata or analytics | `app/layout.tsx` |
| Add a public page | `app/<route>/page.tsx` |
| Add an API endpoint | `app/api/<route>/route.ts` |
| Add a database model | `prisma/models/*.prisma`, then `npx prisma db push` and `npx prisma generate` |
| Add a query or mutation | `lib/action/` |
| Add an admin screen | `app/admin/<section>/` |
| Change SEO schema | `lib/seo/` |
| Change visual tokens or component styles | `app/globals.css`, `components/ui/`, [DESIGN.md](../DESIGN.md) |
| Change the admin auth guard | `proxy.ts`, `lib/auth.ts` |
