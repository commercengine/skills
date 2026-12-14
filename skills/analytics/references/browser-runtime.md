# Browser Runtime

`@commercengine/analytics/browser` (0.4.0+; this reference covers 0.4.1) is the code every storefront used to write around its CDP: load it, keep its identity on the Commerce Engine session, report page views on client-side navigation, and hold events until the CDP and its pixels are up. You tell the tracker when the session changes, when the shopper navigates and what happened; it decides when each call can reach the CDP.

## Options

```typescript
import { createTracker } from "@commercengine/analytics/browser";
import { rudderstack } from "@commercengine/analytics/rudderstack";
// or: import { segment } from "@commercengine/analytics/segment";

export const tracker = createTracker({
  destination: rudderstack({
    writeKey: import.meta.env.VITE_RUDDERSTACK_WRITE_KEY,
    dataPlaneUrl: import.meta.env.VITE_RUDDERSTACK_DATA_PLANE_URL,
    // src: "https://cdn.example.com/rsa.min.js",   // optional
    // loadOptions: { … },                           // optional
  }),
  // destination: segment({ writeKey: import.meta.env.VITE_SEGMENT_WRITE_KEY }),
  mapping: {
    productUrl: ({ slug }) => (slug ? `/products/${slug}` : undefined),
    // brand, enrich, currency, context: the createAnalytics context
  },
});
```

| Option | Destination | Notes |
|---|---|---|
| `writeKey` | both | `string \| undefined`. Missing or `""` disables the destination. |
| `dataPlaneUrl` | `rudderstack` | `string \| undefined`. Missing or `""` disables it. |
| `src` | both | A self-hosted or proxied SDK script instead of the CDP's CDN. |
| `loadOptions` | both | Passed to the CDP's `load` call. |
| `mapping` | — | The `createAnalytics` context: `tracker.map` is `createAnalytics(mapping)`. |

**A disabled destination** loads nothing, and the tracker calls nothing on it, not even `load()`, and holds nothing: every call is dropped from the moment the tracker is created. A local or preview build without CDP keys runs with no CDP and no memory growth.

## The Six Methods

| Method | When | What it does |
|---|---|---|
| `tracker.start(user)` | once the session is known, and the shopper has consented | Loads the destination, seeds the identity, reports the page showing. Does nothing without an anonymous id. A second call acts as `setUser`. |
| `tracker.setUser(user)` | on every token change | New identity for the CDP. Ignored when unchanged (a refresh), and before `start`. |
| `tracker.clearUser()` | tokens cleared | Keeps the anonymous id; drops the user id and traits. |
| `tracker.page()` | every navigation | One page view per change of path. Reads `location`; ignores its one argument (so `useEffect(() => tracker.page(pathname), [pathname])` passes lint). |
| `tracker.track(envelope)` / `tracker.track(name, properties?, options?)` | any event | A mapper's envelope whole, or a name with properties. |
| `tracker.fromCheckout(event)` | as Hosted Checkout's `onAnalyticsEvent` | Forwards track events, drops identify events, fills `Order Completed`'s `event_id` from `order_id` when it has no usable one. |

`tracker.map` holds the bound mappers. Every method is safe to pass unbound (`onTokensCleared: tracker.clearUser`, `onAnalyticsEvent: tracker.fromCheckout`), and every method is a no-op on the server.

## Wiring the Session

### `createStorefront` (SPA)

The callbacks go under `session`. See `SKILL.md` → Setup.

### Framework wrappers

The Next.js, TanStack Start, Astro and SvelteKit wrappers take `onTokensUpdated` / `onTokensCleared` at the **top level** of their config, and give them to the server's session client as well as the browser's. The tracker does nothing on a server, but the callback still runs there, so read the user only in the browser:

```typescript
// lib/storefront.ts (Next.js)
import { createNextjsStorefront } from "@commercengine/storefront/nextjs";
import { tracker } from "./analytics";

export const storefront = createNextjsStorefront({
  storeId: process.env.NEXT_PUBLIC_STORE_ID!,
  apiKey: process.env.NEXT_PUBLIC_API_KEY!,
  tokenStorageOptions: { prefix: "ce_" },
  onTokensUpdated: () => {
    if (typeof window === "undefined") return; // clientStorefront() throws on the server
    void storefront.clientStorefront().getUserInfo().then((user) => tracker.setUser(user));
  },
  onTokensCleared: tracker.clearUser,
});
```

```tsx
// components/analytics-start.tsx: render once in the root layout
"use client";
import { useEffect } from "react";
import { tracker } from "@/lib/analytics";
import { storefront } from "@/lib/storefront";

export function AnalyticsStart() {
  useEffect(() => {
    const { session } = storefront.clientStorefront();
    // Retries once: the first call rejects if the API refuses to refresh a stored session.
    void session
      .ensureUserInfo()
      .catch(() => session.ensureUserInfo())
      .then((user) => tracker.start(user))
      .catch(() => {});
  }, []);
  return null;
}
```

## Page-View Hooks

| Framework | Call |
|---|---|
| Next.js (App Router) | client component: `const pathname = usePathname(); useEffect(() => tracker.page(pathname), [pathname]);` |
| TanStack Router / Start | where the router is created: `router.subscribe("onResolved", () => tracker.page())` |
| SvelteKit | `+layout.svelte`: `afterNavigate(() => tracker.page())` |
| Astro | with view transitions: `document.addEventListener("astro:page-load", () => tracker.page())`; a full page load needs no call |
| React Router | inside the router: `const location = useLocation(); useEffect(() => tracker.page(location.pathname), [location.pathname]);` |

After `start`, a call for the page already reported does nothing, so a hook that also runs on mount is fine. Each view describes the page as it was when the view was made (path, URL, canonical link, title, query string), not when the CDP sends it:

