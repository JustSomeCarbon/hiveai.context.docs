# Ecommerce API Guidelines

Server target is Laravel server using auth:sanctum for sessions.
Payment is handled through Stripe.

## All API Response Shapes

- Success:
  { "success": true, "data": <any>, "message": "Operation successful" }
    OR
  { "success": true, "message": "Operation successful" }
- Error:
  { "success": false, "error": "<string>", "code": "<string>" }

## Error Codes

- VALIDATION_ERROR
- NOT_FOUND
- UNAUTHENTICATED
- FORBIDDEN
- HTTP_ERROR
- SERVER_ERROR

## Server API schema

### Public endpoints

#### Products

- GET `/api/products` -> data: PaginatedData<Product>
- GET `/api/products/{slug}` -> data: Product

#### Contact

- POST `/api/contact`
  body: {name, email, phone?, subject?, message}
  -> success/message

#### Checkout

- POST `/api/checkout/sessions`
  body: {currency: "usd", items: [{product_id, variant_id, quantity}]}
  -> data: {checkout_url:string}
  redirect browser to checkout_url. After payment, return to `/checkout-complete`

  If the server fails to create a checkout session one of the following are sent:
  422: Variant variant_slug does not exist
  422: Variant variant_slug is not active
  409: Not enough stock for variant variant_slug

#### Events

- GET `/api/events` -> data: PaginatedData<Event>
- GET `/api/events/{slug}` -> data: Event
- POST `/api/events/registration/{event_id}`
  body: {name:string, email:string, phone?:string}
  -> message/success

#### Authentication

Must call `/sanctum/csrf-cookie` before login attempt.
Cookie is required for `/login`, `/api/me`, `/logout`
Cookie + auth is required for Admin endpoints.
- GET `/sanctum/csrf-cookie`
- POST `/login`
  body: {email:string, password:string}
  -> success/message
- GET `/api/me` -> data: User
- POST `/logout` -> success/message

### Admin Endpoints (requires auth + CSRF)

#### Analytics

- GET `/api/analytics/overview`
  -> data: {live_products: number, paid_orders: number, total_events: number, live_events: number}

#### Products

- POST `/api/products` (creates product + (variant + digital_assets?))
  -> data: Product
- DELETE `/api/products/{id}` -> success/message
- PATCH `/api/products/{id}`
  New variants/digital assets being created through patch should NOT have an id. variants/digital assets being updated MUST have their associated id. -> data: Product
- DELETE `/api/products/{product_id}/variants/{variant_id}` -> success/message
- DELETE `/api/products{product_id}/variants/{variant_id}/digital-assets/{digital_asset_id}` -> success/message

#### Staff & Admin accounts

- GET `/api/users` -> data: Array<User>
- POST `/api/users`
  body: {name:string, email:string, password:string, is_admin:boolean}
  -> data: User
- DELETE `/api/users/{user}` -> success/message

#### Images

- GET `/api/products/images` -> data: PaginatedData<Image>
- DELETE `/api/products/images/{id}` -> success/message

#### Orders

- GET `/api/orders` -> data: PaginatedData<Order>
- GET `/api/orders/status`
  returns Orders for given status: /api/orders/status?status=processing,paid,expired
  -> data: Array<Order>
- GET `/api/orders/complete`
  returns Orders that are marked as completed
  -> data: PaginatedData<Order>
- POST `/api/orders/complete/{order_id}`
  Mark an order as completed -> data: Order
- POST `/api/orders/incomplete/{order_id}`
  Mark a completed order as incomplete -> data: Order
- DELETE `/api/orders/{order_id}` -> success/message

#### Contact

- GET `/api/contact` -> data: PaginatedData<Contact>
- DELETE `/api/contact/{id}` -> success/message

#### Events

- POST `/api/events`
  body: {title:string, slug, description?, location_address?, starts_at, ends_at?, status, price_cents?, open_registration}
  -> data: Event
- PATCH `/api/events/{id}` -> data: Event
- PATCH `/api/events/complete/{id}` -> data: Event
- DELETE `/api/events/{id}` -> success/message

#### Event Registration

- GET `/api/events/registrations` -> data: PaginatedData<EventRegistration>
- GET `/api/events/registrations/{event_id}` -> data: PaginatedData<EventRegistration>
- PATCH `/api/events/registrations/{id}` -> data: EventRegistration
- DELETE `/api/events/registrations/{id}` -> success/message

#### Media settings

- GET `/api/media-settings` -> data: MediaSettings
- PATCH `/api/media-settings` -> success/message

## Data Models Authoritative

Resource definitions are outlined below.
Get resources based off standard resource shapes.
Create/update resources based on create resource shapes.

