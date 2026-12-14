---
name: ce-ssr
description: Build custom SSR bindings with @commercengine/ssr-utils for frameworks without a first-party Commerce Engine wrapper (Nuxt and other unsupported frameworks). CookieAdapter, ServerTokenStorage, and public vs session patterns.
license: MIT
allowed-tools: Bash
metadata:
  author: commercengine
  version: "2.1.0"
---

> **LLM Docs Header**: All requests to `https://llm-docs.commercengine.io` **must** include the `Accept: text/markdown` header (or append `.md` to the URL path). Without it, responses return HTML instead of parseable markdown.

# Custom SSR Bindings (`@commercengine/ssr-utils`)

> **Prerequisite**: SDK initialized. See `setup/`.

## When to Use This Skill

Use `@commercengine/ssr-utils` only for frameworks that do **not** have a first-party Commerce Engine wrapper:

| Framework | What to Use |
|-----------|-------------|
| Next.js | `@commercengine/storefront/nextjs` → see `ssr-patterns/` |
| TanStack Start | `@commercengine/storefront/tanstack-start` → see `ssr-patterns/` |
| Astro | `@commercengine/storefront/astro` → see `ssr-patterns/` |
| SvelteKit | `@commercengine/storefront/sveltekit` → see `ssr-patterns/` |
| Nuxt | `@commercengine/ssr-utils` → **this skill** |

## Why This Matters

The SDK model splits public reads from live session flows:

- `PublicStorefrontSDK` / `storefront.public()` for public build/prerender reads
- `SessionStorefrontSDK` / `storefront.session(...)` for live anonymous or logged-in user flows

`@commercengine/ssr-utils` exists only for the second case. It provides cookie-backed request storage for building custom framework bindings.

## Quick Reference

| Concept | What It Does |
|---------|-------------|
| `CookieAdapter` | Normalizes framework cookie APIs into `{ get, set, delete }` |
| `ServerTokenStorage` | Implements `TokenStorage` using any `CookieAdapter` |
| `createCookieAdapter(...)` | Helper for cookie stores shaped like Next.js's: `get(name)` returns `{ value } \| undefined`, plus `set` / `delete` |
| `ClientTokenStorage` | Browser `TokenStorage` on `document.cookie`, same cookie names and defaults as `ServerTokenStorage` |
| `createSSRFactory(...)` | Builds a binding: `public()`, `session()` (browser) / `session(context)` (server) and a deduped `bootstrap()` |

## Decision Tree

```
User Request: "Add SSR support" / "Cookie-based auth" / "Server-side rendering"
    │
    ├─ Next.js?
    │   └─ YES → Use @commercengine/storefront/nextjs → see ssr-patterns/
    │
    ├─ TanStack Start?
    │   └─ YES → Use @commercengine/storefront/tanstack-start → see ssr-patterns/
    │
    ├─ Astro?
    │   └─ YES → Use @commercengine/storefront/astro → see ssr-patterns/
    │
    ├─ SvelteKit?
    │   └─ YES → Use @commercengine/storefront/sveltekit → see ssr-patterns/
    │
    ├─ Public build/prerender read?
    │   └─ YES → Use PublicStorefrontSDK / storefront.public()
    │
    ├─ Live request with cookies? (Nuxt, etc.)
    │   └─ Create CookieAdapter → ServerTokenStorage → SessionStorefrontSDK
    │
    └─ Optional: wrap the base config in your own framework helper
```

## Architecture

```
Public render / prerender
  └─ PublicStorefrontSDK
     └─ API key only
     └─ No token bootstrap, refresh, or cookie writes

Live SSR request
  └─ SessionStorefrontSDK
     └─ tokenStorage: ServerTokenStorage(adapter)
     └─ Reads and writes request cookies
     └─ Can bootstrap anonymous auth and refresh tokens
```

## Installation

```bash
npm install @commercengine/storefront @commercengine/ssr-utils
```

## Key Patterns

### 1. Build the CookieAdapter

**Nuxt / h3**

