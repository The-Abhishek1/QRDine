# QR Dine

QR Dine is a restaurant ordering platform for table QR orders, online delivery and pickup, and restaurant operations. It includes a Next.js progressive web app (PWA), a Kotlin and Jetpack Compose Android app, and a shared Supabase backend.

## What you can do

| Entry point | Workflow |
| --- | --- |
| `/t/<signed-token>` | Guests scan a table QR code, browse the menu, order without an account, request service or the bill, and leave a review. |
| `/explore` | Customers sign in, browse approved restaurants, place delivery or pickup orders, and track order and payment status. |
| `/restaurant` | Owners manage orders, menus, tables, billing, and sales in the browser. Waiters handle service and orders. Owners and kitchen staff can use **Kitchen display** to view accepted table orders and mark them ready. |
| Android app | Owners and staff run restaurant operations, customers place online orders, and platform admins manage restaurant approvals, subscriptions, and payment records. |

Guests and online customers can cancel their own orders while the order is pending. When customers submit a UPI reference for an online order, they also upload a payment screenshot for the restaurant to verify. Restaurants handle any refund and record its status in QR Dine.

## Repository layout

| Directory | What's inside |
| --- | --- |
| [customer-pwa/](./customer-pwa/README.md) | Next.js and TypeScript web app for table ordering, online ordering, and the restaurant workspace |
| [admin-android/](./admin-android/README.md) | Kotlin and Jetpack Compose app for Android 8.0 (API 26) and later |
| [backend/](./backend/README.md) | Supabase Auth, PostgreSQL migrations and Row Level Security (RLS), Storage, Realtime, Edge Functions, and pgTAP tests |

## Run locally

### 1. Set up Supabase

With Docker running and Node.js 22 or later with npm installed, run these commands from the repository root:

```bash
cd backend
npx supabase start
npx supabase test db
```

From `backend/`, copy `supabase/functions/.env.example` to `supabase/functions/.env`. Set `QR_SIGNING_SECRET` to a strong random value and point `PWA_BASE_URL` and `PWA_ORIGIN` at your PWA. Serve the functions:

```bash
npx supabase functions serve --env-file supabase/functions/.env
```

For hosted Supabase, apply the migrations, deploy the required Edge Functions, and enable `public.custom_access_token_hook` in Auth. If you enable the hook after signing in, sign in again to refresh your role claims. See the [backend deployment guide](./backend/README.md#hosted-deployment).

### 2. Start the web app

In a separate terminal, run these commands from the repository root:

```bash
cd customer-pwa
cp .env.example .env.local
```

Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` to your Supabase project URL and public key. Set `NEXT_PUBLIC_API_BASE` to the same URL with `/functions/v1` appended. Then run:

```bash
npm ci
npm run dev
```

Open `http://localhost:3000`. For production build and deployment instructions, see the [web app guide](./customer-pwa/README.md).

### 3. Run the Android app

Open `admin-android/` in Android Studio with JDK 17 and the Android SDK installed. Copy `local.properties.example` to `local.properties` and set `SUPABASE_URL` and `SUPABASE_ANON_KEY`. Allow `qrdine://auth/callback` in Supabase Auth for email confirmation and password recovery.

From `admin-android/`, run the unit tests and build a debug APK:

```bash
./gradlew testDebugUnitTest assembleDebug
```

See the [Android guide](./admin-android/README.md) for account setup and optional push notifications.

## Deployment notes

- QR ordering uses signed table links and scoped guest sessions. Deploy `order-cancel` alongside the other guest Edge Functions to enable pending QR order cancellation.
- Online ordering uses the `online-restaurants` and `online-menu` Edge Functions. Customers can order from restaurants with platform approval and online service enabled.
- Supabase enforces permissions, order pricing, stock, and discounts. Use the public anon or publishable key in both clients. Keep the service-role key, QR signing secret, and Firebase service credentials on the backend.
- Firebase Cloud Messaging is optional for Android and browser alerts.
