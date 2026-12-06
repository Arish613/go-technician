# Admin guide

This guide is for the people who run the site: adding services, publishing location pages, managing second-hand stock, writing blogs, and moderating reviews.

## Sign in

1. Open `/auth/signin`.
2. Enter the email and password of an admin account.
3. You land on `/admin`.

There is no self-service sign-up or password reset. Ask a developer to create an account with `npm run user:register` or to reset the password in the database.

Sessions are cookie-based. Signing out or clearing cookies ends the session.

## The dashboard

`/admin` shows an overview across five tabs:

- **Blogs:** total posts, published posts, drafts, and FAQ count; six-month publishing trend; recent posts.
- **Services:** total services, published services, sub-service count, review count; recent services.
- **Reviews:** total reviews, service and product review counts, average rating; recent reviews.
- **Products:** total products, available products, category count, average price; recent products.
- **Location Pages:** total pages, published pages, city-level pages, city count; recent pages.

The dashboard also has shortcuts to each section and to the "Add" screens.

## How content fits together

```text
City
 └─ Locality
Service
 ├─ Sub-service        ← what the customer actually adds to the cart
 │   └─ City pricing   ← optional price override per city
 └─ Location page      ← SEO page for a service in a city or locality

Second-hand category
 └─ Product             ← listing shown in the category

Blog                    ← article with optional FAQs
Review                  ← attached to a service, sub-service, product, or category
```

A **service** is a page and a grouping. A **sub-service** is a bookable item with a price and duration. A **location page** reuses a service's sub-services but has its own title, copy, FAQs, and URL.

## Recommended setup order

1. Cities and localities.
2. Services with sub-services and optional city pricing.
3. Location pages.
4. Second-hand categories, then products.
5. Blog posts.
6. Reviews, if you want to seed some.

Following that order means every dropdown has something to select.

## Cities and localities

Open `/admin/locations`.

- **Add city:** enter a name and slug (for example `Mumbai`, `mumbai`), leave active, and save.
- **Add locality:** choose the city, enter the locality name and slug, and save. Slugs must be unique across all cities.
- **Deactivate** instead of deleting when a location is temporarily unavailable.
- **Delete** only when you are sure. Deleting a city cascades to its localities and city price overrides. Products and services linked to that city lose the link.

The bulk scripts are an alternative for large lists:

```bash
npm run localities:add
```

## Services

### Create a service

Open `/admin/service/add`.

| Field | What to enter |
| --- | --- |
| Name | Customer-facing service name, e.g. `AC Repair Service` |
| Slug | URL segment, e.g. `ac-repair-service`. Must be unique. Avoid changing it after publishing. |
| Description | Short summary used on cards and as the meta description |
| Meta title | Optional SEO title override |
| Image | Upload a square or landscape image, max 1 MB |
| Content | Rich text body for the service page |
| Location | Optional free-text location label |
| City / Locality | Optional location scoping |
| Type | Tags used to group sub-services, e.g. `Split AC`, `Window AC` |
| Why choose us | Icon, title, and description rows |
| Benefits | Short bullet points |
| FAQs | Question and answer pairs |
| Publish service | Off by default. Turn on when the page is ready. |

### Add sub-services

Each sub-service has:

