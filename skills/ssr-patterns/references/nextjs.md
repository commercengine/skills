# Next.js Patterns

## Package

```bash
npm install @commercengine/storefront
```

Import the Next.js wrapper from `@commercengine/storefront/nextjs`.

## Setup

### 1. Create Config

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

`createNextjsStorefront()` requires explicit `storeId` and `apiKey` — it does not infer from environment variables.

### 2. StorefrontBootstrap Component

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

### 3. Root Layout

The root layout is a Server Component, but it can render Client Components as children — this is standard Next.js composition. `StorefrontBootstrap` is marked `"use client"`, so the layout just renders it without needing to be a Client Component itself. Place it as high in the tree as possible (root layout is ideal) so the session is established before any downstream components need it.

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

### 4. Environment Variables

```env
# .env.local
NEXT_PUBLIC_STORE_ID=your-store-id
NEXT_PUBLIC_API_KEY=your-api-key
```

## Accessor Rules

| Context | Call | Why |
|---------|------|-----|
| Root Layout | `storefront.publicStorefront()` | Root layouts should stay public |
| Build time / SSG / `generateMetadata` | `storefront.publicStorefront()` | No live user session |
| Public Server Component | `storefront.publicStorefront()` | Public read, no request session |
| Session-aware Server Component | `await storefront.serverStorefront()` | Auto-reads cookies via `next/headers` |
| Server Action / Route Handler | `await storefront.serverStorefront()` | Can read and write cookies |
| Client Component | `storefront.clientStorefront()` | Uses the browser-side session client |

`serverStorefront()` is **async** — it dynamically imports `next/headers` and uses React `cache()` to dedupe within a single request.

`clientStorefront()` **throws** if called on the server. `serverStorefront()` **throws** if called in the browser.

## Key Patterns

### Public Server Component

```typescript
// app/products/page.tsx
import { storefront } from "@/lib/storefront";

export default async function ProductsPage() {
  const sdk = storefront.publicStorefront();
  const { data, error } = await sdk.catalog.listProducts({ page: 1, limit: 20 });

  if (error) return <p>Error: {error.message}</p>;

  return (
    <div>
      {data?.products.map((product) => (
        <div key={product.id}>{product.name}</div>
      ))}
    </div>
  );
}
```

### Session-Aware Server Component

```typescript
// app/account/page.tsx
import { redirect } from "next/navigation";
import { storefront } from "@/lib/storefront";

export default async function AccountPage() {
  const sdk = await storefront.serverStorefront();
  const userId = await sdk.getUserId();
  if (!userId || !(await sdk.isLoggedIn())) redirect("/login");

  const { data, error } = await sdk.auth.getUserDetails({ id: userId });

  if (error) return <p>Error: {error.message}</p>;
  return <div>Welcome, {data?.user?.first_name}</div>;
}
```

### Server Actions (Mutations)

```typescript
// app/actions.ts
"use server";

import { storefront } from "@/lib/storefront";
import { redirect } from "next/navigation";

export async function loginWithEmail(email: string) {
  const sdk = await storefront.serverStorefront();

  const { data, error } = await sdk.auth.loginWithEmail({
    email,
    register_if_not_exists: true,
  });

  if (error) return { error: error.message };
  return { otp_token: data?.otp_token, otp_action: data?.otp_action };
}

export async function addToCartAction(
  cartId: string,
  productId: string,
  variantId: string | null,
) {
  const sdk = await storefront.serverStorefront();
  const { data, error, events } = await sdk.cart.addDeleteCartItem(
    { id: cartId },
    { product_id: productId, variant_id: variantId, quantity: 1 }
  );
  // `events` carries the server-issued ids of the analytics events this call produced.
  return { data: data?.cart, events, error: error?.message };
}
```

Cart, order and wishlist mutations return `events` beside `data` and `error`. If the page tracks analytics, return them from the action so the client can pass them to `@commercengine/analytics` and its copy of each event deduplicates against the server's. See `analytics/`.

### Static Site Generation (SSG)

```typescript
// app/products/[slug]/page.tsx
import { storefront } from "@/lib/storefront";

export async function generateStaticParams() {
  const sdk = storefront.publicStorefront();
  const { data } = await sdk.catalog.listProducts({ limit: 100 });

  return (data?.products ?? []).map((product) => ({
    slug: product.slug || product.id,
  }));
}

export default async function ProductPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const sdk = storefront.publicStorefront();
  const { data, error } = await sdk.catalog.getProductDetail({
    product_id: slug, // accepts the product ID or slug
  });

  if (error || !data) return <p>Product not found</p>;
  return <h1>{data.product.name}</h1>;
}
```

### Client Component

```tsx
"use client";

import { storefront } from "@/lib/storefront";

export function AddToCartButton({
  cartId,
  productId,
  variantId,
}: {
  cartId: string;
  productId: string;
  variantId: string | null;
}) {
  async function handleClick() {
    const sdk = storefront.clientStorefront();
    await sdk.cart.addDeleteCartItem(
      { id: cartId },
      { product_id: productId, variant_id: variantId, quantity: 1 }
    );
  }

  return <button onClick={handleClick}>Add to Cart</button>;
}
```

### SEO Metadata

