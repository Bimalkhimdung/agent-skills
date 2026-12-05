# AGENT.md — Full-Stack E-Commerce Architecture & Templating Blueprint

> **Purpose:** This file is a structured engineering blueprint and operating specification for AI coding agents. Use it to maintain this repository or to scaffold a new full-stack e-commerce project with the exact same architecture, conventions, flows, and quality standards.

---

## 1. Tech Stack & Monorepo Layout

| Layer | Technology |
|---|---|
| **Backend** | Go (`net/http` standard mux, `pgx/v5`), PostgreSQL 16, MinIO / S3 (`minio-go/v7`), SMTP |
| **Frontend** | React 18, TypeScript, Vite, `react-router-dom` v7, `lucide-react`, plain CSS |
| **Infra** | Multi-stage Dockerfiles, Nginx reverse proxy, root `docker-compose.yml` |
| **Auth** | Email/Password (`bcrypt`) + Google OAuth → **Redis-backed opaque sessions in `HttpOnly; SameSite=Lax` cookies** (zero `localStorage` tokens) |
| **Payments** | Cash on Delivery (`cod`, default), Stripe, eSewa (v2 HMAC-SHA256), Khalti (v2 ePayment) |

### Directory Structure

```text
<project-root>/
├── AGENT.md
├── docker-compose.yml              # Combined stack: postgres, minio, backend, frontend
├── .env.example                    # Root Docker Compose env template
├── .gitignore
├── <brand>-backend/
│   ├── Dockerfile                  # Multi-stage Go build -> Alpine (runs migrate -> seed -> api)
│   ├── .dockerignore
│   ├── .gitignore                  # IMPORTANT: anchor binaries as /api, /migrate, /seed
│   ├── .env.example
│   ├── Makefile                    # run, migrate, seed, db-setup
│   ├── cmd/
│   │   ├── api/main.go             # HTTP server, CORS, route wiring
│   │   ├── migrate/main.go         # Built-in SQL migration runner (tracks in app_migrations)
│   │   └── seed/main.go            # Idempotent admin user seeder
│   ├── internal/
│   │   ├── auth/auth.go            # bcrypt, HS256 JWT, RequireAuth & RequireAdmin middleware
│   │   ├── config/config.go        # .env auto-loader + typed Config struct
│   │   ├── db/postgres.go          # pgxpool connection
│   │   ├── email/                  # SMTP mailer & registration templates
│   │   ├── seed/seed.go            # SeedAdmin upsert logic
│   │   ├── storage/minio.go        # MinIO/S3 client, EnsureBucket, UploadImage, ResolveImageURL
│   │   └── handlers/
│   │       ├── handlers.go         # Shared Handler struct, Product list/get, JSON helpers
│   │       ├── auth_handlers.go    # Register, Login, Me
│   │       ├── google_auth.go      # AuthConfig, GoogleAuth ID-token verification
│   │       ├── order_handlers.go   # Transactional CreateOrder, ListMyOrders, GetOrder
│   │       ├── payment_handlers.go # InitiatePayment, VerifyPayment (COD/Stripe/eSewa/Khalti)
│   │       ├── categories.go       # Public & Admin custom category CRUD
│   │       ├── settings.go         # DB-backed site_settings (GET public, PUT admin)
│   │       ├── admin_products.go   # Product CRUD, inventory adjustments, movement log
│   │       ├── admin_uploads.go    # Multipart image upload -> MinIO (products/ & categories/)
│   │       ├── admin_orders.go     # Order management + auto-restock on cancel
│   │       ├── admin_users.go      # User CRUD, roles, active toggle, spend stats
│   │       └── admin_reports.go    # Dashboard KPIs + date-range analytics
│   └── migrations/                 # Sequential NNNNNN_<name>.up.sql / .down.sql
└── <brand>-frontend/
    ├── Dockerfile                  # Multi-stage Node/pnpm build -> Nginx
    ├── nginx.conf                  # SPA fallback, /api/ proxy, client_max_body_size 15m
    ├── .dockerignore
    ├── .gitignore
    ├── .env.example                # ONLY VITE_API_BASE_URL & optional VITE_GOOGLE_CLIENT_ID
    └── src/
        ├── App.tsx                 # Providers (Auth, Cart, Confirm) + ScrollToTop + Routes
        ├── lib/api.ts              # Typed API client using VITE_API_BASE_URL
        ├── context/
        │   ├── AuthContext.tsx     # JWT session, login, loginWithGoogle, register, logout
        │   ├── CartContext.tsx     # Persistent localStorage cart + pricing totals
        │   └── ConfirmContext.tsx  # Imperative useConfirm() hook backed by ConfirmDialog
        ├── components/
        │   ├── SiteHeader.tsx      # Shared navbar + live search <dialog> modal
        │   ├── SiteFooter.tsx      # Shared footer fetching contact/WhatsApp from /api/settings
        │   ├── ScrollToTop.tsx     # Instant scroll-to-top on route change (preserves #hash)
        │   ├── AuthModal.tsx       # Native <dialog> Sign In / Create Account + Google OAuth
        │   ├── ConfirmDialog.tsx   # Reusable native <dialog> confirmation box
        │   └── PaymentMethodModal.tsx # Native <dialog> COD / Stripe / eSewa / Khalti selector
        └── pages/
            ├── StorefrontPage.tsx  # Landing page (shows is_featured products in #shop)
            ├── ShopPage.tsx        # Dynamic category ribbon, quick purchase, "Shop More" all items
            ├── CheckoutPage.tsx    # Dedicated /checkout with user billing, item summary, Pay $amt
            ├── ContactPage.tsx     # Fetches WhatsApp, phone, email, hours, map from /api/settings
            └── admin/
                ├── AdminLayout.tsx         # Admin login gate + responsive sidebar shell
                ├── AdminDashboardPage.tsx  # /admin
                ├── AdminCategoriesPage.tsx # /admin/categories (custom categories + MinIO upload)
                ├── AdminAddProductPage.tsx # /admin/products/add (MinIO upload + is_featured)
                ├── AdminProductsPage.tsx   # /admin/products (inventory, price, featured toggle)
                ├── AdminOrdersPage.tsx     # /admin/orders
                ├── AdminUsersPage.tsx      # /admin/users
                ├── AdminReportsPage.tsx    # /admin/reports (date range + CSV export)
                └── AdminSettingsPage.tsx   # /admin/settings (DB-backed contact/email settings)
```

