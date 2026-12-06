# Development guide

## Local workflow

```bash
npm install
npx prisma db push
npm run user:register
npm run dev
```

Before opening a pull request or building:

```bash
npm run lint
npx tsc --noEmit
npm run build
```

There is no test suite, no Prettier config, and no CI workflow in the repository. `next dev` writes the Next.js agent block into `AGENTS.md`; commit it with your changes so the tree stays clean.

## Codebase conventions

### TypeScript

- Path alias: `@/*` maps to the repo root. Use `@/components/...`, `@/lib/...`, `@/types/...`.
- `strict` is **off** in `tsconfig.json`. Do not rely on the compiler to catch nulls; validate at boundaries.
- Prisma models are imported from `@prisma/client`. Hand-written shapes live in `types/`.
- Server actions are marked `"use server"` at the top of the file.
- Client components start with `"use client"`.

### Next.js

- The app uses the App Router only. There is no `pages/` directory.
- `params` and `searchParams` are promises in this Next.js version:

  ```tsx
  export default async function Page({
    params,
  }: {
    params: Promise<{ slug: string }>;
  }) {
    const { slug } = await params;
  }
  ```

- `proxy.ts` is the Next.js 16 replacement for `middleware.ts`. It protects `/admin/:path*` and always runs on Node.js.
- Pages should stay server components. Move only the interactive part into a client component.
- Use `notFound()` from `next/navigation` for missing records.
- Use `revalidatePath()` after mutations that affect a public page.

### Server actions

Actions live in `lib/action/`. Follow the existing shape:

```ts
"use server";

export async function getThing(id: string) {
  try {
    const thing = await prisma.thing.findUnique({ where: { id } });
    if (!thing) return { success: false, error: "Thing not found" };
    return { success: true, data: thing };
  } catch (error) {
    console.error("Error fetching thing:", error);
    return { success: false, error: "Failed to fetch thing" };
  }
}
```

- Check `getServerSession(authOptions)` at the start of any admin mutation.
- Return `{ success, data }` or `{ success, error }` so callers can branch without exceptions.
- When a mutation changes a public page, revalidate both the admin list and the public path.
- If an action deletes and recreates children, say so in the UI or avoid it where reviews can be attached.

### API route handlers

- Put handlers in `app/api/<resource>/route.ts`.
- Await dynamic params: `{ params }: { params: Promise<{ id: string }> }`.
- Check the session in every write handler.
- Convert empty relation strings to `null` before writing, as the existing product and service handlers do.
- Return `{ data }` for resources, `{ error }` for failures, with correct status codes.

### Prisma

- Use the singleton from `lib/prisma.ts`, never `new PrismaClient()` in app code. The scripts instantiate their own client because they run outside Next.js.
- Start Prisma queries with `const [a, b] = await Promise.all([...])` when they are independent; many pages already do this.
- Schema lives in multiple files. Add relations in both sides where Prisma requires it.
- After any schema change: `npx prisma db push` then `npx prisma generate`. Restart `next dev` if types do not refresh.

### Validation

- Forms use React Hook Form with `zodResolver`.
- Keep a Zod schema next to the form and derive the form type with `z.infer`.
- Server actions do not re-validate with Zod. If a value is security-sensitive, validate it on the server too.

### UI

- Components come from shadcn/ui. `components.json` uses the `radix-nova` style, zinc base color, and Lucide icons.
- Tailwind CSS v4 is configured through `@import "tailwindcss"` in `app/globals.css` and `@tailwindcss/postcss`. There is no `tailwind.config.ts`.
- Use `cn()` from `lib/utils.ts` for conditional classes.
- Follow [DESIGN.md](../DESIGN.md): surface layering instead of borders, no pure black text, gradient primary buttons, ambient shadows.
- Icons come from `lucide-react`.
- To add a shadcn component, use the CLI (`npx shadcn@latest add <component>`) so the style and aliases stay consistent.

## Common tasks

### Add a public page

1. Create `app/<route>/page.tsx`.
2. Export `metadata` or `generateMetadata` with a title and canonical.
3. Fetch data through `lib/action/` rather than calling Prisma directly if a helper already exists.
4. Add the route to the sitemap if it belongs there.
5. Add it to navigation only if it is a primary destination.

### Add an API endpoint

1. Create `app/api/<resource>/route.ts`.
2. Export the HTTP methods you need.
3. Add session checks to writes.
4. Follow the response shapes in [API reference](./api-reference.md).
5. If the endpoint backs an admin screen, call `revalidatePath` for affected public pages.

### Add a database model

