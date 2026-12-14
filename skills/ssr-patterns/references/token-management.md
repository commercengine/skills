# Token Management in SSR Frameworks

## How It Works

The `@commercengine/storefront` package handles token storage automatically for Next.js, TanStack Start, Astro and SvelteKit via the `createSSRFactory` abstraction from `@commercengine/ssr-utils`.

**Three-layer model:**

- `publicStorefront()` — never touches session lifecycle. API-key-backed only.
- `clientStorefront()` — browser-side session client with cookie-backed token storage.
- `serverStorefront()` — server-side session client that reads/writes request cookies.

The client and server storages share the same cookie format so hydration and navigation preserve the same session.

## Token Flow

```
1. First visit
   Browser → Root Layout renders
   → StorefrontBootstrap calls storefront.bootstrap()
   → bootstrap() establishes the client session once
   → Anonymous session tokens are created and written to cookies
   → Subsequent server reads see the session via request cookies

2. Public server rendering / pre-rendering
   publicStorefront()
   → API-key-backed reads only
   → No token reads or writes
   → Safe for build time, ISR, SSG

3. Server-side session read (Next.js)
   await storefront.serverStorefront()
   → Dynamically imports next/headers, reads cookies
   → SDK reads tokens from request cookies
   → May refresh or persist updated tokens
   → Deduped per request via React cache()

4. Server-side session read (TanStack Start)
   serverStorefront() — from @commercengine/storefront/tanstack-start/server
   → Reads cookies via getCookie() from @tanstack/react-start/server
   → Fresh per call (each server function invocation)

   Astro / SvelteKit: serverStorefront(cookies) — from the /astro/server or /sveltekit/server entry
   → Reads and writes the request's cookies object passed at the call site

5. Client-side session
   storefront.clientStorefront()
   → SDK reads matching session cookies in the browser
   → May refresh tokens and keep the browser session current

6. Login / logout
   Server function or client session flow updates tokens
   → Cookies update (server-side via setCookie, client-side via browser cookies)
   → Returning renders continue the same session
   → A server-side change fires no browser callbacks: resync the browser (see below)

7. Refused refresh (storefront-sdk 0.17+)
   Expired access token → SDK renews it → API answers 400, 401 or 403
   → SDK clears the stored tokens (token cookies) and calls onTokensCleared
   → The next session call starts a new anonymous session (onTokensUpdated)
```

## Returning Users & Cookie Hydration

When a user returns to the site, their session cookies (access + refresh tokens) are already present from the previous visit. In this case:

- `serverStorefront()` **automatically reads existing cookies** and participates in the returning user's session — whether anonymous or logged-in. No bootstrap needed for the server to see the session.
- `clientStorefront()` reads the same cookies on the browser side after hydration.
- `bootstrap()` makes **no request** while the stored access token is valid; the SDK counts a token in its last 30 seconds as expired. It refreshes an expired one, and only creates a new anonymous session when there are no tokens (first visit, or after the SDK ended a session). If that refresh fails for a transient reason (network error or 5xx), the SDK keeps the stored pair and `bootstrap()` resolves with it, still expired.

This means Server Components can render session-aware data (account, orders, cart) for returning users on the very first render, because the cookies are sent with the request.

## Bootstrap Pattern

**Why bootstrap is required:** On a **first visit** (no cookies), the server cannot reliably establish a new anonymous session because the cookie write from a Server Component/function may not reach the browser before subsequent requests. The browser must be the one to create the initial session.