### PaginatedData<T>

total represents the total number of records available.
{
  items: Array<T>,
  pagination: {current_page:number, per_page:number, from:number, to:number, last_page:number, total:number, next_url:string, prev_url:string}
}
an example query looks like:
`/api/products` - Default (uses per_page=30, page 1)
`/api/products?page=3&per_page=50` - Uses per_page=50, page 3

### Product Resource
physical products do not have digital_assets within their variants
{
  id: number,
  name: string,
  slug: string, // unique
  description: string|null,
  type: "physical"|"digital",
  is_active: boolean,
  images: Array<Image>,
  variants: Array<Variant>,
  created_at: string // ISO-8601
}
### Create Product Resource
{
  name: string,
  slug: string, // unique
  description: string|null,
  type: "physical"|"digital",
  is_active: boolean,
  images: Array<{
    file: image file, // required
    alt: string|null,
    position: number,
    is_primary: boolean
  }>,
  variants: Array<Variant>,
}
### Update Product Resource
{
  id: number,
  name?: string,
  slug?: string, // unique
  description?: string|null,
  type?: "physical"|"digital",
  is_active?: boolean,
  images?: Array<{
    file: image file, // required
    alt: string|null,
    position: number,
    is_primary: boolean
  }>,
  variants?: Array<Variant>,
}
### Variant Resource
{
  id: number,
  sku: string, // unique
  title: string|null,
  price_cents: number,
  weight_lbs: number|null,
  length_cm: number|null,
  width_cm: number|null,
  height_cm: number|null,
  inventory: Inventory,
  digital_assets: Array<DigitalAsset>,
  created_at: string // ISO-8601
}
### Create Variant Resource
{
  sku: string, // unique
  title: string|null,
  price_cents: number,
  weight_lbs: number|null,
  length_cm: number|null,
  width_cm: number|null,
  height_cm: number|null,
  inventory: {
    quantity: number,
    track: boolean,
    status: "in_stock"|"out_of_stock"|"backorder"
  },
  digital_assets?: Array<{
    name: string,
    download_url: string|null,
    file_size: number|null
  }>
}
### DigitalAsset Resource
{
  id: number,
  product_id: number,
  name: string,
  download_url: string,
  file_size: number,
  created_at: string // ISO-8601
}
### Image Resource
{
  id: number,
  alt: string|null,
  public_url: string, // must be appended to server url
  original_filename: string,
  position: number,
  is_primary: boolean,
  created_at: string // ISO-8601
}
### Inventory Resource
{
  id: number,
  product_variant_id: number,
  quantity: number,
  track: boolean,
  status: "in_stock"|"out_of_stock"|"backorder",
  created_at: string // ISO-8601
}
### Event Resource
open_registration determines if event is open for users to register for
{
  id: number,
  title: string,
  slug: string, // unique
  description: string|null,
  location_address: string|null,
  starts_at: string,    // ISO-8601
  ends_at: string|null, // ISO-8601
  status: "draft"|"published"|"completed",
  price_cents: number|null,
  open_registration: boolean,
  created_at: string // ISO-8601
}
### EventRegistration Resource
{
  id: number
  event_id: number,
  name: string,
  email: string,
  phone: string|null,
  created_at: string // ISO-8601
}
### Contact Resource
{
  id: number,
  name: string,
  email: string,
  phone: string|null,
  subject: string|null,
  message: string,
  created_at: string // ISO-8601
}
### Create Contact Resource
{
  name: string,
  email: string,
  phone: string|null,
  subject: string|null,
  message: string
}
### User
{
  id: number,
  name: string,
  email: string,
  is_admin: boolean
  created_at: string // ISO-8601
}
### Order Resource
{
  id: number,
  stripe_checkout_session_id: string,
  stripe_payment_intent_id: string|null,
  stripe_customer_id: string|null,
  currency: string, // "usd"
  order_number: string,
  customer_email: string,
  total_amount: number, // in cents
  status: "processing"|"paid"|"canceled"|"expired"|"refunded",
  completed: boolean,
  details?: Array<OrderDetails>,
  shipping_address?: ShippingAddress,
  created_at: string // ISO-8601
}
### OrderDetails Resource
{
  id: number,
  order_id: number,
  product_variant_id: number,
  quantity: number,
  created_at: string // ISO-8601
}
### ShippingAddress Resource
{
  id: number,
  order_id: number,
  name: string|null,
  phone: string|null,
  address_line_1: string,
  address_line_2: string|null,
  city: string|null,
  state: string|null,
  postal_code: string|null,
  country_code: string, // "us"
  created_at: string // ISO-8601
}