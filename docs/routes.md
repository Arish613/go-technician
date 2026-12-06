# Routes

The App Router maps folders to URLs. Route groups in parentheses do not appear in the URL.

## Public routes

| URL | File | Rendering | Notes |
| --- | --- | --- | --- |
| `/` | `app/page.tsx` | Server | Homepage sections and FAQ JSON-LD |
| `/about` | `app/about/page.tsx` | Server | Static marketing page |
| `/contact` | `app/contact/page.tsx` | Server + client form | Contact form sends email through Brevo |
| `/review` | `app/review/page.tsx` | Client | Public service review form |
| `/raise-a-complaint` | `app/raise-a-complaint/page.tsx` | Server + client form | Complaint form sends email through Brevo |
| `/privacy-policy` | `app/privacy-policy/page.tsx` | Server | Static legal page |
| `/terms-and-conditions` | `app/terms-and-conditions/page.tsx` | Server | Static legal page |
| `/refund-policy` | `app/refund-policy/page.tsx` | Server | Static legal page |
| `/disclaimer` | `app/disclaimer/page.tsx` | Server | Static legal page |
| `/service` | `app/service/page.tsx` | Server | Published service listing |
| `/service/[service]` | `app/service/[service]/page.tsx` | Server | Service page **or** location page |
| `/service/[service]/reviews` | `app/service/[service]/reviews/page.tsx` | Server | Service review list and form |
| `/blog` | `app/blog/page.tsx` | Server | Published blog list |
| `/blog/[slug]` | `app/blog/[slug]/page.tsx` | Server | Blog article |
| `/[slug]` | `app/(second-hand)/[slug]/page.tsx` | Server + client catalog | Second-hand category page |
| `/[slug]/[productId]/reviews` | `app/(second-hand)/[slug]/[productId]/reviews/page.tsx` | Server | Product review list and form |
| `/auth/signin` | `app/auth/signin/page.tsx` | Client | NextAuth credentials sign-in |
| `/sitemap.xml` | `app/sitemap.xml/route.ts` | Route handler | XML sitemap |
| `/robots.txt` | `public/robots.txt` | Static | Crawl rules |

### `/service` query parameters

| Param | Effect |
| --- | --- |
| `location` | Filters services by the `Services.location` string |
| `search` | Filters the returned list by service name or description |

Example: `/service?location=Mumbai&search=ac`.

## How `/service/[service]` resolves

This one route serves two content types:

1. **Location pages.** If the slug contains `-in-`, the page looks up a `LocationPage` by slug. When found, it renders `LocationPageContent` with the parent service, reviews, related locations, city pricing context, and recent blogs.
2. **Regular services.** If the slug is not a location page, or no location page matches, the page loads a service by slug and renders the standard service page. The lookup does not filter on `isPublished`, so an unpublished service stays reachable at its direct URL; only listings and the sitemap hide it.

The location page is reachable only at `/service/<slug>`, not at a city-prefixed URL. For example, the location page with slug `ac-repair-service-in-andheri` is served at `/service/ac-repair-service-in-andheri`.

The service lookup is cached for 60 seconds with the tag `service`.

## Slug conventions

| Entity | Format | Example |
| --- | --- | --- |
| Service | Lowercase words separated by hyphens | `ac-repair-service` |
| City | Lowercase city name | `mumbai` |
| Locality | Locality name, usually with the city appended by the bulk scripts | `andheri-mumbai` |
| Location page | `<serviceSlug>-in-<localitySlug or citySlug>` | `ac-repair-service-in-andheri-mumbai` |
| Second-hand category | Lowercase category name | `buy-second-hand-air-conditioner` |
| Blog | Lowercase article slug | `how-to-service-your-ac` |

Slugs are unique at the database level for `Services`, `LocationPage`, `Category`, `Blog`, `City`, and `Locality`. `Locality.slug` is globally unique, not unique per city.

### Route precedence

`app/(second-hand)/[slug]` is a root-level dynamic route. Static routes such as `/service`, `/blog`, `/about`, `/contact`, `/review`, and the legal pages take precedence over it. A second-hand category whose slug matches a static route would be unreachable at the root, so avoid category slugs like `service` or `blog`.

## Reviews routes

| URL | What it shows |
| --- | --- |
| `/service/<service-slug>/reviews` | All reviews for a service, rating summary, and a review form |
| `/<category-slug>/<product-id>/reviews` | Reviews for one product |

The product review page validates that the category slug in the URL matches the product's actual category. A mismatched pair returns a 404.

There is no dedicated product detail page. Products open in a dialog on the category page, and the review link points to the reviews route.

## Admin routes

All `/admin/*` routes require a valid session, enforced by `proxy.ts`.

| URL | Screen |
| --- | --- |
| `/admin` | Analytics dashboard across blogs, services, reviews, products, and location pages |
| `/admin/blog` | Blog list |
| `/admin/blog/add` | Create a blog |
| `/admin/blog/update/[slug]` | Edit a blog |
| `/admin/service` | Service list |
| `/admin/service/add` | Create a service with sub-services and FAQs |
| `/admin/service/update/[slug]` | Edit a service |
| `/admin/second-hand` | Second-hand section overview |
| `/admin/second-hand/category` | Category list |
| `/admin/second-hand/category/add` | Create a category |
| `/admin/second-hand/category/update/[slug]` | Edit a category |
| `/admin/second-hand/product` | Product list |
| `/admin/second-hand/product/add` | Create a product |
| `/admin/second-hand/product/update/[id]` | Edit a product |
| `/admin/review` | Review list |
| `/admin/review/add` | Create a review |
| `/admin/review/update/[id]` | Edit a review |
| `/admin/location-pages` | Location page list |
| `/admin/location-pages/add` | Create a location page |
| `/admin/location-pages/update/[id]` | Edit a location page |
| `/admin/locations` | Cities and localities management |

Admin list screens are client components that call the JSON API. Blog and review forms use server actions directly.

## Sitemap and robots

- `/sitemap.xml` is generated on request. It includes static marketing routes, published blogs, published services, published city-level location pages, and visible second-hand categories.
- It does **not** include locality-level location pages, product review pages, `/review`, `/auth/*`, or the privacy and refund policy pages.
- `public/robots.txt` allows everything except `/admin/`, `/api/`, and `/auth/`, and points to the production sitemap URL.

## API

All JSON endpoints live under `app/api/`. See [API reference](./api-reference.md) for methods, auth requirements, and payloads.