- **Title.** A page waits up to 3 s for its title, which arrives with the page's metadata after a client-side navigation. A page left before then isn't reported.
- **Referrer.** A move inside the site sets `referrer` and `referring_domain` to the page moved from. The first page leaves them to the document.

## What the Tracker Guarantees

- **Identity first.** The identity seed reaches the CDP right after it starts loading, before its device-mode pixels initialise (the Meta Pixel reads the user id and traits when it initialises), and the first page view follows at once.
- **Events wait for the CDP.** Tracked events wait until the CDP is ready and its pixels have initialised or failed, so pixel cookies exist when events read them. Identity changes and page views keep their place among held events: a page view after a sign-out never overtakes the sign-out.
- **At most 1,000 calls held.** Past that the oldest tracked event is dropped, never an identity change.
- **Leaving the page.** Once the destination's SDK has loaded, the wait ends when the page is hidden or unloaded, so a slow or blocked pixel can't keep events from going.
- **Ad-platform identifiers.** Filled in under each event's own `context`: cookies (`fbc`, `fbp`, …) as they are when the event is sent; click ids (`gclid`, …) from the address of the page the event was made on. `mapping.enrich` governs both.

## Identity Rules

- Anonymous id: always the Commerce Engine anonymous id.
- User id: the Commerce Engine user id for any user Commerce Engine knows (`isAnonymous: false`), signed in or not.
- Traits: `userTraits(user)` (`id`, `email`, `firstName`, `lastName`, `name`, `username`, `phone`, `customer_id`, `customer_group_id`, `country_code`, as far as the token carries them), sent only while the session carries an email or a phone. Signing out leaves the user id with no traits.
- The same identity twice is ignored.

## Segment

Let the `segment()` destination load Analytics.js and be the only thing that drives Segment's identity.

- **A page's own snippet.** The destination attaches to it instead of loading twice, but the snippet's own calls aren't the tracker's: an `identify` there replaces the identity, and Analytics.js issues a new anonymous id when the user id changes. Calls made before the tracker starts go out under Segment's own anonymous id. Keep such a snippet to `load` only.
- **When the identity arrives.** Analytics.js replays a buffered `setAnonymousId` before it registers destinations but other buffered calls only afterwards, so the destination holds its calls until Analytics.js initialises. The Commerce Engine anonymous id is in place before any destination loads; the user id and traits follow at initialisation.
- **A blocked device-mode destination.** Segment's `ready` never runs when one throws or is blocked; held events are released 5 s after initialisation, or at once when the shopper leaves.
- **Sending as the page unloads.** The destination adds `integrations["Segment.io"].deliveryStrategy = { strategy: "standard", config: { keepalive: true } }` to the load options unless they set their own or turn `Segment.io` off.
- **Identity change** runs `reset`, `setAnonymousId`, then `identify` for a known user. `reset` also clears any Segment group.

## RudderStack

The destination installs the RudderStack v3 snippet's stub, calls `load(writeKey, dataPlaneUrl, loadOptions)` and loads `rsa.min.js`. When the SDK is already live on the page, it loads nothing and uses that one. Its identity change runs `reset`, `setAnonymousId`, then `identify` for a known user; `reset` never clears the session or the anonymous id. Its `ready` waits for device-mode destinations, and a shopper leaving the page once the SDK has loaded ends that wait.

## Writing a Destination

```typescript
import type { Destination } from "@commercengine/analytics/browser";

export function myCdp(options: { key: string | undefined }): Destination {
  return {
    disabled: !options.key, // read once: true means nothing is ever called or held
    load() {},              // install the stub queue and inject the script, once
    ready(then) {},         // call `then` when events can go and pixels have initialised or failed;
                            // end the wait when the page is hidden or unloaded once the SDK is loaded
    setIdentity({ anonymousId, userId, traits }) {}, // replace the whole identity; no stale trait survives
    page(properties) {},    // send as the page call's properties, unchanged
    track(event, properties, options) {},
  };
}
```

The tracker calls `load()`, then `setIdentity()` and the first `page()` at once, then `ready()`. It never calls a CDP itself. `memory()` is the reference implementation.

## Testing

`memory()` sends nothing and records every call in `calls`, in order. It isn't ready until the test calls `makeReady()`, so the test decides when held events go. `@commercengine/analytics/testing` gives Node a fake browser: `installBrowser({ href, title })` returns `navigate(path, { title })`, `setTitle`, `hide`, `show`, `unload` and `uninstall()` (which restores the `window`, `document` and `MutationObserver` that were there). Set `document.cookie` on it as a pixel would. `knownUser(overrides)` and `anonymousUser(overrides)` build a session's `UserInfo`.

```typescript
import assert from "node:assert/strict";
import test from "node:test";
import { createTracker, memory } from "@commercengine/analytics/browser";
import { installBrowser, knownUser } from "@commercengine/analytics/testing";

test("a signed-in visitor is identified before a tracked event is sent", (t) => {
  const browser = installBrowser({ href: "https://shop.example.com/products/linen-shirt", title: "Linen Shirt" });
  t.after(() => browser.uninstall());

  const destination = memory();
  const tracker = createTracker({ destination, mapping: { productUrl: ({ slug }) => `/products/${slug}` } });

  tracker.start(knownUser({ email: "ann@example.com" }));
  tracker.track("Product Reviews Viewed", { product_id: "prod_123" });
  destination.makeReady();

  browser.navigate("/cart", { title: "Cart" });
  tracker.page();

  assert.deepEqual(
    destination.calls.map((call) => call.method),
    ["load", "setIdentity", "page", "ready", "track", "page"],
  );
});
```

Test your app's own tracker options with `memory()` swapped in for the destination: that checks the wiring you wrote, which the package's tests can't.