- Name and description
- Price in rupees and an optional discounted price
- Type (must match one of the service's type tags if you use types)
- Image
- What's included and what's excluded
- Duration text, e.g. `45 mins`
- Popular and active toggles
- Optional per-city price overrides

Inactive sub-services are hidden from the public page and cannot be booked. A city override replaces the base price for customers browsing that city.

### Important: editing a service replaces its sub-services

Saving an existing service sends the whole form. The server deletes all existing sub-services and FAQs, then creates the submitted list again.

Consequences:

- Sub-service ids change on every save.
- Reviews attached to those sub-services are deleted by cascade.
- Any external link that points at a sub-service id stops working.

If a sub-service already has reviews, avoid routine full saves of the parent service, or accept that those reviews will be lost. Add new sub-services in one pass, then leave the service alone.

### Publish or unpublish

Use the publish toggle in the form or the switch in the service list. Unpublished services disappear from `/service` and the sitemap, but the page stays reachable at its direct URL. Publishing is a listing control, not an access control.

The same applies to location pages, blogs, and second-hand categories: unpublishing hides them from listings and the sitemap, but does not block direct visits. Draft content is only truly private while nobody knows the URL.

### Delete a service

Deleting a service cascades to its sub-services, FAQs, and reviews. Location pages are not deleted because they link by slug, not by id; they become orphaned and stop finding a parent service. Delete or update those location pages separately.

## Location pages

Open `/admin/location-pages/add`.

| Field | What to enter |
| --- | --- |
| Service | The parent service |
| City | The city slug |
| Locality | Optional. Choose a locality for a neighborhood page, or "none" for a city-level page |
| Title | H1 and breadcrumb label, e.g. `AC Repair Service in Andheri` |
| Meta title | Optional; falls back to `<title> \| Gotechnicians` |
| Description | Meta description and intro copy |
| Content | Rich text body for this location |
| FAQs | Location-specific questions |
| Publish page | Off by default |

The slug is generated as `<service-slug>-in-<locality-or-city-slug>` and is shown read-only in the form. The page is served at `/service/<generated-slug>`.

Write location-specific copy. Duplicating the parent service text across dozens of pages creates thin, near-duplicate pages.

Bulk generation:

```bash
# One page per service × active locality
npm run location-pages-localities:add

# One page per service × active city
npx tsx scripts/migrate-services-to-location-pages.ts
```

Both scripts skip existing slugs, so they never overwrite edited content.

## Second-hand categories

Open `/admin/second-hand/category/add`.

| Field | What to enter |
| --- | --- |
| Name | Category name, e.g. `Buy Second Hand Air Conditioner` |
| Slug | Root-level URL, e.g. `buy-second-hand-air-conditioner` |
| Meta title / description | Optional SEO overrides |
| Image | Category hero image |
| Content | Rich text body |
| Why choose us | Icon, title, and description rows |
| FAQs | Question and answer pairs |
| Visible | Starts on in the create form. Turn it off to keep the category hidden. |

Avoid slugs that match existing static routes (`service`, `blog`, `about`, `contact`, `review`, legal page names). Static routes take precedence, so the category would be unreachable.

Deleting a category deletes its products, FAQs, and reviews.

## Products

Open `/admin/second-hand/product/add`.

| Field | What to enter |
| --- | --- |
| Name | Product name |
| Category | Parent category |
| Condition | Free text, e.g. `Used - Like New`. For ACs, include tonnage if you want the card to show it. |
| Specifications | Short spec summary |
| Price / Discount price | In rupees. Discount must be lower than price to show as a discount. |
| Available | Starts on in the create form. Customers can add only available products to the cart. |
| Image | Product photo |
| City / Locality | Optional location |
| Brand | Brand name |
| Label | Badge text, e.g. `Best Seller` |
| Star rating | Optional energy rating shown on AC listings |
| Description | Long description |
| What's included / Additional info | Detail lists |
| Order | Manual sort value; lower values appear first |

The product list supports drag-to-reorder, which saves new `order` values in bulk.

There is no dedicated product detail page. Customers view details in a dialog on the category page.

## Reviews

Open `/admin/review`.

- **Add review:** choose a service, an optional sub-service, or a category; enter a rating from 1 to 5, reviewer name, comment, and an optional image URL.
- **Edit review:** update the same fields.
- **Delete review:** removes it from the public page immediately after revalidation.

The admin form does not target products. Product reviews are submitted by customers from the product dialog and can be deleted from the review list like any other review.

Ratings are stored as text. The admin list and public pages parse them to numbers for averages.

## Blog

Open `/admin/blog/add`.

| Field | What to enter |
| --- | --- |
| H1 | Article heading |
| Title | Optional alternate title |
| Meta title / description | Required for SEO |
| Slug | URL segment under `/blog/` |
| Image / caption | Hero image and optional caption |
| Content | Rich text body |
| Author name | Display author |
| Summary | Short excerpt used in cards and sidebars |
| Schema | Optional raw JSON-LD. It is injected into the article page without validation. |
| Canonical URL | Stored, but the page currently always canonicalizes to `/blog/<slug>` |
| Published | Off by default |
| FAQs | Question and answer pairs |

Blog FAQs are replaced whenever you save with a FAQ list.

## Images

- Upload through the image field in any form.
- Accepted formats: JPEG, PNG, WebP.
- Maximum size: 1 MB.
- Files are stored in Cloudinary under `go-techician/`.
- Use landscape images for heroes and roughly square images for cards.

If an upload fails, check the format and size first. If larger files are required, the limit is enforced in `app/api/upload/route.ts`.

## Bookings and taxes

There is no orders or bookings screen. A booking submits the cart, contact details, address, and time slot to the server, which emails:

- The team inbox (`RECEIVER_MAIL`) with the full booking.
- The customer, when they entered an email address.

The cart adds 18% taxes and fees to the subtotal. If email delivery fails, the booking is not stored anywhere, so keep an eye on the team inbox and the server logs during launch.

## Publishing checklist

Before telling customers a page is live:

- The publish/visible/available flag is on.
- The slug is final and lowercase.
- The image loads and has a sensible crop.
- Prices and discounts are correct.
- The description reads well as both page copy and a search result.
- FAQs are filled where they help.
- The page appears on the public site in an incognito window.
- For location pages, the parent service is published.
- For products, the parent category is visible.

## Common mistakes

| Mistake | Result |
| --- | --- |
| Editing a published service to tweak copy | Sub-services are recreated and their reviews are deleted |
| Reusing a slug | Save fails with a uniqueness error |
| Category slug equal to a static route | Category page is unreachable |
| Forgetting the visible toggle | Page is missing from listings and the sitemap but still works at its direct URL |
| Uploading a 3 MB photo | Upload is rejected; resize below 1 MB |
| Changing a service slug | Existing location pages still point at the old slug and show no parent service |
| Deleting a category to hide it | Products and reviews are deleted too; use the visible toggle instead |
