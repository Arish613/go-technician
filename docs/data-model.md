# Data model

The schema lives in `prisma/schema.prisma` (datasource, generator, and shared composite types) and `prisma/models/*.prisma`:

| File | Models |
| --- | --- |
| `prisma/models/user.prisma` | `User` |
| `prisma/models/service.prisma` | `Services`, `SubService`, `SubServicePricing`, `LocationPage`, `LocationPageFaq` |
| `prisma/models/product.prisma` | `Category`, `Product` |
| `prisma/models/location.prisma` | `City`, `Locality` |
| `prisma/models/blog.prisma` | `Blog` |

`prisma/schema.prisma` also defines `Review`, `Faq`, and the `WhyChooseUsItem` composite type.

## MongoDB conventions

- The provider is MongoDB. There are no SQL migrations; use `npx prisma db push`.
- Every model uses `String @id @default(auto()) @map("_id") @db.ObjectId`.
- Relation fields that point at document ids use `@db.ObjectId`.
- Ids are strings in TypeScript, not `ObjectId` instances.
- Prisma generates the client into `node_modules/@prisma/client`; run `npx prisma generate` after model changes.
- MongoDB has no native enums here. Status-like fields are booleans or plain strings.

## Relationship map

```text
City 1 ─── * Locality
City 1 ─── * Product            (optional cityId)
City 1 ─── * Services           (optional cityId)
Locality 1 ─ * Product          (optional localityId)
Locality 1 ─ * Services         (optional localityId)

Services 1 ─── * SubService
SubService 1 ── * SubServicePricing * ── 1 City

Services 1 ─── * Faq
Services 1 ─── * Review
Services 1 ─── * LocationPage        (soft link via serviceSlug string)

Category 1 ─── * Product
Category 1 ─── * Faq
Category 1 ─── * Review

Product 1 ───── * Review
SubService 1 ── * Review

Blog 1 ──────── * Faq

LocationPage 1 ─ * LocationPageFaq
```

`Review` is polymorphic in practice: it has optional foreign keys to a service, sub-service, product, and category. Most reviews target one place, but the schema does not enforce exclusivity, and the admin form can set a service and one of its sub-services together.

## Models

### User

Admin accounts only.

| Field | Type | Notes |
| --- | --- | --- |
| `id` | String | ObjectId |
| `name` | String? | Display name |
| `email` | String | Unique, used as the login |
| `password` | String | bcrypt hash |
| `emailVerified` | DateTime? | Present but unused by the credentials flow |
| `image` | String? | Unused |
| `createdAt`, `updatedAt` | DateTime | Timestamps |

### City and Locality

| Model | Key fields | Notes |
| --- | --- | --- |
| `City` | `name`, `slug` (unique), `isActive` | `isActive` defaults to true. Cities group localities, products, services, and price overrides. |
| `Locality` | `name`, `slug` (unique), `cityId`, `isActive` | Deleting a city cascades to its localities. Locality slugs are globally unique, not unique per city. |

`Locality.cityId` is a required relation with `onDelete: Cascade`.

### Services

A top-level service such as "AC Repair Service".

| Field | Type | Notes |
| --- | --- | --- |
| `name` | String | Display name |
| `description` | String | Short summary used in cards and metadata |
| `metaTitle` | String? | Optional SEO title |
| `slug` | String | Unique; used in `/service/<slug>` |
| `imageUrl` | String? | Cloudinary URL |
| `content` | String | Rich HTML body |
| `location` | String? | Legacy free-text location label |
| `type` | String[] | Used to group sub-services (for example `Split AC`, `Window AC`) |
| `isPublished` | Boolean | Defaults to false |
| `whyChooseUs` | `WhyChooseUsItem[]` | Embedded composite list |
| `benefits` | String[] | Bullet list |
| `cityId`, `localityId` | String? | Optional location scoping |
| `createdAt`, `updatedAt` | DateTime | Timestamps |

Relations: `faqs`, `subServices`, `reviews`.

### SubService

A bookable line item under a service.

