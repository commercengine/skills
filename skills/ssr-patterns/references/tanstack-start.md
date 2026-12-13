# TanStack Start Patterns

## Package

```bash
npm install @commercengine/storefront
```

Import the TanStack Start wrapper from `@commercengine/storefront/tanstack-start`. Server-only code uses a separate entry at `@commercengine/storefront/tanstack-start/server`.

## Setup

### 1. Create Storefront Config (Universal)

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

### 2. Create Server Storefront (Server-Only Module)

```typescript
// lib/storefront.server.ts
import { createTanStackStartServerStorefront } from "@commercengine/storefront/tanstack-start/server";
import { storefrontConfig } from "./storefront";

const factory = createTanStackStartServerStorefront(storefrontConfig);

export function serverStorefront() {
  return factory.serverStorefront();
}
```

The `.server.ts` suffix ensures TanStack Start tree-shakes this out of the client bundle. The `createTanStackStartServerStorefront` import from `.../tanstack-start/server` includes a `server-only` guard.

### 3. StorefrontBootstrap Component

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

### 4. Root Layout

```tsx
// routes/__root.tsx
import { createRootRoute, HeadContent, Outlet, Scripts } from "@tanstack/react-router";
import { StorefrontBootstrap } from "@/components/storefront-bootstrap";

export const Route = createRootRoute({
  component: RootComponent,
});

function RootComponent() {
  return (
    <html lang="en">
      <head>
        <HeadContent />
      </head>
      <body>
        <StorefrontBootstrap />
        <Outlet />
        <Scripts />
      </body>
    </html>
  );
}
```

`<HeadContent />` renders the routes' `head` metadata, and `<Scripts />` loads the client bundle. Without `<Scripts />` the page never hydrates, so the bootstrap `useEffect` never runs.

### 5. Environment Variables

```env
# .env
VITE_STORE_ID=your-store-id
VITE_API_KEY=your-api-key
```

## Accessor Rules

**Pre-render catalog pages** for SEO and fast initial loads using route loaders with `publicStorefront()`. Once the app is hydrated, **client-side fetching is equally fast and much less complex** — use it for all subsequent navigation and interactions. Server functions are optional; the SDK talks to a public API with no secrets to protect.

| Context | What to Use | Import From |
|---------|-------------|-------------|
| Client-side public reads (catalog, categories) | `storefront.publicStorefront()` | `lib/storefront` |
| Client-side session flows (cart, wishlist, account) | `storefront.clientStorefront()` | `lib/storefront` |
| Client bootstrap | `storefront.bootstrap()` | `lib/storefront` |
| Route loaders / pre-rendering (optional) | `storefront.publicStorefront()` | `lib/storefront` |
| Server functions — public reads (optional) | `storefront.publicStorefront()` | `lib/storefront` |
| Server functions — session-bound (optional) | `serverStorefront()` | `lib/storefront.server` |

**Key distinction from Next.js**: TanStack Start's app-local `serverStorefront()` is **synchronous** (returns `SessionStorefrontSDK` directly), while Next.js's is async (`Promise<SessionStorefrontSDK>`). The server cookie adapter is wired internally via TanStack Start's `getCookie`/`setCookie`/`deleteCookie`.

## Key Patterns

### Route Loaders (Pre-rendering & SEO)

Use route loaders with `publicStorefront()` to pre-render catalog pages for SEO and fast initial loads:

```typescript
// routes/index.tsx
import { createFileRoute } from "@tanstack/react-router";
import { storefront } from "@/lib/storefront";

export const Route = createFileRoute("/")({
  loader: async () => {
    const sdk = storefront.publicStorefront();
    const { data, error } = await sdk.catalog.listSkus({ page: 1, limit: 20 });
    if (error) console.error("Failed to load products:", error.message);
    return { products: data?.skus ?? [] };
  },
  component: HomePage,
});

function HomePage() {
  const { products } = Route.useLoaderData();
  return (
    <div>
      {products.map((product) => (
        <div key={product.sku}>{product.variant_name || product.product_name}</div>
      ))}
    </div>
  );
}
```

### Client-Side Fetching (After Hydration)

Once the app is hydrated, client-side fetching is equally fast and much less complex. Use React Query (or any fetching library) with the SDK directly — no server functions needed:

```typescript
// lib/hooks.ts
import { useQuery } from "@tanstack/react-query";
import { storefront } from "@/lib/storefront";

export function useProducts(options: { page?: number; limit?: number } = {}) {
  return useQuery({
    queryKey: ["products", options],
    queryFn: async () => {
      const sdk = storefront.publicStorefront();
      const { data, error } = await sdk.catalog.listProducts({
        page: options.page ?? 1,
        limit: options.limit ?? 20,
      });
      if (error) throw new Error(error.message);
      return data;
    },
  });
}

export function useWishlist() {
  return useQuery({
    queryKey: ["wishlist"],
    queryFn: async () => {
      const sdk = storefront.clientStorefront();
      const { data, error } = await sdk.cart.getWishlist();
      if (error) throw new Error(error.message);
      return data ?? { products: [] };
    },
  });
}
```

Use `publicStorefront()` for catalog reads (no session needed). Use `clientStorefront()` for session-bound operations (cart, wishlist, account). The session-aware overloads resolve `user_id` automatically.

### Server Functions (Optional)

Server functions are not required for most storefront reads. Use them if you want to run logic at the edge or need specific server-side behavior. Keep them thin. (Earlier 1.x releases of TanStack Start named the input step `.inputValidator()`; current releases use `.validator()`.)

```typescript
// lib/server-fns/catalog.ts
import { createServerFn } from "@tanstack/react-start";
import { storefront } from "@/lib/storefront";

export const fetchProducts = createServerFn({ method: "GET" })
  .validator((d: { page?: number; limit?: number } | undefined) => d ?? {})
  .handler(async ({ data }) => {
    const sdk = storefront.publicStorefront();
    const { data: result, error } = await sdk.catalog.listProducts({
      page: data.page ?? 1,
      limit: data.limit ?? 20,
    });
    if (error) throw new Error(error.message);
    return result;
  });

export const fetchProductDetail = createServerFn({ method: "GET" })
  .validator((d: string) => d)
  .handler(async ({ data: slug }) => {
    const sdk = storefront.publicStorefront();
    const { data: result, error } = await sdk.catalog.getProductDetail({
      product_id: slug, // accepts the product ID or slug
    });
    if (error) throw new Error(error.message);
    return result?.product ?? null;
  });

export const fetchCategories = createServerFn({ method: "GET" })
  .handler(async () => {
    const sdk = storefront.publicStorefront();
    const { data, error } = await sdk.catalog.listCategories();
    if (error) throw new Error(error.message);
    return data?.categories ?? [];
  });
```

### Server Functions — Session-Bound (Optional)

For session-bound operations that you want to run server-side (e.g., server-side wishlist mutations), use `serverStorefront()`:

```typescript
// lib/server-fns/wishlist.ts
import { createServerFn } from "@tanstack/react-start";
import { serverStorefront } from "@/lib/storefront.server";

export const fetchWishlist = createServerFn({ method: "GET" })
  .handler(async () => {
    const sdk = serverStorefront();
    const { data, error } = await sdk.cart.getWishlist();
    if (error) throw new Error(error.message);
    return data ?? { products: [] };
  });

export const addToWishlist = createServerFn({ method: "POST" })
  .validator((d: { productId: string; variantId?: string | null }) => d)
  .handler(async ({ data }) => {
    const sdk = serverStorefront();
    const { data: result, error, events } = await sdk.cart.addToWishlist(
      { product_id: data.productId, variant_id: data.variantId ?? null }
    );
    if (error) throw new Error(error.message);
    // Return `events` too if the page tracks analytics (see `analytics/`).
    return { wishlist: result, events };
  });
```

Cart, order and wishlist mutations return `events` beside `data` and `error`: the analytics events the call produced, each with a server-issued `event_id`. A server function that returns only `data` drops them. Return them when the page tracks analytics, so the client can pass them to `@commercengine/analytics` and its copy of each event deduplicates against the server's.

Do not manually call `sdk.getUserId()` or pass `user_id` for ordinary wishlist/cart methods. The session-aware overloads resolve it automatically.

### Head Metadata / SEO

Use `head` in route definitions with `publicStorefront()`:

```typescript
export const Route = createFileRoute("/product/$slug")({
  loader: async ({ params }) => {
    const sdk = storefront.publicStorefront();
    const { data } = await sdk.catalog.getProductDetail({ product_id: params.slug });
    return { product: data?.product ?? null };
  },
  head: ({ loaderData }) => ({
    meta: [
      { title: loaderData?.product?.name ?? "Product Not Found" },
      {
        name: "description",
        content: loaderData?.product?.short_description ?? "",
      },
    ],
  }),
  component: ProductPage,
});
```

For canonical URLs, Open Graph and JSON-LD, build the head with `createTanStackStartProductHead` from `@commercengine/seo/tanstack-start` in the loader. See `seo/`.

### Pre-rendering

Enable pre-rendering in `vite.config.ts`:

```typescript
import { defineConfig } from "vite";
import { tanstackStart } from "@tanstack/react-start/plugin/vite";

export default defineConfig({
  plugins: [
    tanstackStart({
      prerender: {
        enabled: true,
        crawlLinks: true,
        autoStaticPathsDiscovery: true,
        filter: ({ path }) =>
          !path.startsWith("/search") && !path.endsWith(".xml"),
      },
    }),
  ],
});
```

Pre-rendered routes automatically use `publicStorefront()` from route loaders. Dynamic routes (search, user-specific) should be excluded via the `filter`.

## Hosted Checkout + TanStack Start

```typescript
// lib/storefront.ts — add onTokensUpdated, onTokensCleared and checkoutEnvironment
export const storefrontConfig = {
  storeId: import.meta.env.VITE_STORE_ID,
  apiKey: import.meta.env.VITE_API_KEY,
  environment: Environment.Staging,
  tokenStorageOptions: { prefix: "myapp_" },
  // lib/storefront.server.ts builds from this config too, so both callbacks return early on the server.
  onTokensUpdated: (accessToken: string, refreshToken: string) => {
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
};

export const storefront = createTanStackStartStorefront(storefrontConfig);

// Hosted Checkout defaults to production: run it in the SDK's environment
export const checkoutEnvironment =
  storefrontConfig.environment === Environment.Staging ? "staging" : "production";
```

Browser analytics follows the session from the same two callbacks: see `analytics/`.

```tsx
// components/storefront-bootstrap.tsx
import { useEffect } from "react";
import { initCheckout } from "@commercengine/checkout";
import { destroyCheckout } from "@commercengine/checkout/react";
import { checkoutEnvironment, storefront } from "@/lib/storefront";

export function StorefrontBootstrap() {
  useEffect(() => {
    let active = true;

    const init = async () => {
      // Rejects once if the API refused to refresh a stored session; the retry starts a new one
      await storefront.bootstrap().catch(() => storefront.bootstrap());

      const sdk = storefront.clientStorefront();
      const accessToken = await sdk.getAccessToken();
      const refreshToken = await sdk.session.peekRefreshToken();

      // Unmounted meanwhile (Strict Mode or hot reload): cleanup already ran
      if (!active) return;

      initCheckout({
        storeId: import.meta.env.VITE_STORE_ID,
        apiKey: import.meta.env.VITE_API_KEY,
        environment: checkoutEnvironment,
        authMode: "provided",
        accessToken: accessToken ?? undefined,
        refreshToken: refreshToken ?? undefined,
        onTokensUpdated: ({ accessToken, refreshToken }) => {
          void sdk.setTokens(accessToken, refreshToken);
        },
      });
    };
    init().catch(console.error);
    return () => {
      active = false;
      destroyCheckout();
    };
  }, []);
  return null;
}
```

## Cloudflare Workers Note

Cloudflare Workers/workerd doesn't send a `User-Agent` header by default. The CE API requires one. Patch global fetch on the server:

```typescript
// lib/storefront.ts (top of file)
if (typeof window === "undefined") {
  const originalFetch = globalThis.fetch;
  globalThis.fetch = (input: RequestInfo | URL, init?: RequestInit) => {
    // init.headers replaces a Request's own headers, so start from whichever the call sends
    const headers = new Headers(
      init?.headers ?? (input instanceof Request ? input.headers : undefined)
    );
    if (!headers.has("User-Agent")) {
      headers.set("User-Agent", "myapp/1.0");
    }
    return originalFetch(input, { ...init, headers });
  };
}
```

## Common Pitfalls

| Level | Issue | Solution |
|-------|-------|----------|
| CRITICAL | Importing `storefront.server.ts` in client code | Server storefront must only be imported in server functions — use the `.server.ts` file convention |
| CRITICAL | Using `publicStorefront()` for session-bound operations | Use `serverStorefront()` from the server entry for auth/cart/wishlist |
| HIGH | Missing bootstrap in root layout | Mount `StorefrontBootstrap` in `__root.tsx` |
| HIGH | Root route without `<Scripts />` | Render `<HeadContent />` in `<head>` and `<Scripts />` at the end of `<body>`; without them the app never hydrates |
| HIGH | Hosted Checkout keeps refused tokens after the SDK ends a session | Add the browser-only, deferred `onTokensCleared` above |
| HIGH | Using `clientStorefront()` inside a `createServerFn` handler | Server functions run on the server — use `serverStorefront()` |
| MEDIUM | Not excluding dynamic routes from pre-rendering | Add a `filter` in the prerender config to exclude search, user-specific, and API routes |
| MEDIUM | Missing User-Agent on Cloudflare Workers | Patch global fetch to inject User-Agent header |