---

## 2. Database Schema & Migration Rules

### Core Tables
1. **`categories`**: `id`, `slug` (unique), `name` (unique), `description`, `image_url`, `active`, `sort_order`, timestamps.
2. **`products`**: `id`, `slug` (unique), `sku` (partial unique), `name`, `description`, `category_id` (`FK -> categories`), `category`, `weight`, `price_cents`, `compare_at_price_cents`, `stock_quantity` (`>= 0`), `low_stock_threshold`, `image_url`, `badge`, `is_featured`, `active`, `sort_order`, timestamps.
3. **`users`**: `id`, `name`, `email` (unique), `password_hash`, `role` (`customer` | `admin`), `auth_provider` (`local` | `google`), `google_sub` (partial unique), `avatar_url`, `phone`, `address`, `active`, timestamps.
4. **`orders`**: `id`, `order_number` (unique), `user_id` (`FK -> users`), `customer_name`, `customer_email`, `shipping_address`, `phone`, `status` (`pending` | `paid` | `processing` | `shipped` | `delivered` | `cancelled`), `payment_status` (`unpaid` | `paid` | `refunded`), `payment_method` (`cod` | `stripe` | `esewa` | `khalti`), `payment_reference`, `subtotal_cents`, `shipping_cents`, `tax_cents`, `total_cents`, `notes`, timestamps.
5. **`order_items`**: `id`, `order_id` (`FK -> orders ON DELETE CASCADE`), `product_id` (`FK -> products ON DELETE SET NULL`), `product_name`, `product_sku`, `unit_price_cents`, `quantity`, `line_total_cents`.
6. **`inventory_movements`**: `id`, `product_id`, `order_id`, `change_amount`, `reason` (`purchase` | `restock` | `adjustment` | `order_cancelled` | `initial_stock`), `note`, `created_by`, `created_at`.
7. **`site_settings`**: singleton row (`id SMALLINT PRIMARY KEY DEFAULT 1 CHECK (id = 1)`) storing `whatsapp_number`, `contact_phone`, `contact_email`, `office_location`, `office_hours`, and email templates.
8. **`newsletter_subscribers`**: `id`, `email` (unique), `subscribed_at`.

### Migration & Seeder Rules
- Always create paired `NNNNNN_<name>.up.sql` and `NNNNNN_<name>.down.sql` files using `IF NOT EXISTS` / `ON CONFLICT DO NOTHING` where practical.
- Never require external CLI tools (`golang-migrate`) to run migrations in CI/Docker — always keep `cmd/migrate` tracking applied files in `app_migrations`.
- Admin seeding (`cmd/seed`) must be idempotent (`ON CONFLICT (email) DO UPDATE`) and read `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` from env.

