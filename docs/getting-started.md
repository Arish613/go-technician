# Getting started

This guide takes a fresh clone to a running local instance with an admin account and initial content.

## Prerequisites

| Requirement | Notes |
| --- | --- |
| Node.js 20.9+ | Next.js 16 requires it |
| npm | The repo has a `package-lock.json` |
| MongoDB | Atlas free tier is enough for development |
| Cloudinary account | Needed only for image uploads in the admin |
| Brevo account | Needed only for contact, complaint, and booking email |

## 1. Install dependencies

```bash
npm install
```

`postinstall` runs `prisma generate`, so the Prisma client is ready after install.

## 2. Configure environment variables

Create `.env` in the project root. You can copy the template:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Fill in the values:

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | MongoDB connection string. Atlas format: `mongodb+srv://<user>:<password>@<cluster>/<database>?retryWrites=true&w=majority`. URL-encode special characters in the password. |
| `NEXTAUTH_URL` | Yes | The origin users open. Use `http://localhost:3000` locally and the real domain in production. A mismatch causes sign-in callback problems. |
| `NEXTAUTH_SECRET` | Yes | Random signing secret. Generate one with `openssl rand -base64 32` or any 32+ byte random string. |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` | For uploads | Cloudinary cloud name. Safe to expose to the browser. |
| `CLOUDINARY_API_KEY` | For uploads | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | For uploads | Cloudinary API secret. Server only, never expose it. |
| `BREVO_API_KEY` | For email | Brevo API key with transactional email permission. |
| `SMTP_EMAIL` | For email | Sender address. It must be verified in Brevo or sends fail. |
| `RECEIVER_MAIL` | For email | Inbox that receives contact requests, complaints, and new bookings. |

Older env files may contain `NEXT_PUBLIC_UPLOAD_PRESET`, `BREVO_SMTP_KEY`, and `SMTP_LOGIN`. The current code does not read them. Uploads go through the signed server route in `app/api/upload/route.ts`, not an unsigned preset.

## 3. Set up the database

Prisma uses a multi-file schema: `prisma/schema.prisma` holds the datasource and shared `type`s, and `prisma/models/*.prisma` holds the models. `prisma.config.ts` points Prisma at the `prisma` directory.

MongoDB does not use SQL migrations. Push the schema instead:

```bash
npx prisma db push
```

Run `npx prisma generate` after changing a model. `db push` does not regenerate the client.

To inspect or edit documents, open Prisma Studio:

```bash
npx prisma studio
```

Relations use `@db.ObjectId` annotations, as required by the MongoDB connector. There is no migration history to maintain.

## 4. Create an admin user

```bash
npm run user:register
```

The script asks for a name, email, and password, hashes the password with bcrypt, and creates a `User` document. There is no public sign-up screen and no password reset flow in the UI. To add another account, run the script again; to change a password, update the user document or extend the script.

Sign in at [http://localhost:3000/auth/signin](http://localhost:3000/auth/signin). After login you are redirected to `/admin` (or to the `callbackUrl` you came from).

## 5. Start the app

```bash
npm run dev
```

Useful routes:

- `/` - marketing homepage
- `/service` - service catalog
- `/admin` - dashboard, requires sign-in
- `/auth/signin` - login
- `/sitemap.xml` - generated sitemap

## 6. Add initial content

The site is usable with an empty database but most public pages will be empty. Create content in this order so references resolve:

1. **Cities and localities** at `/admin/locations`, or with the scripts below.
2. **Services** at `/admin/service/add`. Add sub-services and optional per-city pricing, then publish.
3. **Location pages** at `/admin/location-pages/add` for city or locality landing pages. The slug is generated from the service slug and location.
4. **Second-hand categories** at `/admin/second-hand/category/add`, then **products** at `/admin/second-hand/product/add`.
5. **Blog posts** at `/admin/blog/add`.
6. **Reviews** at `/admin/review/add`, or let customers submit them from the site.

Scripts for bulk location data:

```bash
# Add many localities to one city (prompts for city slug and names)
npm run localities:add

# Create a page for every service and every active locality
npm run location-pages-localities:add

# Create city-level pages (service × active city)
npx tsx scripts/migrate-services-to-location-pages.ts
```

The two location-page scripts skip slugs that already exist. They do not overwrite content, so rerunning them is safe.

## 7. Verify the build

```bash
npm run lint
npm run build
```

There is no type-check script; `npx tsc --noEmit` works because `noEmit` is already set in `tsconfig.json`.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| `Environment variable not found: DATABASE_URL` | `.env` is missing or in the wrong directory. `prisma.config.ts` loads it from the repo root. |
| Prisma cannot reach the database | Check the connection string, the database user's permissions, and the Atlas IP allowlist. Add your current IP. |
| Prisma client is missing models or fields | Run `npx prisma generate` after pulling schema changes. Restart the dev server. |
| Sign-in succeeds but redirects back to login | `NEXTAUTH_URL` does not match the browser origin, or `NEXTAUTH_SECRET` is missing. Fix `.env` and restart. |
| Admin pages return 401 from API calls | The session cookie is missing or expired. Sign in again. |
| Images from Cloudinary fail to render | `res.cloudinary.com` is already allowed in `next.config.ts`; check that the stored URL is a full `https://res.cloudinary.com/...` URL. |
| Upload returns 400 | Only JPEG, PNG, and WebP are accepted, and the file must be 1 MB or smaller. |
| Email is not sent | `BREVO_API_KEY`, `SMTP_EMAIL`, and `RECEIVER_MAIL` must all be set, and the sender must be verified in Brevo. Errors are logged to the server console. |
| The Next.js agent block in `AGENTS.md` keeps reappearing | It is written by `next dev` itself. Commit it with your changes to keep the tree clean. |

## Next steps

- Read [Architecture](./architecture.md) to understand how data flows through the app.
- Read [Admin guide](./admin-guide.md) before handing the site to a content editor.
- Read [Development guide](./development.md) for conventions and common changes.
