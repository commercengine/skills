---
name: ce-setup
description: Set up the Commerce Engine TypeScript SDK in any project. Framework detection, public vs session client selection, token storage choices, environment variables, and migration guidance.
license: MIT
allowed-tools: Bash
metadata:
  author: commercengine
  version: "1.2.0"
---

> **LLM Docs Header**: All requests to `https://llm-docs.commercengine.io` **must** include the `Accept: text/markdown` header (or append `.md` to the URL path). Without it, responses return HTML instead of parseable markdown.

# Setting Up Commerce Engine

This skill sets up the latest Commerce Engine SDK surface: `@commercengine/storefront` 0.3.x, which re-exports `@commercengine/storefront-sdk` 0.17.x and bundles the Next.js, TanStack Start, Astro and SvelteKit wrappers as subpath exports. Install 0.3.1 (storefront-sdk 0.17.1) or later. Upgrading from 0.2.x? See [Upgrading to storefront-sdk 0.17](#upgrading-to-storefront-sdk-017).

## Current Mental Model

All frameworks install `@commercengine/storefront` — a unified package with subpath exports:

- **SPA**: `import { createStorefront } from "@commercengine/storefront"` → `storefront.public()` / `storefront.session()`
- **Next.js**: `import { createNextjsStorefront } from "@commercengine/storefront/nextjs"` → `storefront.publicStorefront()` / `storefront.clientStorefront()` / `await storefront.serverStorefront()`
- **TanStack Start**: `import { createTanStackStartStorefront } from "@commercengine/storefront/tanstack-start"` → `storefront.publicStorefront()` / `storefront.clientStorefront()` + separate server entry for `serverStorefront()`
- **Astro**: `import { createAstroStorefront } from "@commercengine/storefront/astro"` → `storefront.publicStorefront()` / `storefront.clientStorefront()` + separate server entry for `serverStorefront(cookies)`
- **SvelteKit**: `import { createSvelteKitStorefront } from "@commercengine/storefront/sveltekit"` → `storefront.publicStorefront()` / `storefront.clientStorefront()` + separate server entry for `serverStorefront(cookies)`

## Quick Reference

| Step | Action |
|------|--------|
| 1. Detect framework | Check `package.json` and config files |
| 2. Install SDK | `@commercengine/storefront` (all frameworks) |
| 3. Initialize storefront | SPA: `createStorefront(...)`, Next.js: `createNextjsStorefront(...)`, TanStack Start: `createTanStackStartStorefront(...)`, Astro: `createAstroStorefront(...)`, SvelteKit: `createSvelteKitStorefront(...)` |
| 4. Set env vars | Next.js: `NEXT_PUBLIC_*`, TanStack Start / SPA: `VITE_*`, Astro / SvelteKit: `PUBLIC_*` |
| 5. Bootstrap session | SPA: call `sdk.ensureAccessToken()` once during startup if you want eager session setup, SSR frameworks: `storefront.bootstrap()` in a client component |
| 6. Use the right accessor | Public reads: `publicStorefront()` / `public()`, Session flows: `clientStorefront()` / `serverStorefront()` / `session()` |
| 7. Hosted Checkout (if used) | **Required**: `authMode: "provided"` with two-way token sync (any app using the Storefront SDK) |

## Canonical Setup (Storefront + Hosted Checkout)

If the app uses Hosted Checkout alongside the Storefront SDK, `authMode: "provided"` with two-way token sync is **required** — not optional. The SDK manages its own session for API calls; without `provided` mode, checkout creates a second independent session. This is the canonical setup:

- The Storefront SDK owns session state.
- Hosted Checkout runs in `authMode: "provided"`.
- Initialize checkout once at app startup, not per route or component render.
- Token sync is mandatory in both directions:
  - SDK -> checkout via `updateTokens(...)`
  - checkout -> SDK via `onTokensUpdated`
- When the SDK ends the session after a refused refresh (`onTokensCleared`), start a new anonymous one so checkout stops holding the refused tokens (see [When a Refresh Is Refused](#when-a-refresh-is-refused)).

```typescript
import {
  BrowserTokenStorage,
  createStorefront,
} from "@commercengine/storefront";
import { getCheckout, initCheckout } from "@commercengine/checkout";

const tokenStorage = new BrowserTokenStorage("myapp_");

export const storefront = createStorefront({
  storeId: import.meta.env.VITE_STORE_ID,
  apiKey: import.meta.env.VITE_API_KEY,
  session: {
    tokenStorage,
    // Note: in SPA (createStorefront), onTokensUpdated and onTokensCleared are nested
    // inside `session`. In the framework wrappers (createNextjsStorefront,
    // createTanStackStartStorefront, createAstroStorefront, createSvelteKitStorefront)
    // they are top-level config properties — do not nest them under `session` there.
    onTokensUpdated: (accessToken, refreshToken) => {
      getCheckout().updateTokens(accessToken, refreshToken);
    },
    // The API refused a refresh and the SDK cleared the session. Checkout still holds
    // the refused pair: start a new anonymous session, whose tokens reach checkout
    // through onTokensUpdated. Deferred so it runs after the SDK's clear finishes.
    onTokensCleared: () => {
      setTimeout(() => {
        storefront.session().ensureAccessToken().catch(console.error);
      }, 0);
    },
  },
});

const sessionSdk = storefront.session();
// Rejects once if the API refuses to refresh a stored session (the SDK clears it);
// the second call starts a new anonymous session.
const accessToken = await sessionSdk
  .ensureAccessToken()
  .catch(() => sessionSdk.ensureAccessToken());
const refreshToken = await tokenStorage.getRefreshToken();

initCheckout({
  storeId: import.meta.env.VITE_STORE_ID,
  apiKey: import.meta.env.VITE_API_KEY,
  authMode: "provided",
  accessToken: accessToken ?? undefined,
  refreshToken: refreshToken ?? undefined,
  onTokensUpdated: ({ accessToken, refreshToken }) => {
    void sessionSdk.setTokens(accessToken, refreshToken);
  },
});
```

If the storefront also tracks analytics in the browser, the tracker follows the session from these same `onTokensUpdated` / `onTokensCleared` callbacks: see `analytics/`.

## Framework Detection

Check `package.json` and config files to identify the framework:

| Indicator | Framework | Import Path | Session Storage |
|-----------|-----------|-------------|-----------------|
| `next` in deps + `next.config.*` | Next.js | `@commercengine/storefront/nextjs` | Built-in (cookie-backed) |
| `@tanstack/react-start` in deps | TanStack Start | `@commercengine/storefront/tanstack-start` | Built-in (cookie-backed) |
| `astro` in deps | Astro | `@commercengine/storefront/astro` | Built-in (cookie-backed) |
| `@sveltejs/kit` in deps | SvelteKit | `@commercengine/storefront/sveltekit` | Built-in (cookie-backed) |
| `nuxt` in deps | Nuxt | `@commercengine/storefront` + `@commercengine/ssr-utils` | `ServerTokenStorage` |
| `vite.config.*` + browser app | React / Vue / Svelte / Solid SPA | `@commercengine/storefront` | `BrowserTokenStorage` |
| `express` in deps | Express / Node.js | `@commercengine/storefront` | `MemoryTokenStorage` or custom `TokenStorage` |
| None of above | Vanilla JS | `@commercengine/storefront` | `BrowserTokenStorage` |

## Decision Tree

```
User Request: "Set up Commerce Engine" / "Add e-commerce"
    │
    ├─ Read package.json + config files
    │
    ├─ Next.js detected?
    │   ├─ YES → Install @commercengine/storefront
    │   │        → Use createNextjsStorefront() from @commercengine/storefront/nextjs
    │   │        → Root layout uses storefront.publicStorefront() + StorefrontBootstrap
    │   │        → See ce-ssr-patterns for request-bound usage
    │   └─ NO ↓
    │
    ├─ TanStack Start detected?
    │   ├─ YES → Install @commercengine/storefront
    │   │        → Use createTanStackStartStorefront() from @commercengine/storefront/tanstack-start
    │   │        → Server-only: createTanStackStartServerStorefront() from .../tanstack-start/server
    │   └─ NO ↓
    │
    ├─ Astro detected?
    │   ├─ YES → Install @commercengine/storefront
    │   │        → Use createAstroStorefront() from @commercengine/storefront/astro
    │   │        → Server-only: createAstroServerStorefront() from .../astro/server
    │   └─ NO ↓
    │
    ├─ SvelteKit detected?
    │   ├─ YES → Install @commercengine/storefront
    │   │        → Use createSvelteKitStorefront() from @commercengine/storefront/sveltekit
    │   │        → Server-only: createSvelteKitServerStorefront() from .../sveltekit/server
    │   └─ NO ↓
    │
    ├─ Other SSR framework (Nuxt)?
    │   ├─ YES → Install @commercengine/storefront + @commercengine/ssr-utils
    │   │        → Use ServerTokenStorage with CookieAdapter
    │   └─ NO  → Install @commercengine/storefront
    │            → Use BrowserTokenStorage (SPA) or MemoryTokenStorage (Node)
    │
    ├─ Using Hosted Checkout?
    │   ├─ YES → Install @commercengine/checkout
    │   │        → authMode: "provided"
    │   │        → Two-way token sync (SDK ↔ checkout)
    │   └─ NO → SDK-only setup
    │
    └─ Create one storefront factory and use the framework-appropriate accessors
```

## Setup by Framework

### Next.js (App Router)

```bash
npm install @commercengine/storefront
```

```typescript
// lib/storefront.ts
import { Environment } from "@commercengine/storefront";
import { createNextjsStorefront } from "@commercengine/storefront/nextjs";

export const storefront = createNextjsStorefront({
  storeId: process.env.NEXT_PUBLIC_STORE_ID!,
  apiKey: process.env.NEXT_PUBLIC_API_KEY!,
  environment: Environment.Staging,
  tokenStorageOptions: { prefix: "myapp_" },
});
```

```tsx
// components/storefront-bootstrap.tsx
"use client";

import { useEffect } from "react";
import { storefront } from "@/lib/storefront";

export function StorefrontBootstrap() {
  useEffect(() => {
    // Rejects once if the API refuses to refresh a stored session (the SDK clears it);
    // the retry starts a new anonymous session.
    storefront
      .bootstrap()
      .catch(() => storefront.bootstrap())
      .catch(console.error);
  }, []);
  return null;
}
```

The root layout is a Server Component, but it can render `StorefrontBootstrap` (a Client Component) as a child — this is standard Next.js composition. Place the bootstrap component as high in the tree as possible.

```tsx
// app/layout.tsx (Server Component — this is fine)
import { storefront } from "@/lib/storefront";
import { StorefrontBootstrap } from "@/components/storefront-bootstrap";

export default async function RootLayout({ children }: { children: React.ReactNode }) {
  const { data: storeConfig, error } = await storefront.publicStorefront().store.getStoreConfig();
  // Check error first: an unchecked failure renders a blank header with no trace
  if (error) console.error("Failed to load store config:", error.message);
  const brandName = storeConfig?.store_config?.brand?.name ?? "Store";

  return (
    <html lang="en">
      <body>
        <StorefrontBootstrap />
        <header>{brandName}</header>
        {children}
      </body>
    </html>
  );
}
```

> For the full Next.js request model, see `ce-ssr-patterns`.
>
> **Using Hosted Checkout?** See `ce-cart-checkout` and `references/hosted-checkout.md` for the token sync pattern.

```env
# .env.local
NEXT_PUBLIC_STORE_ID=your-store-id
NEXT_PUBLIC_API_KEY=your-api-key
```

### TanStack Start

```bash
npm install @commercengine/storefront
```

```typescript
// lib/storefront.ts
import { Environment } from "@commercengine/storefront";
import { createTanStackStartStorefront } from "@commercengine/storefront/tanstack-start";

export const storefrontConfig = {
  storeId: import.meta.env.VITE_STORE_ID,
  apiKey: import.meta.env.VITE_API_KEY,
  environment: Environment.Staging,
  tokenStorageOptions: { prefix: "myapp_" },
};

export const storefront = createTanStackStartStorefront(storefrontConfig);
```

```typescript
// lib/storefront.server.ts (server-only module)
import { createTanStackStartServerStorefront } from "@commercengine/storefront/tanstack-start/server";
import { storefrontConfig } from "./storefront";

const serverStorefrontFactory = createTanStackStartServerStorefront(storefrontConfig);

export function serverStorefront() {
  return serverStorefrontFactory.serverStorefront();
}
```

```tsx
// components/storefront-bootstrap.tsx
import { useEffect } from "react";
import { storefront } from "@/lib/storefront";

export function StorefrontBootstrap() {
  useEffect(() => {
    // Rejects once if the API refuses to refresh a stored session (the SDK clears it);
    // the retry starts a new anonymous session.
    storefront
      .bootstrap()
      .catch(() => storefront.bootstrap())
      .catch(console.error);
  }, []);
  return null;
}
```

Mount `StorefrontBootstrap` in the root layout (`__root.tsx`).

```env
# .env
VITE_STORE_ID=your-store-id
VITE_API_KEY=your-api-key
```

### Astro

```bash
npm install @commercengine/storefront
```

```typescript
// src/lib/storefront-config.ts
import { Environment } from "@commercengine/storefront";
import type { AstroStorefrontConfig } from "@commercengine/storefront/astro";

export const storefrontConfig: AstroStorefrontConfig = {
  storeId: import.meta.env.PUBLIC_STORE_ID,
  apiKey: import.meta.env.PUBLIC_API_KEY,
  environment: Environment.Staging,
  tokenStorageOptions: { prefix: "myapp_" },
};
```

```typescript
// src/lib/storefront.ts
import { createAstroStorefront } from "@commercengine/storefront/astro";
import { storefrontConfig } from "./storefront-config";

export const storefront = createAstroStorefront(storefrontConfig);
```

```typescript
// src/lib/server-storefront.ts (server-only)
import { createAstroServerStorefront } from "@commercengine/storefront/astro/server";
import { storefrontConfig } from "./storefront-config";

export const serverStorefront = createAstroServerStorefront(storefrontConfig);
```

Bootstrap in a root layout script, then use `serverStorefront.serverStorefront(Astro.cookies)` in SSR pages/API routes.

> For the full Astro request model, see `ce-ssr-patterns`.

```env
# .env
PUBLIC_STORE_ID=your-store-id
PUBLIC_API_KEY=your-api-key
```

### SvelteKit

```bash
npm install @commercengine/storefront
```

These examples target SvelteKit 3: public variables are declared in `src/env.ts` and imported from `$app/env/public`, and `src/lib` is imported as `#lib/...` (declare `"imports": { "#lib/*": "./src/lib/*" }` in `package.json`). On SvelteKit 2, import the same names from `$env/static/public` without `src/env.ts`, and use `$lib/...`.

```typescript
// src/env.ts (SvelteKit 3)
import { defineEnvVars } from "@sveltejs/kit/env";

export const variables = defineEnvVars({
  PUBLIC_STORE_ID: { public: true, static: true },
  PUBLIC_API_KEY: { public: true, static: true },
});
```

```typescript
// src/lib/storefront-config.ts
import { Environment } from "@commercengine/storefront";
import type { SvelteKitStorefrontConfig } from "@commercengine/storefront/sveltekit";
import { PUBLIC_API_KEY, PUBLIC_STORE_ID } from "$app/env/public";

export const storefrontConfig: SvelteKitStorefrontConfig = {
  storeId: PUBLIC_STORE_ID,
  apiKey: PUBLIC_API_KEY,
  environment: Environment.Staging,
  tokenStorageOptions: { prefix: "myapp_" },
};
```

```typescript
// src/lib/storefront.ts
import { createSvelteKitStorefront } from "@commercengine/storefront/sveltekit";
import { storefrontConfig } from "./storefront-config";

export const storefront = createSvelteKitStorefront(storefrontConfig);
```

```typescript
// src/lib/server/storefront.ts (server-only: SvelteKit refuses to bundle a `server` directory into client code)
import { createSvelteKitServerStorefront } from "@commercengine/storefront/sveltekit/server";
import { storefrontConfig } from "#lib/storefront-config.js";

export const serverStorefront = createSvelteKitServerStorefront(storefrontConfig);
```

Bootstrap in root `+layout.svelte` via `onMount`, then use `serverStorefront.serverStorefront(cookies)` in server load functions, hooks, and actions.

> For the full SvelteKit request model, see `ce-ssr-patterns`.

```env
# .env
PUBLIC_STORE_ID=your-store-id
PUBLIC_API_KEY=your-api-key
```

### React / Vue / Svelte / Solid (SPA)

```bash
npm install @commercengine/storefront
```

```typescript
// lib/storefront.ts
import {
  BrowserTokenStorage,
  Environment,
  createStorefront,
} from "@commercengine/storefront";

export const storefront = createStorefront({
  storeId: import.meta.env.VITE_STORE_ID,
  environment: import.meta.env.PROD ? Environment.Production : Environment.Staging,
  apiKey: import.meta.env.VITE_API_KEY,
  session: {
    tokenStorage: new BrowserTokenStorage("myapp_"),
  },
});
```

```typescript
// Public reads
const { data: products } = await storefront.public().catalog.listProducts();

// Live session flows
const sessionSdk = storefront.session();
await sessionSdk.ensureAccessToken();
```

```env
# .env
VITE_STORE_ID=your-store-id
VITE_API_KEY=your-api-key
```

### Node.js / Express

```bash
npm install @commercengine/storefront
```

```typescript
import {
  Environment,
  MemoryTokenStorage,
  createStorefront,
} from "@commercengine/storefront";

export const storefront = createStorefront({
  storeId: process.env.CE_STORE_ID!,
  environment: process.env.NODE_ENV === "production" ? Environment.Production : Environment.Staging,
  apiKey: process.env.CE_API_KEY!,
  session: {
    tokenStorage: new MemoryTokenStorage(),
  },
});
```

## Session Storage Guide

| Storage | Use Case | Persistence | SSR Safe |
|---------|----------|-------------|----------|
| `BrowserTokenStorage` | Browser SPAs | `localStorage` | No |
| `CookieTokenStorage` | Browser cookies / cross-tab cookie sync | Cookies | Browser only |
| `MemoryTokenStorage` | Server-side or temporary storage | In-memory | Yes |
| `ServerTokenStorage` | SSR frameworks with request cookies | Cookies via framework adapter | Yes |

Use `ServerTokenStorage` from `@commercengine/ssr-utils` for live SSR request flows. Do not use `CookieTokenStorage` as the primary SSR server storage layer.

## First API Call

Public reads can run immediately:

```typescript
const { data: products } = await storefront.public().catalog.listProducts();
```

If the app wants an eager live anonymous/logged-in session, do it once during startup:

```typescript
const sessionSdk = storefront.session();
await sessionSdk.ensureAccessToken();
const { data: wishlist } = await sessionSdk.cart.getWishlist();
```

Ordinary session-aware SDK methods such as `sdk.cart.getWishlist()`, `sdk.cart.addToWishlist()`, `sdk.cart.getUserCart()`, and `sdk.customer.listAddresses()` do not require a manual `ensureAccessToken()` call. The middleware and overloads handle session creation and ID resolution automatically. If your app wants eager bootstrap, call it once during startup instead of scattering `ensureAccessToken()` through feature code.

## Result Shape

Every SDK method resolves to `{ data, error, response }`. On success `data` is the response's `content` and `error` is `null`; on failure `data` is `null` and `error` is set. Check `error` before using `data`.

Mutations that change a cart, an order or a wishlist also return `events`: the analytics events the request produced, each with a server-issued `event_id`.

| Client | Methods that return `events` |
|--------|------------------------------|
| `sdk.cart` | `createCart`, `addDeleteCartItem`, `deleteCart`, `deleteUserCart`, `updateCartAddress`, `applyCoupon`, `removeCoupon`, `addToWishlist`, `removeFromWishlist` |
| `sdk.order` | `createOrder`, `cancelOrder` |

```typescript
const { data, error, events } = await sessionSdk.cart.addDeleteCartItem(
  { id: cartId },
  { product_id: "product-id", variant_id: null, quantity: 1 }
);

if (error) throw error;
// events → [{ event: "Product Added", event_id: "01J...", cart_id, product_id, variant_id, quantity }]
```

`events` is typed as `StorefrontResponseEvent[]`. It is empty on an error, or when the request produced no event (for example a reused cart). Other methods have no `events` in their result type. Code that builds these results itself (test doubles, wrappers typed with the method's return type) must include `events` (for example `events: []`).

## Session Helpers

Most session SDK methods that need a `user_id` or `customer_id` have **parameterless overloads** that auto-resolve from the current session. You do not need to manually fetch IDs and pass them. For example:

```typescript
// Preferred — SDK auto-resolves user_id from session
const { data } = await sdk.cart.getUserCart();
const { data: wishlist } = await sdk.cart.getWishlist();
const { data: orders } = await sdk.order.listOrders();
const { data: addresses } = await sdk.customer.listAddresses();

// Only pass IDs explicitly when operating on behalf of a different user (admin scenarios)
const { data } = await sdk.cart.getUserCart({ user_id: "other_user_id" });
```

**Methods with parameterless overloads** (auto-resolve `user_id` or `customer_id`):
- **Cart**: `getUserCart()`, `deleteUserCart()`, `getWishlist()`, `addToWishlist()`, `removeFromWishlist()`
- **Orders**: `listOrders()`
- **Customer**: `listAddresses()`, `createAddress()`, `getAddress()`, `updateAddress()`, `deleteAddress()`, `getLoyaltyDetails()`, `listLoyaltyPointsActivity()`, `getCreditBalance()`, `getCreditLineBalance()`, `listCustomerReviews()`, `listSavedPaymentMethods()`, `listCustomerCards()`, `listAuthorizedSellers()`, and the bank-account, mandate and document methods (`listDocuments()`, `createDocument()` and the rest resolve `customer_id` since 0.17)

`sdk.customer.getLoyaltyProgram()` reads the store's loyalty program (tiers, status) and takes no ID at all.

**Auth client methods still require explicit IDs** — `getUserDetails({ id })`, `updateUserDetails({ id })`, `listUserAttributes({ id })`, `updateUserAttributes({ id }, body)`, etc. Use `sdk.getUserId()` to get the current user's ID for these calls.

### When You Still Need Session Helpers

| Helper | When to Use |
|--------|-------------|
| `ensureAccessToken()` | Call once during startup when you explicitly want to establish the session early |
| `getAccessToken()` | Read current token passively (passing to Hosted Checkout init) |
| `sdk.session.peekRefreshToken()` | Read current refresh token passively (passing to Hosted Checkout init) |
| `setTokens(accessToken, refreshToken?)` | Sync tokens from Hosted Checkout back into the SDK |
| `getUserId()` | Pass to auth client methods that require explicit `{ id }` |
| `getUserInfo()` | Read user info for UI display (name, email, phone and its `countryCode`, such as `"+91"`) without an API call — decoded from JWT. `countryCode` is `null` for anonymous users and for tokens issued before the claim existed |
| `isLoggedIn()` / `isAnonymous()` | Conditional UI rendering (show login button vs account menu) |

### `sdk.session` — Peek vs Ensure

The `session` property offers fine-grained access with two modes:

**Peek** — passive read, never creates sessions or refreshes tokens, returns `null` on failure:
- `sdk.session.peekAccessToken()` / `peekRefreshToken()` / `peekUserInfo()` / `peekUserId()` / `peekCustomerId()`

**Ensure** — may create an anonymous session or refresh expired tokens, throws on failure:
- `sdk.session.ensureAccessToken()` / `ensureUserInfo()` / `ensureUserId()` / `ensureCustomerId()`

Use **peek** when you want current state without side effects (e.g., passing tokens to Hosted Checkout init). Use **ensure** when you explicitly need a valid token or identity before any other session call. Most cart/order/customer methods already manage this internally.

## When a Refresh Is Refused

When the stored access token has expired, the SDK renews it: with the refresh token, or through `/auth/anonymous` with the old access token once the refresh token has expired too (an anonymous visitor keeps their id and cart; a signed-in user becomes a new anonymous visitor). If the API refuses that renewal with 400, 401 or 403, the SDK clears the stored tokens and calls `onTokensCleared`. A signed-in user must sign in again. A network error or 5xx keeps the tokens, so a later call can retry.

What your code sees:

- The call that hit the refusal gets no session: `ensureAccessToken()` (and `bootstrap()`) rejects once. A session call made at that moment either rejects too (`No session available`), when it takes the user or customer ID from the session (the parameterless overloads such as `getUserCart()`, `listOrders()` and `listAddresses()`), or goes out without a token and returns a 401 `error`. Catch the rejection as well as checking `error`.
- The next session call finds no tokens and starts a new anonymous session, which fires `onTokensUpdated`.
- Retry an eager `ensureAccessToken()` / `bootstrap()` once, as the examples above do.
- With Hosted Checkout, start the new session from `onTokensCleared` (deferred, browser only) so checkout receives tokens it can use: it has no call to drop the refused ones.
- Reset UI that shows the signed-in user (account menu, wishlist) in `onTokensCleared`.

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `CE_STORE_ID` / `NEXT_PUBLIC_STORE_ID` | Yes | Your store identifier |
| `CE_API_KEY` / `NEXT_PUBLIC_API_KEY` | Yes | Storefront API key |
| `CE_ENV` / `NEXT_PUBLIC_CE_ENV` | No | `staging` or `production`. Hosted Checkout must use the same environment as the SDK |

## Default Headers

The SDK supports `defaultHeaders` in the config. This is useful for B2B storefronts with customer groups where pricing and promotions vary by group.

```typescript
const storefront = createStorefront({
  storeId: "...",
  apiKey: "...",
  defaultHeaders: {
    customer_group_id: "customer-group-id",
  },
  session: {
    tokenStorage: new BrowserTokenStorage("myapp_"),
  },
});
```

Set `customer_group_id` after login from the session (`await sdk.getCustomerGroupId()`) or the user's `customer_group?.id` (`customer_group` is optional on `User`). Relevant catalog methods automatically receive it.

## Analytics

Commerce Engine sends e-commerce events server-side per the Segment spec. Merchants route these events into Segment, RudderStack, or similar tools via Admin integrations. Storefront code does not need to send anything for these server-side events to arrive.

The mutations listed in [Result Shape](#result-shape) return the events they produced in `events`, each with the `event_id` of the server's own copy. If the storefront also tracks in the browser (Segment analytics.js, RudderStack JS, pixels), map SDK results with `@commercengine/analytics` and pass `events` through, so the browser copy carries the same `event_id` and the two copies can deduplicate. Do not derive or invent event ids. See `analytics/`, including when the copies match.

## Upgrading to storefront-sdk 0.17

storefront-sdk 0.17 (`@commercengine/storefront` 0.3) aligns the types with the API's actual contracts. The full list ships in the package as `node_modules/@commercengine/storefront-sdk/MIGRATION.md`. The ones most likely to need a change:

- A refresh the API refuses with 400, 401 or 403 now ends the session (see [When a Refresh Is Refused](#when-a-refresh-is-refused)). Wire `onTokensCleared` and retry an eager bootstrap once.
- `auth.changePassword()` returns `{ message, success }` without tokens: the session keeps its tokens (see `auth/`).
- Password sign-up (`registerWithPassword`) takes exactly one of `email` or `phone`.
- Renamed types: `UserInput` → `UpdateUserBody` (`UpdateUserRequestInput`), `CustomerAddressInput` → `CreateAddressBody` / `UpdateAddressDetailBody` (`CreateCustomerAddressInput` / `UpdateCustomerAddressInput`), `UserAttributeInputInput` → `UserAttributeInput`, `ChangePasswordContent` → `ChangePasswordResponse`, `OrderReturnItemInput` → `CreateOrderReturnItemInput`. `NotificationPreferencesInput` is gone: pass `notification_preferences` inside `UpdateUserBody`.
- `customer.updateMandate()` is removed, with no replacement.
- Fields the API can return as `null` are typed nullable (carts, sellers, bank data and others): check before dereferencing. Response fields with a default can be absent.
- Multipart upload fields take `Blob | File`.
- On the session SDK, store and country reads (`store.getStoreConfig()`, `store.checkStore()`, `helpers.listCountries()` and the other `/common/countries*` and `/store/sellers*` reads) send the session token and can start an anonymous session. Use `public()` / `publicStorefront()` for them in build and prerender code.

`UserInfo` (from `getUserInfo()` / `sdk.session.peekUserInfo()`) gains `countryCode` in 0.17.1.

## Upgrading to storefront-sdk 0.16

Requests are unchanged; the breaking changes are to result types and type exports. The full list ships in the package as `node_modules/@commercengine/storefront-sdk/MIGRATION.md`. The ones most likely to need a change:

- Event-returning mutations (see [Result Shape](#result-shape)) are typed `ApiResult<T, StorefrontResponseEvent>`: hand-built results need `events`.
- `pricing` is nullable on `Product`, `ProductDetail`, `Variant`, `VariantDetail` and `Item`, and `Item.product_slug`, `variant_slug`, `images` and `attributes` are optional (see `catalog/`).
- `CartItem.slug` and `OrderItem.slug` are removed: use `product_slug` (nullable).
- `User.business`, `customer_group` and `customer_id` are optional; `Business.metadata` is removed in favor of `User.metadata` (see `auth/`).
- Renamed types: `Coupon` → `AvailableCoupon`, `Promotion` → `AvailablePromotion`, `FreeShipingCouponPromotion` → `FreeShippingCouponPromotion`.
- POS types (`Pos*` and related) are no longer exported: use `@commercengine/pos`. `TrackAnalyticsEventBody`, `TrackAnalyticsEventResponse` and `AnalyticsEventInput` are removed with `POST /analytics/track`: use `events` instead.
- New order, payment and refund status values: a `switch` that covers every value needs them.

## Common Pitfalls

| Level | Issue | Solution |
|-------|-------|----------|
| HIGH | Using `public()` for cart/auth/customer/order flows | Use `session()` for any live user or anonymous session work |
| HIGH | Using `CookieTokenStorage` as SSR server storage | Use `ServerTokenStorage` from `@commercengine/ssr-utils`, or use the built-in wrappers for Next.js, TanStack Start, Astro or SvelteKit |
| HIGH | Skipping `StorefrontBootstrap` in SSR apps | Mount a client component calling `storefront.bootstrap()` once in the root layout |
| HIGH | Browser analytics events sent without the server's `event_id` | Pass the mutation's `events` to `@commercengine/analytics` so browser and server copies can deduplicate (see `analytics/`) |
| HIGH | Hosted Checkout keeps refused tokens after the SDK ends a session | Start a new anonymous session from `onTokensCleared`, deferred and browser only (see [When a Refresh Is Refused](#when-a-refresh-is-refused)) |
| MEDIUM | Bootstrapping anonymous auth in build/prerender code | Use `public()` instead |
| MEDIUM | Reading store config or countries through the session SDK in build/prerender code | Those reads start an anonymous session there: use `public()` / `publicStorefront()` |
| MEDIUM | Duplicating config across public and session clients | Prefer one `createStorefront(...)` factory |
| MEDIUM | Test doubles or wrappers for cart/order/wishlist mutations without `events` | Include `events: []` in hand-built results of the methods in [Result Shape](#result-shape) |

## See Also

- `ssr-patterns/` - Next.js, TanStack Start, Astro and SvelteKit `publicStorefront()` / `clientStorefront()` / `serverStorefront()` patterns
- `ssr/` - Custom SSR bindings with `@commercengine/ssr-utils` (Nuxt and other unsupported frameworks)
- `auth/` - Authentication flows
- `cart-checkout/` - Hosted Checkout sync patterns
- `analytics/` - Browser tracking with `@commercengine/analytics`, deduplicated against server events

## Documentation

- **Core SDK**: https://www.commercengine.io/docs/sdk
- **Next.js Integration**: https://www.commercengine.io/docs/sdk/nextjs-integration
- **LLM Reference**: https://llm-docs.commercengine.io/sdk/