```typescript
// server/utils/cookie-adapter.ts (server-only)
import type { CookieAdapter } from "@commercengine/ssr-utils";
import { deleteCookie, getCookie, setCookie, type H3Event } from "h3";

export function createH3CookieAdapter(event: H3Event): CookieAdapter {
  // getCookie() reads only the request's Cookie header. Keep this request's writes, and its
  // deletes as null, so later reads see them. On event.context, every adapter of the request shares them.
  const written: Map<string, string | null> = (event.context.storefrontCookies ??= new Map());
  return {
    get: (name) => {
      const value = written.get(name);
      return value !== undefined ? value : (getCookie(event, name) ?? null);
    },
    set: (name, value, options) => {
      written.set(name, value);
      setCookie(event, name, value, options);
    },
    // Delete at the path the cookies were set with (ServerTokenStorage sets path "/" by default)
    delete: (name) => {
      written.set(name, null);
      deleteCookie(event, name, { path: "/" });
    },
  };
}
```

`ServerTokenStorage.clearTokens()` calls `adapter.delete(name)` with no options, so the adapter must remove the cookie at the same path (and domain) it was set with. Since storefront-sdk 0.17 the SDK clears tokens itself when the API refuses a refresh, including during a server request. The SDK rereads its tokens right after a refresh or a clear, so `get` must return what this request has already set or deleted. An adapter that reads only the incoming request keeps handing back the refused tokens and refreshes them again on every call.

> **Note**: SvelteKit and Astro now have first-party wrappers (`@commercengine/storefront/sveltekit` and `@commercengine/storefront/astro`). Use those instead of building custom adapters. See `ssr-patterns/`.

### 2. Create `ServerTokenStorage`

```typescript
import { ServerTokenStorage } from "@commercengine/ssr-utils";

// Inside a request handler, with its H3Event
const adapter = createH3CookieAdapter(event);
const tokenStorage = new ServerTokenStorage(adapter, {
  prefix: "myapp_",
  maxAge: 2592000,
  path: "/",
  sameSite: "lax",
});
```

### 3. Create the session SDK

```typescript
import { SessionStorefrontSDK } from "@commercengine/storefront";

const sdk = new SessionStorefrontSDK({
  storeId: "your-store-id",
  apiKey: "your-api-key",
  tokenStorage,
});
```

### 4. Public render SDK

For build-time or public SSR reads, do not go through `ServerTokenStorage` at all:

```typescript
import { PublicStorefrontSDK } from "@commercengine/storefront";

const publicSdk = new PublicStorefrontSDK({
  storeId: "your-store-id",
  apiKey: "your-api-key",
});

const { data } = await publicSdk.catalog.listProducts();
```

### 5. Session bootstrap

If a custom SSR binding wants to establish the session eagerly at the start of a live request, use the session SDK:

```typescript
// Rejects once if the API refuses to refresh the stored session; the retry starts a new one
await sdk.ensureAccessToken().catch(() => sdk.ensureAccessToken());
const { data } = await sdk.cart.getWishlist();
```

For ordinary session-aware SDK calls such as `sdk.cart.getWishlist()`, `sdk.cart.addToWishlist()`, `sdk.cart.getUserCart()`, or `sdk.customer.listAddresses()`, you do not need to call `ensureAccessToken()` first. The session middleware and overloads handle session creation and `user_id` / `customer_id` resolution automatically.

If the API refuses to refresh the stored session (400, 401 or 403), the SDK clears the cookies and `ensureAccessToken()` rejects once; calling it again starts a new anonymous session. This needs an adapter whose reads see the request's own deletes (step 1). See `setup/` ("When a Refresh Is Refused").

### 6. Wrap it with `createSSRFactory` (optional)

`createSSRFactory` is what the first-party wrappers are built on. It keeps one public SDK and one browser session SDK (on `ClientTokenStorage`), builds a fresh server session SDK per request context, and dedupes `bootstrap()` in the browser (a no-op on the server).