| Field | Type | Notes |
| --- | --- | --- |
| `name`, `description` | String | Display copy |
| `price` | Int | Base price in rupees |
| `discountedPrice` | Int? | Optional sale price |
| `type` | String? | Matches one of the parent service's `type` values, or null |
| `imageUrl` | String? | Cloudinary URL |
| `whatIncluded`, `whatExcluded` | String[] | Detail dialog contents |
| `duration` | String? | Free text, e.g. `45 mins` |
| `isPopular` | Boolean | Defaults false; used for ordering and badges |
| `isActive` | Boolean | Defaults true; inactive sub-services are hidden |
| `order` | Int? | Reserved for manual ordering |
| `serviceId` | String | Required parent relation, cascades on delete |

Relations: `reviews`, `pricings`.

### SubServicePricing

A city-specific override for a sub-service.

| Field | Type | Notes |
| --- | --- | --- |
| `subServiceId`, `cityId` | String | Required relations; both cascade on delete |
| `price` | Int | City price |
| `discountedPrice` | Int? | City sale price |

There is a unique constraint on `[subServiceId, cityId]`. The UI uses the city price when a row exists and falls back to the sub-service base price otherwise:

```ts
const cityPricing = cityId
  ? subService.pricings?.find((p) => p.cityId === cityId)
  : null;

const effectivePrice = cityPricing?.price ?? subService.price;
const effectiveDiscountedPrice =
  cityPricing?.discountedPrice ?? subService.discountedPrice;
```

Note that the discounted price falls back independently. A city row can override the base price while still using the base discounted price.

### LocationPage

An SEO landing page for a service in a city or locality.

| Field | Type | Notes |
| --- | --- | --- |
| `slug` | String | Unique; format `<serviceSlug>-in-<location or locality slug>` |
| `serviceSlug` | String | Soft link to `Services.slug`; not a foreign key |
| `location` | String | City slug, e.g. `mumbai` |
| `locality` | String? | Locality slug, or null for city-level pages |
| `title` | String | H1 and breadcrumb label |
| `metaTitle` | String? | Optional SEO title override |
| `description` | String | Meta description and intro copy |
| `content` | String | Rich HTML body |
| `isPublished` | Boolean | Defaults to false |
| `createdAt`, `updatedAt` | DateTime | Timestamps |

Relations: `faqs` (`LocationPageFaq`).

A locality page and a city page use the same shape. `getCityLevelLocationPages` treats a page as city-level when `locality` is null or the field is missing.

### LocationPageFaq

| Field | Type | Notes |
| --- | --- | --- |
| `question`, `answer` | String | FAQ content |
| `locationPageId` | String | Required, cascades on delete |

FAQs are edited as a set. Updates delete existing rows and create the new list.

### Category

A second-hand product category, also a public landing page at `/<slug>`.

| Field | Type | Notes |
| --- | --- | --- |
| `name` | String | Display name |
| `metaTitle`, `metaDescription` | String? | SEO overrides |
| `slug` | String | Unique; root-level URL |
| `image` | String? | Cloudinary URL |
| `isVisible` | Boolean | Defaults false; controls sitemap and listing inclusion, not direct URL access |
| `content` | String? | Rich HTML body |
| `whyChooseUs` | `WhyChooseUsItem[]` | Embedded composite list |
| `createdAt`, `updatedAt` | DateTime | Timestamps |

Relations: `products`, `faqs`, `reviews`.

### Product

A second-hand product listing.

| Field | Type | Notes |
| --- | --- | --- |
| `name` | String | Display name |
| `categoryId` | String | Required parent, cascades on delete |
| `condition` | String? | Free text, e.g. `Used - Like New`; the card also parses tonnage from it |
| `specifications` | String? | Free text |
| `price` | Float | Base price in rupees |
| `discountPrice` | Float? | Optional sale price |
| `isAvailable` | Boolean | Defaults false |
| `image` | String? | Cloudinary URL |
| `cityId`, `localityId` | String? | Optional location |
| `brand` | String? | Brand label |
| `label` | String? | Badge text, e.g. `Best Seller` |
| `starRating` | Int? | Energy rating used on AC listings |
| `description` | String? | Long description |
| `whatsIncluded`, `additionalInfo` | String[] | Detail lists shown in the product dialog |
| `order` | Int | Defaults to 0; used for manual ordering and bulk reorder |

Relations: `reviews`, `category`, `city`, `locality`.

Product prices are `Float` while sub-service prices are `Int`. Keep that in mind when writing shared price utilities.