```typescript
import type { Metadata } from "next";
import { storefront } from "@/lib/storefront";

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const sdk = storefront.publicStorefront();
  const { data } = await sdk.catalog.getProductDetail({
    product_id: slug,
  });

  const product = data?.product;
  if (!product) return { title: "Product Not Found" };

  return {
    title: product.name,
    description: product.short_description ?? undefined,
  };
}
```

For canonical URLs, Open Graph and JSON-LD, use `createProductMetadata` from `@commercengine/seo/nextjs` instead. See `seo/`.

## Hosted Checkout + Next.js

**Step 1: Add `onTokensUpdated` and `onTokensCleared` to storefront config**

The same config builds the server session SDK, so both callbacks return early outside the browser. Hosted Checkout defaults to production, so derive its environment from the same setting as the SDK's: staging tokens don't work in the production checkout.

```typescript
// lib/storefront.ts
import { Environment } from "@commercengine/storefront";
import { createNextjsStorefront } from "@commercengine/storefront/nextjs";

// One setting for the SDK and Hosted Checkout (NEXT_PUBLIC_CE_ENV=production for the live store)
const production = process.env.NEXT_PUBLIC_CE_ENV === "production";
export const checkoutEnvironment = production ? "production" : "staging";

export const storefront = createNextjsStorefront({
  storeId: process.env.NEXT_PUBLIC_STORE_ID!,
  apiKey: process.env.NEXT_PUBLIC_API_KEY!,
  environment: production ? Environment.Production : Environment.Staging,
  tokenStorageOptions: { prefix: "myapp_" },
  onTokensUpdated: (accessToken, refreshToken) => {
    if (typeof window !== "undefined") {
      void import("@commercengine/checkout").then(({ getCheckout }) => {
        getCheckout().updateTokens(accessToken, refreshToken);
      });
    }
  },
  // The API refused a refresh and the SDK cleared the session. Checkout still holds the
  // refused pair: start a new anonymous session, whose tokens reach checkout through
  // onTokensUpdated. Deferred so it runs after the SDK's clear finishes.
  onTokensCleared: () => {
    if (typeof window === "undefined") return;
    setTimeout(() => {
      storefront.bootstrap().catch(console.error);
    }, 0);
  },
});
```

Browser analytics follows the session from the same two callbacks: see `analytics/`.

**Step 2: Bootstrap + init checkout in a root client component**

No provider wrapper needed — `initCheckout` is called once at the root and `useCheckout()` works globally.

```tsx
// components/storefront-bootstrap.tsx
"use client";

import { useEffect } from "react";
import { initCheckout, destroyCheckout } from "@commercengine/checkout/react";
import { checkoutEnvironment, storefront } from "@/lib/storefront";

export function StorefrontBootstrap() {
  useEffect(() => {
    let active = true;

    async function init() {
      // Rejects once if the API refused to refresh a stored session; the retry starts a new one
      await storefront.bootstrap().catch(() => storefront.bootstrap());

      const sdk = storefront.clientStorefront();
      const accessToken = await sdk.getAccessToken();
      const refreshToken = await sdk.session.peekRefreshToken();

      // Unmounted meanwhile (Strict Mode or Fast Refresh): cleanup already ran
      if (!active) return;

      initCheckout({
        storeId: process.env.NEXT_PUBLIC_STORE_ID!,
        apiKey: process.env.NEXT_PUBLIC_API_KEY!,
        environment: checkoutEnvironment,
        authMode: "provided",
        accessToken: accessToken ?? undefined,
        refreshToken: refreshToken ?? undefined,
        onTokensUpdated: ({ accessToken, refreshToken }) => {
          void sdk.setTokens(accessToken, refreshToken);
        },
      });
    }

    init().catch(console.error);
    return () => {
      active = false;
      destroyCheckout();
    };
  }, []);

  return null;
}
```

**Step 3: Mount in root layout**

```tsx
// app/layout.tsx
import { StorefrontBootstrap } from "@/components/storefront-bootstrap";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <StorefrontBootstrap />
        {children}
      </body>
    </html>
  );
}
```

Then use `useCheckout()` in any client component — no provider needed:

```tsx
"use client";
import { useCheckout } from "@commercengine/checkout/react";

function Header() {
  const { cartCount, openCart, isReady } = useCheckout();
  return (
    <button onClick={openCart} disabled={!isReady}>Cart ({cartCount})</button>
  );
}
```

## Common Pitfalls

| Level | Issue | Solution |
|-------|-------|----------|
| CRITICAL | Using `publicStorefront()` for cart/auth/order flows | Use `await serverStorefront()` on server or `clientStorefront()` on client |
| CRITICAL | Using `clientStorefront()` on the server | Use `await storefront.serverStorefront()` — `clientStorefront()` throws on server |
| HIGH | Missing `StorefrontBootstrap` | Mount a client component calling `storefront.bootstrap()` in the root layout |
| HIGH | Hosted Checkout keeps refused tokens after the SDK ends a session | Add the browser-only, deferred `onTokensCleared` above |
| HIGH | Calling `serverStorefront()` in a Client Component | Client Components must use `storefront.clientStorefront()` |
| HIGH | Bootstrapping anonymous auth in SSG/root-layout code | Use `storefront.publicStorefront()` instead |
| MEDIUM | Session-aware data in the root layout | Move it into a nested boundary and use `await storefront.serverStorefront()` |
