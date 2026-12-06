# API reference

The app exposes JSON endpoints under `app/api/` and uses server actions for part of the admin UI. Both paths write to the same database.

## Conventions

- Request and response bodies are JSON unless noted.
- Most list endpoints return `{ "data": ... }`. Exceptions: `/api/blog` and the review listing endpoints return a bare array.
- Errors return `{ "error": "..." }` with a 4xx or 5xx status.
- Mutations require a valid NextAuth session unless marked public. Unauthorized requests return `401 {"error":"Unauthorized"}`.
- `rating` is a string in the database, including in review responses.
- Dates are ISO-8601 strings in JSON.

## Auth summary

| Endpoint group | Read | Write |
| --- | --- | --- |
| Services | Public | Session required |
| Location pages | Public | Session required |
| Cities and localities | Public | Session required |
| Second-hand categories | Public | Session required |
| Second-hand products | **Session required** | Session required |
| Review listings | Public | Use server actions |
| Blog | Public | Use server actions |
| Booking | n/a | Public |
| Upload | n/a | Session required |

## Services

### `GET /api/service`

Returns services with FAQs and active sub-services. Each sub-service includes city pricings.

| Query param | Type | Effect |
| --- | --- | --- |
| `location` | string | Filters on `Services.location` |
| `isPublished` | `true` / `false` | Filters on publication state |
| `cityId` | string | Limits included pricings to this city |

Response:

```json
{
  "data": [
    {
      "id": "...",
      "name": "AC Repair Service",
      "slug": "ac-repair-service",
      "isPublished": true,
      "faqs": [],
      "subServices": [
        {
          "id": "...",
          "name": "Split AC Deep Clean",
          "price": 499,
          "discountedPrice": 399,
          "pricings": []
        }
      ]
    }
  ]
}
```

### `POST /api/service`

Creates a service with nested FAQs and sub-services.

Body: service fields plus `faqs`, `subServices` (optional `pricings` per sub-service), `whyChooseUs`, and `benefits`. `whyChooseUs` and `benefits` default to `[]`.

Returns `201 { "data": service }`.

### `PUT /api/service/[slug]`

Updates a service by slug. Replaces FAQs and sub-services rather than merging them. Empty `cityId` or `localityId` values become `null`.

Returns `200 { "data": service }`.

There is no HTTP delete for services. The admin table calls the `deleteService` server action.

## Location pages

### `GET /api/location-page`

Returns location pages with FAQs.

| Query param | Type | Effect |
| --- | --- | --- |
| `isPublished` | `true` / `false` | Filters on publication state |

Response: `{ "data": LocationPage[] }`.

### `POST /api/location-page`

Body: `slug`, `serviceSlug`, `location`, `locality`, `title`, `metaTitle`, `description`, `content`, `isPublished`, and optional `faqs`.

Returns `201 { "data": locationPage }`.

### `PUT /api/location-page/[id]`

Updates a location page and replaces its FAQs when `faqs` is provided.

Returns `200 { "data": locationPage }`.

### `DELETE /api/location-page/[id]`

Deletes a location page.

Returns `200 { "message": "Location page deleted successfully" }`.

## Cities and localities

### `GET /api/cities`

Returns all cities with their localities and counts of products and localities.

Response: `{ "data": City[] }`.

### `POST /api/cities`

Body: `{ "name": string, "slug": string, "isActive"?: boolean }`.

Returns `201 { "data": city }`.

### `GET /api/cities/[id]`

Returns one city with its active localities.

### `PATCH /api/cities/[id]`

Body: `name`, `slug`, `isActive`.

Returns `200 { "data": city }`.

### `DELETE /api/cities/[id]`

Deletes a city.

Returns `200 { "success": true }`.

### `GET /api/localities?cityId=`

Returns localities, optionally filtered by city. Includes the parent city and a product count.

### `POST /api/localities`

Body: `{ "name": string, "slug": string, "cityId": string, "isActive"?: boolean }`.

Returns `201 { "data": locality }`.

### `PATCH /api/localities/[id]`

Body: `name`, `slug`, `cityId`, `isActive`.

Returns `200 { "data": locality }`.

### `DELETE /api/localities/[id]`

Returns `200 { "success": true }`.

## Second-hand categories

### `GET /api/second-hand/category`

Returns all categories with products and FAQs, newest first.

### `POST /api/second-hand/category`