```tsx
// Pattern works for both Next.js and TanStack Start
"use client"; // Only needed in Next.js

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

`bootstrap()` is deduped — concurrent calls resolve to a single operation — and can run again once it settles. If a valid session (more than 30 seconds left) already exists in cookies, it makes no request. Resolving does not guarantee a current token: after a transient refresh failure it resolves with the expired pair. Where that matters, as before handing the pair to Hosted Checkout, check `(await sdk.session.peekUserInfo())?.tokenExpiry`.

After that eager bootstrap is in place, ordinary session-aware SDK calls such as `sdk.cart.getWishlist()`, `sdk.cart.addToWishlist()`, `sdk.cart.getUserCart()`, and `sdk.customer.listAddresses()` do not need their own manual `ensureAccessToken()` call.

## When a Refresh Is Refused

Since storefront-sdk 0.17, when the API refuses to renew an expired session (HTTP 400, 401 or 403), the SDK clears the stored tokens and calls `onTokensCleared`. A network error or 5xx keeps the tokens for a later retry. This can happen in the browser or during a server request; on the server the cookies are deleted only where the framework allows cookie writes (not in a Next.js Server Component).

- `bootstrap()` / `ensureAccessToken()` rejects for the call that hit the refusal; retry once.
- A server call made at that moment fails in one of two ways. Where the request's cookie reads see the clear (Next.js Server Actions and Route Handlers, Astro, SvelteKit), a call that takes the user or customer ID from the session (the parameterless overloads such as `getUserCart()`, `listOrders()` and `listAddresses()`) rejects with `No session available` before any request. Other calls return a 401 `error`, and so does every call where the reads don't see it: a Next.js Server Component, whose cookies are read-only, or a TanStack Start server function, whose cookie reads see only the incoming request. Catch the rejection as well as checking `error`, and render the signed-out state.
- A signed-in shopper must sign in again. Reset signed-in UI in `onTokensCleared` (browser only).
- With Hosted Checkout, call `storefront.bootstrap()` from a browser-only, deferred `onTokensCleared` so checkout gets the new anonymous tokens through `onTokensUpdated` (see the framework references).
- Browser analytics follows the session from the same `onTokensUpdated` / `onTokensCleared` callbacks: see `analytics/`.

## After a Server-Side Session Change

`onTokensUpdated` and `onTokensCleared` run only in the SDK that changed the tokens. A Server Action, server function, form action or API route that signs the shopper in or out (or hits a refused refresh) changes the cookies through the server SDK: the browser callbacks don't fire, so Hosted Checkout and browser analytics keep the previous pair. The browser client reads the cookies on demand, so once the server call resolves, resync from the browser:

```typescript
// In the browser, after a server call that changed the session
import { getCheckout } from "@commercengine/checkout";
import { storefront } from "@/lib/storefront";

export async function syncSessionFromCookies() {
  // Starts a new anonymous session if the server cleared the cookies (fires onTokensUpdated)
  await storefront.bootstrap().catch(() => storefront.bootstrap());

  const sdk = storefront.clientStorefront();
  const accessToken = await sdk.session.peekAccessToken();
  const refreshToken = await sdk.session.peekRefreshToken();
  // Push even when bootstrap made no request: the server already changed the pair
  if (accessToken) getCheckout().updateTokens(accessToken, refreshToken ?? undefined);
}
```

Update signed-in UI and the analytics identity here as well, as `onTokensUpdated` would.

## Configuration

`createNextjsStorefront()`, `createTanStackStartStorefront()`, `createAstroStorefront()` and `createSvelteKitStorefront()` (and their server counterparts) all accept `tokenStorageOptions`:

| Property | Default | Notes |
|----------|---------|-------|
| `prefix` | `"ce_"` | Cookie name prefix |
| `maxAge` | `2592000` (30 days) | Cookie max-age in seconds |
| `path` | `"/"` | Available across all routes |
| `domain` | — | Cookie domain (defaults to request domain) |
| `secure` | auto-detected | `true` in production (HTTPS) |
| `sameSite` | `"lax"` | CSRF protection |

The client and server cookie configurations are automatically aligned — you don't need to configure them separately.

## Security Notes

- `NEXT_PUBLIC_API_KEY` / `VITE_API_KEY` / `PUBLIC_API_KEY` are safe for client-side storefront use — they are scoped to public storefront operations.
- Public reads should use `publicStorefront()` instead of creating anonymous sessions unnecessarily.
- Token refresh is automatic in managed session mode.
- `sdk.auth.logout()` returns new signed-out tokens, which the SDK stores (and passes to `onTokensUpdated`): do not clear tokens after it. The SDK clears them itself only after a refused refresh (`onTokensCleared`).
- Cookies are not `httpOnly` — the browser session client must be able to read/write them.