---

## 3. Core Functional Flows (Non-Negotiable Contracts)

### A. Authentication & Google OAuth
- Passwords hashed with `bcrypt.DefaultCost`. Google-only accounts store sentinel `!google-oauth-only` (never matches bcrypt).
- `GET /api/auth/config` exposes `google_client_id` so the frontend loads Google Identity Services automatically without duplicating config.
- `POST /api/auth/google` verifies the Google ID token against `oauth2.googleapis.com/tokeninfo`, checks `aud == GOOGLE_CLIENT_ID`, `email_verified == "true"`, and `exp`, then upserts/links the user and returns `{ token, user }`.
- Never allow an admin to delete, demote, or deactivate their own account.

### B. E-Commerce Checkout & Inventory
- **Auth-Gated Checkout Popup**: Clicking **Continue to checkout** when not logged in opens `AuthModal` (Email/Password + Google OAuth). Upon sign-in/registration, immediately redirects to `/checkout`.
- **Authoritative Billing**: Billing `name` and `email` are always taken from the authenticated `user` record (both in UI and enforced server-side in `POST /api/orders`).
- **Atomic Stock Deduction**: `POST /api/orders` runs inside a PostgreSQL transaction, locks each product row with `SELECT ... FOR UPDATE`, rejects with `409 Conflict` if `stock_quantity < quantity`, calculates prices/shipping server-side, deducts stock, and logs `inventory_movements`.
- **Automatic Restock on Cancel**: Transitioning an order to `cancelled` in `PATCH /api/admin/orders/{id}` atomically restores product stock and logs `order_cancelled`.

### C. Payment Flow (`/checkout` -> `PaymentMethodModal`)
- No "Pay immediately" checkbox. Primary CTA is **`Pay $amount`**.
- Clicking **`Pay $amount`** validates shipping and opens `PaymentMethodModal` with **Cash on Delivery (`cod`)** selected by default, plus **Stripe**, **eSewa**, and **Khalti**.
- Confirming creates the order (`POST /api/orders`) and calls `POST /api/payments/initiate`:
  - `cod` → immediate order confirmation (`payment_status = unpaid`).
  - `stripe` / `khalti` → redirects to hosted checkout URL when API keys are set, or enters sandbox test confirmation mode when keys are empty.
  - `esewa` → returns ePay v2 HMAC-SHA256 signed `form_url` + `form_fields` for form POST (plus sandbox test option).
- Gateway return URLs redirect to `/checkout?gateway=<name>&order_id=<id>&...`, which automatically calls `POST /api/payments/verify` and renders the paid receipt.

### D. Object Storage (MinIO / S3-Compatible)
- `POST /api/admin/uploads?folder=products|categories` validates multipart uploads (max 10 MB, sniffed MIME: JPEG/PNG/WebP/GIF/AVIF) and uploads to `<folder>/YYYY/MM/<hex>.<ext>`.
- `NewMinIO` **always ensures `/<MINIO_BUCKET>` is included** in the constructed public URL even if `MINIO_PUBLIC_URL` only specifies the host (e.g. `https://cdn.example.com` + `dev-bucket` → `https://cdn.example.com/dev-bucket/...`).
- `ResolveImageURL` normalizes URLs on both save and read so existing records missing `/<bucket>/` still resolve cleanly.

### E. Storefront & Shop UX
- **Homepage (`#shop`)**: Displays `is_featured` products by default.
- **Shop Page (`/shop`)**:
  - Horizontal scrollable category ribbon populated live from `GET /api/categories` (with MinIO-uploaded images).
  - Clicking a category card filters products and smoothly scrolls down to the product grid (`#formats`).
  - Bottom **"Shop More"** section displays all active products regardless of category filter.
- **Navbar Search**: Search icon in `SiteHeader` opens a native `<dialog>` live-searching `GET /api/products?q=...` and categories, syncing with `/shop?q=...`, `/shop?category=...`, `/shop?product=...`.
- **Scroll Restoration**: `<ScrollToTop />` inside `<BrowserRouter>` scrolls instantly to `(0, 0)` on every route navigation (preserving `#hash` anchor jumps).
- **Reusable Confirmations**: Never use `window.confirm`. Always use `useConfirm()` from `ConfirmContext` (backed by native `<dialog>` `ConfirmDialog`).