Body: `name`, `slug`, `metaTitle?`, `metaDescription?`, `image?`, `isVisible`, `content?`, `whyChooseUs?`, `faqs?`.

Returns `201 { "data": category }`.

### `GET /api/second-hand/category/[slug]`

Returns one category with products and FAQs, or `404`.

### `PUT /api/second-hand/category/[slug]`

Updates a category. FAQs are deleted and recreated when `faqs` is provided. `whyChooseUs` is replaced with the submitted array, or cleared if omitted.

Returns `200 { "data": category }`.

### `DELETE /api/second-hand/category/[slug]`

Deletes a category and cascades to its products, FAQs, and reviews.

Returns `200 { "message": "Category deleted" }`.

## Second-hand products

All product endpoints require a session.

### `GET /api/second-hand/product`

Returns all products with category, city, and locality, ordered by `order` ascending.

### `POST /api/second-hand/product`

Creates a product. Empty `cityId` or `localityId` strings are converted to `null`.

Body: `name`, `categoryId`, `condition?`, `specifications?`, `price`, `discountPrice?`, `isAvailable`, `image?`, `cityId?`, `localityId?`, `brand?`, `label?`, `starRating?`, `description?`, `whatsIncluded?`, `additionalInfo?`, `order?`.

Returns `201 { "data": product }`.

### `PATCH /api/second-hand/product`

Bulk-updates ordering.

```json
{
  "orders": [
    { "id": "product-id-1", "order": 0 },
    { "id": "product-id-2", "order": 1 }
  ]
}
```

Runs the updates in a transaction. Returns `200 { "success": true, "message": "Product order updated" }`.

### `GET /api/second-hand/product/[id]`

Returns one product with category, city, and locality, or `404`.

### `PUT /api/second-hand/product/[id]`

Updates a product. Empty location ids become `null`.

### `DELETE /api/second-hand/product/[id]`

Deletes a product and cascades to its reviews.

Returns `200 { "message": "Deleted" }`.

## Review listings

Reviews are created, updated, and deleted through server actions, not HTTP endpoints.

### `GET /api/service/review`

Returns services that have at least one review, including their reviews and the reviews of their sub-services.

```json
[
  {
    "id": "...",
    "name": "AC Repair Service",
    "slug": "ac-repair-service",
    "reviews": [],
    "subServices": [
      { "id": "...", "name": "Split AC Deep Clean", "reviews": [] }
    ]
  }
]
```

### `GET /api/service/review/[id]`

Returns a single review or `null`.

### `GET /api/product/review`

Returns every product with its category and reviews. Products without reviews are included.

### `GET /api/category/review`

Returns categories that have at least one review, with those reviews.

## Blog

### `GET /api/blog`

Returns all blogs with FAQs, newest first. Accepts `?isPublished=true` or `?isPublished=false`.

Response is a bare array, not `{ "data": ... }`.

### `GET /api/blog/[slug]`

Returns one blog with FAQs, or `404 { "error": "Blog not found" }`.

Blog writes go through server actions: `createBlog`, `updateBlog`, `deleteBlog`, `toggleBlogPublish`.

## Booking

### `POST /api/booking`

Public. Sends the booking notification and customer confirmation through Brevo. No database record is created.

```json
{
  "items": [
    { "id": "...", "name": "Split AC Deep Clean", "price": 399, "quantity": 1 }
  ],
  "contact": { "phone": "9876543210", "email": "customer@example.com" },
  "address": { "region": "Mumbai", "flatNo": "A-101", "landmark": "Near station" },
  "schedule": { "date": "2026-02-14", "time": "10:00 AM" },
  "subtotal": 399,
  "taxesAndFees": 71.82,
  "totalPrice": 470.82
}
```

Returns `200 { "message": "Booking emails sent successfully" }` or a 500 with an error message. If an email address is present, the customer also receives a confirmation.

## Upload

### `POST /api/upload`

Session required. Multipart form data with a `file` field.

- Allowed types: `image/jpeg`, `image/jpg`, `image/png`, `image/webp`
- Maximum size: 1 MB

Uploads to Cloudinary under the `go-techician` folder with automatic quality and format.

```json
{
  "message": "File uploaded successfully",
  "url": "https://res.cloudinary.com/...",
  "publicId": "go-techician/...",
  "format": "webp",
  "width": 1200,
  "height": 800,
  "size": 84521,
  "filename": "go-techician/..."
}
```