### Blog

| Field | Type | Notes |
| --- | --- | --- |
| `h1` | String | Article heading |
| `title` | String? | Optional alternate title |
| `metaTitle` | String | Required SEO title |
| `metaDescription` | String | Required meta description |
| `slug` | String | Unique |
| `imageUrl` | String | Required hero image |
| `imageCaption` | String? | Optional caption |
| `content` | String | Rich HTML body |
| `authorName` | String? | Display author |
| `Summary` | String? | Short excerpt; note the capitalized field name |
| `schema` | String? | Raw JSON-LD injected on the article page |
| `canonicalUrl` | String? | Stored but not currently used by `generateMetadata` |
| `isPublished` | Boolean | Defaults false |
| `createdAt`, `updatedAt` | DateTime | Timestamps |

Relations: `faqs`.

### Faq

Shared FAQ model used by services, categories, and blogs.

| Field | Type | Notes |
| --- | --- | --- |
| `question`, `answer` | String | Content |
| `blogId`, `serviceId`, `categoryId` | String? | Optional targets; each cascades on delete |

A FAQ belongs to one target by convention, though the schema allows several.

### Review

| Field | Type | Notes |
| --- | --- | --- |
| `rating` | String | Stored as a string, parsed when averaging |
| `comment` | String | Review body |
| `imageUrl` | String? | Optional attachment URL |
| `reviewer` | String | Display name, not a user relation |
| `serviceId`, `subServiceId`, `productId`, `categoryId` | String? | Optional targets; each cascades on delete |
| `createdAt`, `updatedAt` | DateTime | Timestamps |

Indexes exist on `serviceId`, `productId`, and `categoryId`.

A review usually targets one place: a service, a sub-service under it, a product, or a category. The admin form can attach a service and a sub-service together. There is no moderation flag, no verified-purchase flag, and no relation to `User`.

### WhyChooseUsItem

A composite type embedded in `Services` and `Category`:

```prisma
type WhyChooseUsItem {
  icon        String?
  title       String
  description String
}
```

`icon` is a key such as `ShieldCheck` or `BadgeCheck`; the UI maps it to a Lucide component and falls back to a default.

## Publishing and visibility flags

| Model | Flag | Default | Effect |
| --- | --- | --- | --- |
| `Services` | `isPublished` | false | Listing and sitemap visibility; direct `/service/<slug>` still renders |
| `SubService` | `isActive` | true | Whether the line item is shown and bookable |
| `LocationPage` | `isPublished` | false | Listing, related-link, and sitemap visibility; direct URL still renders |
| `Category` | `isVisible` | false | Sitemap visibility; direct `/<slug>` still renders |
| `Product` | `isAvailable` | false | Add-to-cart availability and card badge |
| `Blog` | `isPublished` | false | Blog listing and sitemap visibility; direct `/blog/<slug>` still renders |
| `City`, `Locality` | `isActive` | true | Admin-side availability and script selection |

Public list queries generally filter on these flags. Admin queries usually do not.

The defaults above are database defaults. The create forms for categories and products start with the visibility/availability toggle on, so a new category is visible and a new product is available unless the editor turns the toggle off. Service, location page, and blog forms start with publishing off.

## Cascade behavior

Deleting a record cascades to its children where the schema says so:

- City → localities and sub-service pricings (cascade). `Product.cityId` and `Services.cityId` are optional and use `SetNull`, so records survive but lose the city link.
- Locality → products and services use optional `SetNull` relations, so deleting a locality does not delete them.
- Service → sub-services, FAQs, and reviews cascade. Location pages do not, because they link by slug.
- SubService → pricings and reviews cascade.
- LocationPage → FAQs cascade.
- Category → products, FAQs, reviews.
- Product → reviews.
- Blog → FAQs.

Because service updates recreate sub-services (`deleteMany` then `create`), sub-service reviews are deleted along with them. Treat that as destructive when editing a published service.

## Schema change checklist

1. Edit or add a model under `prisma/models/`.
2. If the model is shared, update the imports and relations in the other model files.
3. Run `npx prisma db push`.
4. Run `npx prisma generate`.
5. Update `types/` if the app has a hand-written shape for the entity.
6. Update the relevant server actions and forms.
7. Test reads and writes against a development database before pointing at production.
