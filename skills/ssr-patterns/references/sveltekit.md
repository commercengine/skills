# SvelteKit Patterns

## Package

```bash
npm install @commercengine/storefront
```

Import the SvelteKit wrapper from `@commercengine/storefront/sveltekit`. Server-only code uses a separate entry at `@commercengine/storefront/sveltekit/server`.

The examples target SvelteKit 3 with Svelte 5. SvelteKit 3 removed the `$lib` alias: import `src/lib` through a `#lib` subpath import declared in `package.json`, with the file extension:

```json
{
  "imports": {
    "#lib/*": "./src/lib/*"
  }
}
```

On SvelteKit 2, use `$lib/...` in place of `#lib/....js`, and see the environment note below.

## Setup

### 1. Create Storefront Config (Shared)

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

### 2. Create Client Storefront

```typescript
// src/lib/storefront.ts
import { createSvelteKitStorefront } from "@commercengine/storefront/sveltekit";
import { storefrontConfig } from "./storefront-config";

export const storefront = createSvelteKitStorefront(storefrontConfig);
```

### 3. Create Server Storefront (Server-Only Module)

```typescript
// src/lib/server/storefront.ts
import { createSvelteKitServerStorefront } from "@commercengine/storefront/sveltekit/server";
import { storefrontConfig } from "#lib/storefront-config.js";

export const serverStorefront = createSvelteKitServerStorefront(storefrontConfig);
```

Place this in a `server` directory (here `src/lib/server/`) so SvelteKit enforces that it is never imported into client code. SvelteKit 3 treats any module in a `server` directory, or named `*.server.*`, as server-only and fails the build if client code imports it (SvelteKit 2 enforces this for `src/lib/server/`).

### 4. Bootstrap (Root Layout)

```svelte
<!-- src/routes/+layout.svelte -->
<script lang="ts">
  import type { Snippet } from "svelte";
  import { onMount } from "svelte";
  import { storefront } from "#lib/storefront.js";

  let { children }: { children: Snippet } = $props();

  onMount(() => {
    // Rejects once if the API refuses to refresh a stored session (the SDK clears it);
    // the retry starts a new anonymous session.
    storefront
      .bootstrap()
      .catch(() => storefront.bootstrap())
      .catch(console.error);
  });
</script>

{@render children()}
```

### 5. Environment Variables

SvelteKit 3 generates `$app/env/public` only from the variables declared in `src/env.ts`, so declare both:

```typescript
// src/env.ts
import { defineEnvVars } from "@sveltejs/kit/env";

export const variables = defineEnvVars({
  PUBLIC_STORE_ID: { public: true, static: true, description: "Commerce Engine store id" },
  PUBLIC_API_KEY: { public: true, static: true, description: "Commerce Engine storefront API key" },
});
```

```env
# .env
PUBLIC_STORE_ID=your-store-id
PUBLIC_API_KEY=your-api-key
```

The values are not on `import.meta.env`, which Vite limits to `VITE_` variables. On SvelteKit 2 there is no `src/env.ts`: import the same names from `$env/static/public`, which exports every `PUBLIC_` variable in `.env`. SvelteKit 3 deprecates `$env/static/public` and fills it only from `src/env.ts` declarations too.

## Accessor Rules

| Context | What to Use | Import From |
|---------|-------------|-------------|
| Svelte component public reads | `storefront.publicStorefront()` | `#lib/storefront.js` |
| Svelte component session flows | `storefront.clientStorefront()` | `#lib/storefront.js` |
| Client bootstrap | `storefront.bootstrap()` | `#lib/storefront.js` |
| Server load functions (`+page.server.ts`, `+layout.server.ts`) | `serverStorefront.serverStorefront(cookies)` | `#lib/server/storefront.js` |
| Server hooks (`hooks.server.ts`) | `serverStorefront.serverStorefront(event.cookies)` | `#lib/server/storefront.js` |
| Form actions | `serverStorefront.serverStorefront(cookies)` | `#lib/server/storefront.js` |
| API routes (`+server.ts`) | `serverStorefront.serverStorefront(cookies)` | `#lib/server/storefront.js` |

**Key distinction**: SvelteKit's `serverStorefront()` requires passing `cookies` (from `event.cookies` or destructured) at the call site because SvelteKit has no global request context. This is synchronous — no `await` needed.

`clientStorefront()` **throws** if called on the server.

## Key Patterns

### Public Reads (Universal Load)

For public catalog data that doesn't need a session, use `publicStorefront()` in universal load functions. These run on both server and client:

```typescript
// src/routes/+page.ts
import { storefront } from "#lib/storefront.js";

export async function load() {
  const sdk = storefront.publicStorefront();
  const { data, error } = await sdk.catalog.listProducts({ page: 1, limit: 20 });

  if (error) return { products: [], error: error.message };
  return { products: data?.products ?? [] };
}
```

### Session-Aware Server Load