### `DELETE /api/upload`

Session required. Body: `{ "publicId": "go-techician/..." }`.

Returns `200 { "message": "Image deleted successfully", "result": "ok" }`.

## Auth

`/api/auth/[...nextauth]` is handled by NextAuth. It exposes the credentials sign-in and session endpoints used by `next-auth/react`.

## Server actions

Server actions live in `lib/action/` and are called directly from server and client components.

### `lib/action/service.ts`

| Function | Auth | Purpose |
| --- | --- | --- |
| `getServices(location?, isPublished?)` | No | List services with FAQs, active sub-services, and city pricings |
| `getServiceById(id)` | No | One service with FAQs and sub-services |
| `getServiceBySlug(slug)` | No | Service detail used by public pages |
| `deleteService(id)` | Yes | Delete a service and revalidate paths |
| `getSubServicesByType(serviceId, type?)` | No | Active sub-services, optionally by type |
| `searchServices(userInput)` | No | Search services, sub-services, categories, and products |
| `togglePublishService(id, isPublished)` | Yes | Publish or unpublish |
| `getSubServiceForGivenService(serviceId)` | No | Lightweight sub-service list for dropdowns |

### `lib/action/review.ts`

| Function | Auth | Purpose |
| --- | --- | --- |
| `createReview(data)` | No | Review creation for services, sub-services, and categories; the public `/review` page uses services |
| `createProductReview(data)` | No | Public review creation for products and categories |
| `getReviewsByCategory(categoryId)` | No | Category reviews |
| `getReviewsByProduct(productId)` | No | Product reviews |
| `getReviewsByService(serviceId)` | No | Service reviews |
| `getReviewsByServiceSlug(serviceSlug)` | No | Service reviews by relation |
| `getReviewsBySubService(subServiceId)` | No | Sub-service reviews |
| `updateReview(id, data)` | Yes | Update and revalidate |
| `deleteReview(id)` | Yes | Delete and revalidate |

### `lib/action/product.ts`

| Function | Auth | Purpose |
| --- | --- | --- |
| `getCategoryBySlug(slug)` | No | Category with products, product reviews, category reviews, and FAQs |
| `getProductById(id)` | No | Product with category, city, and locality |
| `getCategories()` | No | Category options |
| `getSecondHandCategories()` | No | Visible categories for the sitemap |
| `getProducts()` | No | Product options |

### `lib/action/blog.ts`

| Function | Auth | Purpose |
| --- | --- | --- |
| `createBlog(data)` | Yes | Create with nested FAQs |
| `getBlogs(isPublished?)` | No | List blogs |
| `getBlogBySlug(slug)` | No | Blog detail with FAQs |
| `updateBlog(data)` | Yes | Update and replace FAQs |
| `deleteBlog(id)` | Yes | Delete |
| `toggleBlogPublish(id, isPublished)` | Yes | Publish or unpublish |
| `getRecentBlogs(limit)` | No | Published recent posts for sidebars and home |

### `lib/action/locationPage.ts`

| Function | Auth | Purpose |
| --- | --- | --- |
| `getLocationPageBySlug(slug)` | No | Public location page with FAQs |
| `getLocationPageById(id)` | No | Admin edit form data |
| `getCityLevelLocationPages()` | No | Published pages without a locality, for the sitemap |
| `getLocationPagesByLocation(location)` | No | Published pages in a city |
| `getLocationPagesByServiceSlug(serviceSlug, excludeLocation?)` | No | Related location links |
| `deleteLocationPage(id)` | **No check** | Delete; relies on the admin proxy |
| `togglePublishLocationPage(id, isPublished)` | **No check** | Publish toggle; relies on the admin proxy |

### `lib/action/city.ts`

| Function | Auth | Purpose |
| --- | --- | --- |
| `getCityBySlug(slug)` | No | City lookup used for city-specific pricing on location pages |

### `lib/action/send-email.ts`

| Function | Auth | Purpose |
| --- | --- | --- |
| `sendEmailForComplaint(formData)` | No | Complaint notification to `RECEIVER_MAIL` |
| `sendContactFormEmail(formData)` | No | Contact request notification |
| `sendBookingEmail(formData)` | No | Admin booking notification plus optional customer confirmation |

Email actions require `BREVO_API_KEY`, `SMTP_EMAIL`, and `RECEIVER_MAIL`. If any is missing they return a 500-style result with a configuration message.