1. Add the model to `prisma/models/`.
2. Add relations on the other side.
3. Run `npx prisma db push`.
4. Run `npx prisma generate`.
5. Add a TypeScript type in `types/` if the UI needs a hand-written shape.
6. Add queries or actions in `lib/action/`.
7. Add the admin screen and form.
8. Update [Data model](./data-model.md).

### Add a field to a service end to end

1. Add the field to `prisma/models/service.prisma`.
2. Push and generate.
3. Add it to the Zod schema and default values in `components/service/Form.tsx`.
4. Add the input to the form.
5. Include it in `POST /api/service` and `PUT /api/service/[slug]`.
6. Include it in the select in `getServiceBySlug` if public pages need it.
7. Render it on the service page or in `LocationPageContent`.
8. Check the admin create and update flows.

This flow applies to other entities too: schema, types, form, API or action, public render.

### Add structured data

1. Add a builder in `lib/seo/` or extend an existing one.
2. Render it in the page with:

   ```tsx
   <script
     type="application/ld+json"
     dangerouslySetInnerHTML={{ __html: JSON.stringify(schema) }}
   />
   ```

3. Validate the output with Google's Rich Results Test or Schema.org validator.
4. Update [SEO](./seo.md).

### Change email templates

Email HTML is inline in `lib/action/send-email.ts`. There are three functions:

- `sendEmailForComplaint`
- `sendContactFormEmail`
- `sendBookingEmail` (admin and customer variants)

All three read `BREVO_API_KEY`, `SMTP_EMAIL`, and `RECEIVER_MAIL`. Keep the HTML table-based and inline-styled; email clients do not support external CSS reliably.

### Change authentication

- Provider config: `lib/auth.ts`
- Sign-in page: `app/auth/signin/page.tsx`
- Protected paths: `proxy.ts`
- Session augmentation: `types/next-auth.d.ts`

If you add role-based access, extend the token and session in the callbacks and add the check to the proxy, the API handlers, and the server actions. Do not rely on hiding UI alone.

## Database workflow

- Use a separate MongoDB database for development.
- `npx prisma db push` applies the schema. It can drop or alter collections, so read the output before confirming against anything important.
- There are no migrations to review. If you need reversible changes, export the affected collections before pushing.
- Seed scripts are idempotent for location pages (they skip existing slugs) but not necessarily for other data.
- Production changes should be applied during a window when writes are paused.

## Debugging

| Problem | Where to look |
| --- | --- |
| Server action fails silently in a client form | The action catches errors and returns `{ success: false }`; log or surface `result.error` in the form |
| Page shows stale data | Check the `unstable_cache` window (60s for services) and whether the mutation calls `revalidatePath` |
| 401 on admin API calls | Session missing or expired; sign in again |
| 404 on a location page | Check that the `LocationPage.slug` exists and its `serviceSlug` still resolves to a service |
| 404 on a second-hand category | Check that the `Category.slug` exists and does not collide with a static route |
| Page is missing from listings or the sitemap | Check the publish, visible, or availability flag; direct URLs still render |
| Prisma type errors after a pull | Run `npx prisma generate` and restart the dev server |
| Emails not arriving | Server console logs the Brevo error; verify the sender and API key |

## Security notes

- All admin routes are protected by `proxy.ts`, and most write handlers check the session again.
- `deleteLocationPage` and `togglePublishLocationPage` do not check the session. Add checks before calling them from anywhere other than the protected admin UI.
- Public review creation is intentional. There is no rate limit, CAPTCHA, or moderation queue; treat submissions as untrusted.
- Uploads are restricted by MIME type and size on the server, but the file extension is not inspected. Cloudinary handles the final storage.
- No secrets are exposed to the client except `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`.
- The app has no CSRF-specific code beyond NextAuth and Next.js server action protections.
- Analytics scripts load without a consent gate. Add one if the site needs consent compliance.

## Known gaps

- No tests or CI.
- No pagination or server-side search in admin tables.
- No order or booking records.
- No image cleanup when a document is deleted; Cloudinary assets remain.
- No audit log for admin changes.
- No rate limiting on public forms or booking.
- No centralized error reporting.
- Domain and business information are hard-coded in several files.
- `Blog.canonicalUrl` is stored but unused.
- Page titles can double the brand suffix because the root layout adds `| Gotechnicians`.

## Pull request checklist

- [ ] `npm run lint` passes.
- [ ] `npx tsc --noEmit` passes.
- [ ] `npm run build` succeeds.
- [ ] Schema changes include `db push` and `prisma generate` instructions.
- [ ] New public pages have metadata and a canonical.
- [ ] Admin mutations check the session and revalidate affected paths.
- [ ] New env vars are added to `.env.example` and the README.
- [ ] Documentation is updated when behavior, routes, or models change.