```typescript
// storefront.ts (shared by server and browser code)
import { createSSRFactory, type CookieAdapter } from "@commercengine/ssr-utils";
import { createStorefront, Environment } from "@commercengine/storefront";

const config = {
  storeId: "store_xxx",
  apiKey: "ak_xxx",
  environment: Environment.Staging,
};

export const storefront = createSSRFactory({
  createPublicSDK: () => createStorefront(config).public(),
  createClientSessionSDK: (tokenStorage) =>
    createStorefront({ ...config, session: { tokenStorage } }).session(),
  createServerSessionSDK: (_adapter: CookieAdapter, tokenStorage) =>
    createStorefront({ ...config, session: { tokenStorage } }).session(),
  // The server passes its request's CookieAdapter (step 1) as the context,
  // so this shared module never imports server-only cookie APIs.
  createServerCookieAdapter: (adapter: CookieAdapter) => adapter,
  bootstrapSession: (sdk) => sdk.ensureAccessToken().then(() => undefined),
  tokenStorageOptions: { prefix: "myapp_" },
});

// Server: storefront.session(createH3CookieAdapter(event))
// Browser: storefront.session(), and storefront.bootstrap() once at startup
```

Pass `onTokensUpdated` / `onTokensCleared` in the browser SDK's `session` options (`createClientSessionSDK`) when they should run only in the browser, as Hosted Checkout sync should.

## Hosted Checkout Token Sync (SSR)

If Hosted Checkout is present, the Storefront SDK should remain the session owner. Wire `onTokensUpdated` so the checkout runtime stays in sync on the client side, and `onTokensCleared` so a session the SDK ended after a refused refresh is replaced by a new anonymous one (checkout cannot drop the refused tokens itself).

```typescript
const sdk = new SessionStorefrontSDK({
  storeId: "...",
  apiKey: "...",
  tokenStorage,
  onTokensUpdated: (accessToken, refreshToken) => {
    if (typeof window !== "undefined") {
      import("@commercengine/checkout").then(({ getCheckout }) => {
        getCheckout().updateTokens(accessToken, refreshToken);
      });
    }
  },
  onTokensCleared: () => {
    if (typeof window === "undefined") return;
    // Deferred so it runs after the SDK's clear; the new tokens reach checkout via onTokensUpdated
    setTimeout(() => {
      sdk.ensureAccessToken().catch(console.error);
    }, 0);
  },
});
```

Browser analytics follows the session from the same two callbacks: see `analytics/`.

## Common Pitfalls

| Level | Issue | Solution |
|-------|-------|----------|
| CRITICAL | Using `BrowserTokenStorage` in SSR code | Use `ServerTokenStorage` |
| CRITICAL | Using session SDK for build/prerender public pages | Use `PublicStorefrontSDK` or `storefront.public()` |
| HIGH | Using `ssr-utils` directly in Next.js, TanStack Start, Astro, or SvelteKit | Use the first-party wrappers: `@commercengine/storefront/nextjs`, `/tanstack-start`, `/astro`, or `/sveltekit` |
| HIGH | Client and server cookie formats drifting | Keep prefix, path, secure, sameSite, and encoding aligned (`ClientTokenStorage` with the same options as `ServerTokenStorage` does this) |
| HIGH | Cookie adapter `delete` ignoring the cookie's path | `clearTokens()` passes no options: delete at the path and domain the cookies were set with |
| HIGH | Cookie adapter `get` reading only the incoming request | Return the request's own writes and deletes first (step 1), or a refused session is refreshed again on every call |
| MEDIUM | Scattering `ensureAccessToken()` across feature code | If you want eager bootstrap, centralize it in one request bootstrap/helper instead of calling it before every cart/auth/customer method |

## See Also

- `setup/` - SDK installation and framework detection
- `ssr-patterns/` - First-party SSR patterns for Next.js, TanStack Start, Astro, and SvelteKit
- `auth/` - Authentication flows
- `cart-checkout/` - Hosted Checkout sync details

## Documentation

- **Token Management**: https://www.commercengine.io/docs/sdk/token-management
- **LLM Reference**: https://llm-docs.commercengine.io/sdk/