---

## 4. API Route Map

### Public
- `GET /api/health`
- `GET /api/settings`
- `GET /api/categories`
- `GET /api/products` (supports `?featured=true`, `?category=<slug|name>`, `?q=<search>`)
- `GET /api/products/{slug}`
- `POST /api/newsletter`

### Auth & Customer
- `GET /api/auth/config`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/google`
- `POST /api/auth/logout`
- `GET /api/auth/me` *(auth)*
- `POST /api/orders` *(auth)*
- `GET /api/orders/mine` *(auth)*
- `GET /api/orders/{id}` *(auth)*
- `POST /api/payments/initiate` *(auth)*
- `POST /api/payments/verify` *(auth)*

### Admin *(all require `RequireAdmin`)*
- `GET /api/admin/dashboard`
- `GET /api/admin/reports` (`?from=YYYY-MM-DD&to=YYYY-MM-DD`)
- `PUT /api/admin/settings`
- `POST /api/admin/uploads` (`?folder=products|categories`)
- `GET|POST /api/admin/categories`, `PUT|DELETE /api/admin/categories/{id}`
- `GET|POST /api/admin/products`, `PUT|DELETE /api/admin/products/{id}`
- `PATCH /api/admin/products/{id}/inventory`, `GET /api/admin/inventory/movements`
- `GET /api/admin/orders`, `PATCH /api/admin/orders/{id}`
- `GET|POST /api/admin/users`, `PATCH|DELETE /api/admin/users/{id}`

---

## 5. Environment & Configuration Rules

- **Frontend `.env` must stay minimal**: ONLY `VITE_API_BASE_URL` (empty to use Vite/Nginx `/api` proxy) and optional `VITE_GOOGLE_CLIENT_ID`. Never put business contact details, phone numbers, WhatsApp, or office addresses in frontend `.env` — store them in `site_settings` in PostgreSQL.
- **Backend `.env`**:
  - Core: `HTTP_ADDR`, `DATABASE_URL`, `ALLOWED_ORIGIN`, `FRONTEND_URL`, `JWT_SECRET`
  - Seeded Admin: `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`
  - MinIO: `MINIO_ENDPOINT`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_BUCKET`, `MINIO_USE_SSL`, `MINIO_PUBLIC_URL`
  - Payments: `NPR_EXCHANGE_RATE`, `STRIPE_SECRET_KEY`, `ESEWA_MERCHANT_CODE`, `ESEWA_SECRET_KEY`, `ESEWA_FORM_URL`, `ESEWA_STATUS_URL`, `KHALTI_SECRET_KEY`, `KHALTI_BASE_URL`
  - OAuth & Email: `GOOGLE_CLIENT_ID`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM_EMAIL`, `SMTP_FROM_NAME`
  - Sessions & Cookies: `REDIS_ADDR`, `REDIS_PASSWORD`, `COOKIE_SECURE` (`true` in HTTPS prod, `false` on local HTTP)

---

## 6. UI, Accessibility & Modern Web Standards

- **Modals & Popups**: Always use native `<dialog>` opened with `showModal()`, `closedby="any"` + pointer-bounds fallback for Safari, `overscroll-behavior: contain` on `dialog:modal` and `dialog::backdrop`, and `aria-labelledby` (never redundant `role="dialog"` or `aria-modal`). Put initial focus on **Cancel** for destructive actions.
- **Forms**: Always wrap in `<form>`, pair `<label htmlFor>` with `<input id>`, set proper `autocomplete` (`username`, `current-password`, `new-password`, `name`, `tel`, `street-address`) and `spellCheck={false}` on emails/SKUs, and style validation with `:user-invalid` / `:user-valid` (after interaction).
- **Tables**: Wrap in `<div tabIndex={0} role="region" aria-labelledby="..." className="table-wrapper">` with `container-type: inline-size`, sticky `thead`/`tbody th`, and `@container (width < 600px)` stacked card layout using `data-label`.

---

## 7. Security

### Session Storage & Token Safety (Redis + `HttpOnly` Cookies)
- **Never store auth tokens in `localStorage` or `sessionStorage`.**
- Store opaque 32-byte random session IDs server-side in **Redis** (`<brand>:sess:<id>`, 72h TTL) with an automatic in-memory fallback for local dev when Redis is offline.
- Deliver the session ID exclusively via an **`HttpOnly; SameSite=Lax` cookie** (`Secure: true` in HTTPS production via `COOKIE_SECURE=true`), and send `credentials: 'include'` on all frontend `fetch` calls.
- Implement **`POST /api/auth/logout`** to delete the session key in Redis and expire the cookie (`MaxAge: -1`) for instant server-side revocation.

### CSRF Protection
- Every state-changing request (`POST`, `PUT`, `PATCH`, `DELETE`) passes through `securityMiddleware` in `cmd/api/main.go`, which validates `Origin` (or `Referer`) against `ALLOWED_ORIGIN`, `FRONTEND_URL`, or the request's own `Host`, rejecting mismatched origins with `403 Forbidden`.
- Set `Access-Control-Allow-Credentials: true` only for explicitly allowed origins (never `*`).
- `decodeJSON` enforces `Content-Type: application/json`, blocking cross-site `<form enctype="text/plain">` submissions even on public endpoints.

### XSS & Injection Prevention
- **Frontend**: Never use `dangerouslySetInnerHTML`, `eval()`, or `document.write()`. Rely on React JSX auto-escaping.
- **Email HTML**: Escape every dynamic variable and setting with `html.EscapeString(...)` before interpolating into HTML email templates.
- **Uploads**: Sniff uploaded file bytes with `http.DetectContentType` and allow only raster images (`image/jpeg`, `image/png`, `image/webp`, `image/gif`, `image/avif`) — **block `image/svg+xml`** to prevent stored SVG XSS.
- **URL Validation**: `resolveImageURL` rejects unsafe schemes (`javascript:`, `data:`) and CSS-breaking characters (`"`, `'`, `(`, `)`, `<`, `>`, `\`) before saving or returning `image_url`.
- **SQL**: Use parameterized `pgx` queries (`$1`, `$2`, ...) exclusively — never concatenate user input into SQL.

