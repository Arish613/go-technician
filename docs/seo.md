# SEO

SEO is implemented in code. There is no CMS plugin, no redirects table, and no runtime SEO dashboard.

## URL strategy

| Content | URL | Source |
| --- | --- | --- |
| Home | `/` | `app/page.tsx` |
| Service listing | `/service` | `app/service/page.tsx` |
| Service detail | `/service/<service-slug>` | `app/service/[service]/page.tsx` |
| Location landing page | `/service/<service-slug>-in-<locality-or-city-slug>` | Same route, resolved through `LocationPage` |
| Service reviews | `/service/<service-slug>/reviews` | `app/service/[service]/reviews/page.tsx` |
| Second-hand category | `/<category-slug>` | `app/(second-hand)/[slug]/page.tsx` |
| Product reviews | `/<category-slug>/<product-id>/reviews` | `app/(second-hand)/[slug]/[productId]/reviews/page.tsx` |
| Blog article | `/blog/<slug>` | `app/blog/[slug]/page.tsx` |

Slugs are lowercase and hyphenated. The location page slug is generated in the admin form as `<serviceSlug>-in-<urlSlug>`, where `urlSlug` is the locality slug when one is selected, otherwise the city slug.

Avoid second-hand category slugs that collide with static routes such as `service`, `blog`, `about`, `contact`, or `review`, because static routes win over the root-level `[slug]` route.

## Metadata

### Global defaults

`app/layout.tsx` sets:

- `metadataBase`: `https://www.gotechnicians.com/`
- Title default: `Gotechnicians | Trusted Home & Office Services`
- Title template: `%s | Gotechnicians`
- Default description, keywords, authors, and creator
- Open Graph website metadata with `/logo.png`
- Twitter `summary_large_image`
- `robots: { index: true, follow: true }`
- Canonical `./` for the root

### Page metadata

| Page | Title source | Canonical |
| --- | --- | --- |
| `/` | Root default | Root `./` |
| `/about` | `About Us \| Gotechnicians` | Absolute production URL |
| `/contact` | `Contact Us \| Gotechnicians` | Absolute production URL |
| `/raise-a-complaint` | `Raise a Complaint \| Gotechnicians` | Absolute production URL |
| `/blog` | `Blog \| Gotechnicians` | `/blog` |
| `/blog/[slug]` | `metaTitle` or `h1` | `/blog/<slug>` |
| `/service/[service]` | Service `metaTitle` or `<name> \| Professional Services`; location `metaTitle` or `<title> \| Gotechnicians` | `/service/<slug>` |
| `/service/[service]/reviews` | `<name> Reviews \| Customer Feedback & Ratings` | `/service/<slug>/reviews` |
| `/[slug]` (second-hand) | Category `metaTitle` or `Buy Second Hand <name> in Mumbai \| Gotechnicians` | `/<slug>` |
| `/<slug>/<productId>/reviews` | `<product> Reviews \| Customer Feedback & Ratings` | `/<slug>/<id>/reviews` |
| Legal pages | Page title with `\| Gotechnicians` | Absolute production URL for each page |

Open Graph tags are set on the root, blog articles, service pages, service review pages, second-hand categories, and product review pages. Twitter cards are set on the root and blog articles only. Static pages set title, description, and canonical, and inherit the rest from the root layout.

### Title template watch-out

The root layout applies `%s | Gotechnicians` to every child title. Several pages already include the brand in their own title:

- `About Us | Gotechnicians`
- `Contact Us | Gotechnicians`
- `Raise a Complaint | Gotechnicians`
- `Blog | Gotechnicians`
- `Buy Second Hand ... | Gotechnicians` (category fallback)

Those render with a doubled suffix, for example `About Us | Gotechnicians | Gotechnicians`. Service pages use `| Professional Services`, so they render as `AC Repair Service | Professional Services | Gotechnicians`. If you want clean titles, either remove the brand from page-level titles or change the layout template to `%s`.

## Canonical URLs

- Relative canonicals are resolved against `metadataBase`.
- Dynamic pages set a canonical from the resolved slug.
- Some static pages use the full production URL. Both forms work as long as `metadataBase` stays accurate.
- `Blog.canonicalUrl` exists in the schema and the admin form, but `generateMetadata` does not use it. The canonical is always `/blog/<slug>`.

## Structured data

All JSON-LD is rendered inline with `<script type="application/ld+json">`.

