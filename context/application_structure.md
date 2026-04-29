# Frontend Pages and Routes

## Public

The application should include the following public-facing pages. The given paths detail the route to that page. Main Route pages are: home, shop, events, contact, and about.

- `/` - Home: Hero, General information with links, featured products, etc.
- `/shop` - grid of products and their images: search, filter, sort, paginate
- `/shop/{slug}` - product details, variant Selection (+ digital assets?) + quantity + add to cart
- `/cart` - local cart, everything added to cart + quantity + variant + calculated subtotal. Each Product should list the Variant title and the sku of that variant.
- `/checkout-complete` - checkout success page, list items bought, quantity, variant, individual price, and subtotal
- `/events` - list of events + paginate
- `/events/{slug}` - details (Event name, description, location, date, price?) + optional registration if registration is open for the event
- `/contact` - post a contact form (contact email, subject, contact)
- `/about` - information on the business
- `/login` - login to admin dashboard. No visible route should exist.

## Admin (required login)

- `/dashboard` - general overview of stats for the website
- `/dashboard/users` - list of users, CRUD controls
- `/dashboard/products` - list of products, CRUD controls for products + their associated variants (+ digital assets?), images, inventory
- `/dashboard/orders` - list of orders, filter by type of order (paid is the default, processing, canceled, and all), filter by orders admin has marked as completed, Delete controls, individual orders supply order information and shipping details
- `/dashboard/events` - list of events, CRUD controls, paginated
- `/dashboard/events/registrations` - list of event registrations, Update and Delete controls, can search registrations by event.

## Authentication (laravel Sanctum, session/cookies)

- CSRF cookie: GET /sanctum/csrf-cookie
- Login: POST /login { email:string, password:string }
- Current user: GET /api/me
- Logout: POST /logout

Client requirements:

- All auth/admin requests MUST send cookies: fetch { credentials: "include" }
- After /sanctum/csrf-cookie, send X-XSRF-TOKEN header (from XSRF-TOKEN cookie) for state-changing requests.
- Unauthenticated admin calls return 401. Invalid/missing CSRF may return 419.