```typescript
// src/routes/account/+page.server.ts
import { serverStorefront } from "#lib/server/storefront.js";
import { redirect } from "@sveltejs/kit";

export async function load({ cookies }) {
  const sdk = serverStorefront.serverStorefront(cookies);
  const userId = await sdk.getUserId();
  if (!userId || !(await sdk.isLoggedIn())) redirect(302, "/login");

  const { data, error } = await sdk.auth.getUserDetails({ id: userId });

  if (error) redirect(302, "/login");
  return { user: data?.user };
}
```

### Layout Server Load

```typescript
// src/routes/+layout.server.ts
import { serverStorefront } from "#lib/server/storefront.js";

export async function load({ cookies }) {
  const sdk = serverStorefront.serverStorefront(cookies);
  // Anonymous and signed-out visitors have a user id too: check the login state.
  const user = await sdk.session.peekUserInfo();

  return { isLoggedIn: user?.isLoggedIn ?? false };
}
```

### Form Actions (Mutations)

```typescript
// src/routes/cart/+page.server.ts
import { serverStorefront } from "#lib/server/storefront.js";
import { fail } from "@sveltejs/kit";

export const actions = {
  addToCart: async ({ cookies, request }) => {
    const formData = await request.formData();
    const productId = formData.get("productId") as string;
    const variantId = formData.get("variantId") as string | null;
    const cartId = formData.get("cartId") as string;

    const sdk = serverStorefront.serverStorefront(cookies);
    const { data, error, events } = await sdk.cart.addDeleteCartItem(
      { id: cartId },
      { product_id: productId, variant_id: variantId, quantity: 1 }
    );

    if (error) return fail(400, { error: error.message });
    return { cart: data?.cart, events };
  },

  addToWishlist: async ({ cookies, request }) => {
    const formData = await request.formData();
    const productId = formData.get("productId") as string;

    const sdk = serverStorefront.serverStorefront(cookies);
    const { data, error, events } = await sdk.cart.addToWishlist({
      product_id: productId,
      variant_id: null,
    });

    if (error) return fail(400, { error: error.message });
    return { wishlist: data, events };
  },
};
```

Cart, order and wishlist mutations return `events` beside `data` and `error`: the analytics events the call produced, each with a server-issued `event_id`. If the page tracks analytics, return them from the action (or API route) so the client can pass them to `@commercengine/analytics` and its copy of each event deduplicates against the server's. See `analytics/`.

### API Routes

```typescript
// src/routes/api/wishlist/+server.ts
import { serverStorefront } from "#lib/server/storefront.js";
import { error } from "@sveltejs/kit";

export async function GET({ cookies }) {
  const sdk = serverStorefront.serverStorefront(cookies);
  const { data, error: apiError } = await sdk.cart.getWishlist();

  if (apiError) error(500, apiError.message);
  return Response.json(data);
}

export async function POST({ cookies, request }) {
  const body = await request.json();
  const sdk = serverStorefront.serverStorefront(cookies);
  const { data, error: apiError, events } = await sdk.cart.addToWishlist({
    product_id: body.productId,
    variant_id: body.variantId ?? null,
  });

  if (apiError) error(500, apiError.message);
  return Response.json({ wishlist: data, events });
}
```

SvelteKit 3 deprecates the `json()` helper in favour of `Response.json()`, which works on SvelteKit 2 too.

### Server Hooks

```typescript
// src/hooks.server.ts
import { serverStorefront } from "#lib/server/storefront.js";
import type { Handle } from "@sveltejs/kit/hooks"; // SvelteKit 3. On SvelteKit 2: from "@sveltejs/kit"

export const handle: Handle = async ({ event, resolve }) => {
  const sdk = serverStorefront.serverStorefront(event.cookies);
  const user = await sdk.session.peekUserInfo();

  event.locals.userId = user?.id ?? null;

  // Anonymous and signed-out visitors have a user id too: check the login state.
  // This routes the page; the account calls themselves still need a signed-in session.
  if (event.url.pathname.startsWith("/account") && !user?.isLoggedIn) {
    return new Response(null, { status: 302, headers: { Location: "/login" } });
  }

  return resolve(event);
};
```

SvelteKit 3 moved `Handle` to `@sveltejs/kit/hooks`, where `sequence()` already lives, and `@sveltejs/kit` no longer exports it. To combine this hook with another, such as `createSvelteKitSeoHandle` from `@commercengine/seo/sveltekit/server`, use `sequence()`.

To make `event.locals.userId` type-safe, declare it in `app.d.ts`:

```typescript
// src/app.d.ts
declare global {
  namespace App {
    interface Locals {
      userId: string | null;
    }
  }
}

export {};
```

### Client-Side Fetching (After Hydration)

In Svelte components, use the client accessors directly:

```svelte
<script lang="ts">
  import type { Product } from "@commercengine/storefront";
  import { onMount } from "svelte";
  import { storefront } from "#lib/storefront.js";

  let products = $state<Product[]>([]);

  onMount(async () => {
    const sdk = storefront.publicStorefront();
    const { data, error } = await sdk.catalog.listProducts({ limit: 20 });
    if (error) return console.error(error.message);
    products = data.products;
  });
</script>

{#each products as product (product.id)}
  <div>{product.name}</div>
{/each}
```

Session-bound operations:

```svelte
<script lang="ts">
  import { storefront } from "#lib/storefront.js";

  async function addToWishlist(productId: string) {
    const sdk = storefront.clientStorefront();
    await sdk.cart.addToWishlist({
      product_id: productId,
      variant_id: null,
    });
  }
</script>
```

### Static Prerendering

For prerendered pages, use `publicStorefront()` in a universal load function:

```typescript
// src/routes/products/[slug]/+page.ts
import { storefront } from "#lib/storefront.js";

export const prerender = true;

export async function load({ params }) {
  const sdk = storefront.publicStorefront();
  const { data, error } = await sdk.catalog.getProductDetail({
    product_id: params.slug, // accepts the product ID or slug
  });

  if (error || !data) return { product: null };
  return { product: data.product };
}
```

`publicStorefront()` never creates sessions, never reads/writes cookies, and is safe for prerender and build-time contexts.

## Hosted Checkout + SvelteKit

Add the token callbacks to the browser factory only. The server factory keeps building from the plain `storefrontConfig`, so they never run on the server.

```typescript
// src/lib/storefront.ts — add onTokensUpdated, onTokensCleared and checkoutEnvironment
import { Environment } from "@commercengine/storefront";
import { createSvelteKitStorefront } from "@commercengine/storefront/sveltekit";
import { storefrontConfig } from "./storefront-config";

export const storefront = createSvelteKitStorefront({
  ...storefrontConfig,
  onTokensUpdated: (accessToken, refreshToken) => {
    void import("@commercengine/checkout").then(({ getCheckout }) => {
      getCheckout().updateTokens(accessToken, refreshToken);
    });
  },
  // The API refused a refresh and the SDK cleared the session. Checkout still holds the
  // refused pair: start a new anonymous session, whose tokens reach checkout through
  // onTokensUpdated. Deferred so it runs after the SDK's clear finishes.
  onTokensCleared: () => {
    setTimeout(() => {
      storefront.bootstrap().catch(console.error);
    }, 0);
  },
});

// Hosted Checkout defaults to production: run it in the SDK's environment
export const checkoutEnvironment =
  storefrontConfig.environment === Environment.Staging ? "staging" : "production";
```

Browser analytics follows the session from the same two callbacks: see `analytics/`.

Bootstrap checkout after the storefront session is established:

```svelte
<!-- src/routes/+layout.svelte -->
<script lang="ts">
  import type { Snippet } from "svelte";
  import { onMount, onDestroy } from "svelte";
  import { PUBLIC_API_KEY, PUBLIC_STORE_ID } from "$app/env/public";
  import { checkoutEnvironment, storefront } from "#lib/storefront.js";

  let { children }: { children: Snippet } = $props();
  let active = true;

  onMount(async () => {
    // Rejects once if the API refused to refresh a stored session; the retry starts a new one
    await storefront.bootstrap().catch(() => storefront.bootstrap());

    const sdk = storefront.clientStorefront();
    const accessToken = await sdk.getAccessToken();
    const refreshToken = await sdk.session.peekRefreshToken();

    const { initCheckout } = await import("@commercengine/checkout");
    // Destroyed meanwhile (hot reload): onDestroy already ran
    if (!active) return;

    initCheckout({
      storeId: PUBLIC_STORE_ID,
      apiKey: PUBLIC_API_KEY,
      environment: checkoutEnvironment,
      authMode: "provided",
      accessToken: accessToken ?? undefined,
      refreshToken: refreshToken ?? undefined,
      onTokensUpdated: ({ accessToken, refreshToken }) => {
        void sdk.setTokens(accessToken, refreshToken);
      },
    });
  });

  onDestroy(() => {
    active = false;
    if (typeof window !== "undefined") {
      import("@commercengine/checkout").then(({ destroyCheckout }) => {
        destroyCheckout();
      });
    }
  });
</script>

{@render children()}
```

## Common Pitfalls

| Level | Issue | Solution |
|-------|-------|----------|
| CRITICAL | Using `publicStorefront()` for cart/auth/order flows | Use `serverStorefront(cookies)` on server or `clientStorefront()` in browser |
| CRITICAL | Importing `#lib/server/storefront.js` in a `.svelte` component | Server storefront must only be used in `+page.server.ts`, `+layout.server.ts`, `hooks.server.ts`, or `+server.ts` |
| HIGH | `$lib` imports or a `.env` without `src/env.ts` on SvelteKit 3 | Use `#lib/...js` subpath imports, and declare `PUBLIC_*` variables in `src/env.ts` |
| HIGH | Hosted Checkout keeps refused tokens after the SDK ends a session | Add the deferred `onTokensCleared` to the browser factory |
| HIGH | Missing bootstrap in root layout | Add `onMount` bootstrap in `+layout.svelte` |
| HIGH | Forgetting to pass `cookies` to `serverStorefront()` | Always pass `cookies` from the load/action/hook context — there is no global cookie access |
| HIGH | Using `ssr-utils` directly instead of the first-party wrapper | Use `@commercengine/storefront/sveltekit` and `/sveltekit/server` |
| MEDIUM | Using server load when universal load suffices for public reads | Use `+page.ts` (universal) for public catalog reads — they work on both server and client |