| Schema | Where | Source |
| --- | --- | --- |
| `Organization` + `LocalBusiness` graph | Every page, from the root layout | `lib/seo/organization.ts` |
| `FAQPage` | Homepage | `lib/seo/faq.ts` with `homepageFaqs` from `components/homepage/FAQ.tsx` |
| `Service` | Regular service pages | `lib/seo/service.ts` |
| `FAQPage` | Regular service pages with FAQs | `lib/seo/faq.ts` |
| `BreadcrumbList` | Service listing, regular service pages, location pages, second-hand categories, product review pages | `lib/seo/breadcrumb.ts` |
| Custom JSON-LD | Blog articles | Raw `Blog.schema` field, injected as-is |

Location pages return before the service schema block, so they carry only the breadcrumb schema, even when their parent service has a `Service` and FAQ schema.

Not currently present:

- `Service` and FAQ schema on location pages
- `Article` or `BlogPosting` on blog pages
- `Product`, `Offer`, or `AggregateRating` on second-hand products
- `Review` schema on review pages
- `WebSite` or `SearchAction` schema
- `ItemList` on listings

The organization data is hard-coded: name, phone (`+91-7977661546`), email, Thane address, geo coordinates, opening hours, social profiles, and service areas. Update `lib/seo/organization.ts` and `lib/seo/service.ts` together when business details change.

## Sitemap

`app/sitemap.xml/route.ts` builds the XML on each request.

Included:

- Static routes: `/`, `/about`, `/contact`, `/service`, `/raise-a-complaint`, `/disclaimer`, `/terms-and-conditions`, `/blog`
- Published blogs
- Published services
- Published city-level location pages
- Visible second-hand categories

Not included:

- Locality-level location pages (only pages with no locality are exported)
- Product review pages
- `/review`
- `/privacy-policy`
- `/refund-policy`
- `/auth/*`

Static entries use a hard-coded `lastmod` of `2026-02-07`. Dynamic entries use `updatedAt` or `createdAt`.

## robots.txt

`public/robots.txt`:

```text
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/
Disallow: /auth/
Sitemap: https://www.gotechnicians.com/sitemap.xml
```

The sitemap URL is absolute and points at production. If you deploy to another domain, update this file.

## Images

- Cloudinary is allowed as a remote image host in `next.config.ts`.
- AVIF and WebP are enabled as output formats.
- Uploads are limited to JPEG, PNG, and WebP, 1 MB maximum.
- Most images use `next/image` with explicit dimensions or `fill`. The service card and product card set `alt` from the content name.
- The Open Graph image defaults to `/logo.png` at 1200×630. The file is a logo, not a purpose-built social card.

## Analytics and tracking

Loaded in `app/layout.tsx`:

- Google Analytics `G-JQHYVKDNZM`
- Google Tag Manager `GTM-TNWT72QM`
- Google Ads `AW-17908761237`
- Meta Pixel `1059547833318973`

The IDs are hard-coded. There is no consent banner, so analytics loads unconditionally.

## Content checklist

### New service

1. Use a unique, descriptive slug.
2. Fill `metaTitle` if the service name alone is too short.
3. Write a description that works as both a card summary and a meta description.
4. Fill content, benefits, why-choose-us items, and FAQs.
5. Add active sub-services with prices.
6. Publish the service.
7. Add location pages for the cities and localities you serve.

### New location page

1. Pick the parent service, city, and optional locality.
2. Verify the generated slug uses the intended locality or city slug.
3. Write a unique title, description, and content. Avoid duplicating the parent service text.
4. Add location-specific FAQs.
5. Publish.
6. Confirm the page appears in `/sitemap.xml` (city-level pages only).

### New blog post

1. Fill H1, meta title, meta description, slug, and image.
2. Write content in the rich text editor.
3. Add FAQs.
4. Optionally paste a JSON-LD schema. It is injected without validation, so make sure it is valid JSON and the intended type.
5. Publish.
6. Check the canonical with `?` parameters absent and the OG image set.

### New second-hand category

1. Use a unique slug that does not collide with a static route.
2. Fill meta title, meta description, image, content, why-choose-us items, and FAQs.
3. Set `isVisible` when ready.
4. Add products and set `isAvailable` on each.

## Hard-coded production values

Search for `gotechnicians.com` before changing domains. It appears in:

- `app/layout.tsx`
- `app/sitemap.xml/route.ts`
- `public/robots.txt`
- `lib/seo/organization.ts`
- `lib/seo/service.ts`
- `lib/seo/breadcrumb.ts`
- Several page-level canonical URLs

Business details (phone, email, address, social links, service areas) are repeated in `lib/seo/organization.ts` and `lib/seo/service.ts`, and some contact details are also in page components.