### Security Headers & CSP
- **Go API (`securityMiddleware`)**: Sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
- **Nginx (`nginx.conf`)**: Sets `Content-Security-Policy` (restricting `script-src`, `frame-src`, `form-action`, `frame-ancestors 'none'`, `base-uri 'self'`) plus all standard security headers.

---

## 8. Docker & Git Guardrails

- **Backend `.gitignore`**: Always anchor compiled binary names with a leading slash (`/api`, `/migrate`, `/seed`) — **never** write unanchored `api` / `migrate` / `seed`, or Git will silently exclude `cmd/api/`, `cmd/migrate/`, `cmd/seed/`, and `internal/seed/`, breaking Docker builds (`stat /src/cmd/api: directory not found`).
- **Nginx Proxy (`nginx.conf`)**: Always set `client_max_body_size 15m;` for MinIO image uploads, proxy `/api/` to `http://backend:8080`, and use `try_files $uri $uri/ /index.html;` for React Router SPA routes.
- **Backend Entrypoint**: Container startup runs `/app/migrate && /app/seed && exec /app/api` as a non-root user so fresh deployments initialize automatically.

---

## 9. Blueprint Prompt for Scaffolding a New Project

When starting a new project with an AI agent, copy this prompt and customize the bracketed values:

> Read `AGENT.md` and scaffold a new full-stack e-commerce project named **`[BRAND_NAME]`** (`[brand]-backend` + `[brand]-frontend`) following every convention in `AGENT.md`:
> - **Domain & Catalog:** `[describe products, default categories, currency/shipping rules]`
> - **Design Theme:** `[palette, typography, dark/light default]`
> - **Payment Methods:** COD (default), Stripe, eSewa, Khalti
> - **Auth:** Email/Password + Google OAuth (`AuthModal`), checkout login gate, admin seeder
> - **Storage:** MinIO S3-compatible uploads (`products/` and `categories/`) with bucket-aware URLs
> - **Admin Console:** Separate routes & pages at `/admin` (Dashboard, Categories, Add Product, Inventory, Orders, Users, Reports, Site Settings)
> - **Infra:** Multi-stage Dockerfiles, Nginx config, root `docker-compose.yml`, and anchored `.gitignore` files

### Verification Checklist (Run Before Completing Any Task)
1. `cd <brand>-backend && go test ./... && go build ./...`
2. `cd <brand>-backend && go run ./cmd/migrate && go run ./cmd/seed`
3. `cd <brand>-frontend && pnpm run build` (`tsc -b && vite build` must pass with 0 errors)
4. Smoke-test auth, product creation, order placement + stock deduction, order cancellation + restock, and payment initiation against PostgreSQL.
