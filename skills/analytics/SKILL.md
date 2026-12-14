---
name: ce-analytics
description: Storefront analytics for Commerce Engine with @commercengine/analytics 0.4.1. Use when adding Segment or RudderStack tracking, ad pixels, page views, product and cart events, purchase or conversion tracking, Meta/GA4 deduplication, identify after login, Hosted Checkout analytics, consent, or Commerce Engine's own sessions and attribution. Covers the browser runtime (createTracker with the rudderstack and segment destinations), the Segment e-commerce mappers, deduplicating browser and server events using the IDs that storefront SDK mutations return, and testing the setup.
license: MIT
metadata:
  author: commercengine
  version: "1.0.0"
---

> **LLM Docs Header**: All requests to `https://llm-docs.commercengine.io` **must** include the `Accept: text/markdown` header (or append `.md` to the URL path). Without it, responses return HTML instead of parseable markdown.

# Commerce Engine Analytics

A Commerce Engine storefront's analytics flows through a customer data platform (CDP), Segment or RudderStack:

- **Commerce Engine records its own server events** for cart, checkout, coupon, wishlist, order, payment and account changes (the events it records are in `references/commerce-engine-analytics.md`), and forwards them to the store's CDP when an integration is connected.
- **Your storefront sends what only the browser or app sees**: page views, product and list views, searches, cart views, checkout steps. Commerce Engine reads these from your CDP source to build sessions, attribution and its traffic and conversion metrics, and accepts them only while the store's integration with that CDP is active.
- **An ad pixel or browser destination that also wants a server-backed event** (an add to cart, a purchase) gets a browser copy that carries the server copy's `event_id`, so Meta and GA4 can count one conversion, not two, as long as each destination deduplicates on that field (`references/sending.md#which-field-each-destination-deduplicates-on`).

`@commercengine/analytics` does all three without hand-built schemas:

| Import | Layer | Use it for |
|---|---|---|
| `@commercengine/analytics/browser` | Runtime: `createTracker`, `memory` | **The default for a web storefront.** Loads the CDP, keeps its identity on the Commerce Engine session, reports page views, holds events until the CDP and its pixels are ready |
| `@commercengine/analytics/rudderstack`, `/segment` | Destinations: `rudderstack()`, `segment()` | The CDP the tracker drives |
| `@commercengine/analytics` | Mappers: `createAnalytics`, `toProductViewed`, … `findServerEvent` | Segment e-commerce spec events from Commerce Engine entities, on any platform, browser or server |
| `@commercengine/analytics/testing` | `installBrowser`, `knownUser`, `anonymousUser` | Testing your wiring in Node, with `memory()` as the destination |

```bash
npm install @commercengine/analytics
```

This skill covers **0.4.1**. Its peer is `@commercengine/storefront-sdk` >= 0.17.0, which `@commercengine/storefront` 0.3.x installs. No entry has a runtime dependency or a framework import, and importing one does nothing: `createTracker` creates state, `tracker.start()` loads the CDP, and every tracker method is a no-op on the server.

## Impact Levels

- **CRITICAL**: double-counted or phantom conversions; browser events in different sessions from the orders they led to
- **HIGH**: lost attribution, wrong quantities or values, a CDP identity that drifts from the session
- **MEDIUM**: consent, SSR, typing and tests

## Quick Reference

| Task | Call |
|---|---|
| Create the tracker once | `createTracker({ destination: rudderstack({ writeKey, dataPlaneUrl }), mapping: { productUrl } })` |
| Load the CDP once the session is known (and consent given) | `tracker.start(await sdk.session.ensureUserInfo())` |
| Follow the session | `onTokensUpdated` → `tracker.setUser(await sdk.getUserInfo())`; `onTokensCleared: tracker.clearUser` |
| Page view on every navigation | `tracker.page()` |
| A browsing event | `tracker.track(tracker.map.toProductViewed(product))` |
| An event with no mapper | `tracker.track("Size Guide Opened", { product_id })` |
| A server-backed event | `if (findServerEvent(events, "Coupon Applied")) tracker.track(tracker.map.toCouponApplied(data.cart, { events }))` |
| Purchase | `tracker.track(tracker.map.toOrderCompleted(order))` once payment has succeeded |
| Hosted Checkout | `initCheckout({ …, onAnalyticsEvent: tracker.fromCheckout })` |
| Without the tracker | `analytics.track(...ce.trackArgs(event))` with `ce = createAnalytics({ productUrl })` |
| Server-side | `createAnalytics({ userId, anonymousId, cookies, search })`, then a server SDK or raw HTTP |
| Consent not yet given | don't call `start()`; collect no click ids with `mapping: { enrich: false }` |

## Decision Tree

```
Where does the event come from?
│
├─ Web storefront (SPA or SSR framework) → the tracker (Setup below)
│
├─ Hosted Checkout → onAnalyticsEvent: tracker.fromCheckout
│     Don't rebuild checkout's events in the parent page.
│
├─ Mobile app → the Segment / RudderStack mobile SDK, with the same identity rules
│     (references/commerce-engine-analytics.md#mobile-apps)
│
└─ Server / SSR → createAnalytics({ userId | anonymousId, cookies, search }) and a server SDK
      (references/sending.md)

Which event is it?
│
├─ A read: page, Product Viewed / Clicked, Product List Viewed / Filtered,
│  Products Searched, Cart Viewed, Checkout Step Viewed / Completed, Payment Info Entered
│    └─ Commerce Engine doesn't record reads. Send them: map and track, no event_id.
│
├─ A mutation whose SDK result carries `events`:
│    sdk.cart:  createCart · addDeleteCartItem · deleteCart · deleteUserCart
│               updateCartAddress · applyCoupon · removeCoupon
│               addToWishlist · removeFromWishlist
│    sdk.order: createOrder · cancelOrder
│    └─ Commerce Engine already records and forwards it. Send a browser copy only if a
│       browser-side destination (an ad pixel) needs one:
│       check `error` → findServerEvent(events, name)? → map with { events } → track.
│       No entry → send nothing: nothing happened, and the server sent nothing.
│
├─ Order Completed (payment settled) → toOrderCompleted(order): event_id = order number
│
├─ Order Refunded → never from the browser (server-only; there is no mapper)
│
└─ Your own event (Size Guide Opened, Gift Wrap Selected) → tracker.track(name, properties)
```

## Setup

### 1. Create the tracker

```typescript
// lib/analytics.ts: create once, import everywhere
import { createTracker } from "@commercengine/analytics/browser";
import { rudderstack } from "@commercengine/analytics/rudderstack";
// or: import { segment } from "@commercengine/analytics/segment";

export const tracker = createTracker({
  destination: rudderstack({
    writeKey: import.meta.env.VITE_RUDDERSTACK_WRITE_KEY,
    dataPlaneUrl: import.meta.env.VITE_RUDDERSTACK_DATA_PLANE_URL,
  }),
  // destination: segment({ writeKey: import.meta.env.VITE_SEGMENT_WRITE_KEY }),

  // The mapping context createAnalytics takes: tracker.map uses it.
  mapping: {
    productUrl: ({ slug }) => (slug ? `/products/${slug}` : undefined),
    brand: () => "Acme",
  },
});
```

- `writeKey` and `dataPlaneUrl` take `string | undefined`, so environment variables go straight in. **Without them the destination is disabled**: nothing loads, every tracker call is dropped and nothing is held, so preview builds without CDP keys run clean.
- `src` (a self-hosted or proxied SDK script) and `loadOptions` (passed to the CDP's `load`) are optional.
- `tracker.map` is a `createAnalytics(mapping)` client: every mapper on it shares `productUrl`, `brand`, `enrich`.

### 2. Connect it to the session

The CDP's identity must be Commerce Engine's: Commerce Engine stores your browser events under their `userId`, else their `anonymousId`, and its own server events use the Commerce Engine user id and anonymous id. Different ids put page views and orders in different sessions.

```typescript
// lib/storefront.ts
import { BrowserTokenStorage, createStorefront } from "@commercengine/storefront";
import { tracker } from "./analytics";

export const storefront = createStorefront({
  storeId: import.meta.env.VITE_STORE_ID,
  apiKey: import.meta.env.VITE_API_KEY,
  session: {
    tokenStorage: new BrowserTokenStorage("ce_"),
    // Every token change (sign-in, sign-out, refresh): the CDP follows the session.
    onTokensUpdated: () => {
      void sdk.getUserInfo().then((user) => tracker.setUser(user));
    },
    // Tokens cleared with no new ones, such as a refused refresh.
    onTokensCleared: tracker.clearUser,
  },
});

export const publicSdk = storefront.public();
export const sdk = storefront.session();

// In the browser, once (after consent): establishes the session, then loads the CDP.
// Retries once: the first call rejects if the API refuses to refresh a stored session.
void sdk.session
  .ensureUserInfo()
  .catch(() => sdk.session.ensureUserInfo())
  .then((user) => tracker.start(user))
  .catch(() => {});
```

With the Next.js, TanStack Start, Astro or SvelteKit wrappers, `onTokensUpdated` and `onTokensCleared` go at the **top level** of the wrapper's config, and they run on the server too: read the user only in the browser (`if (typeof window === "undefined") return;`), and call `start` from client code. See `references/browser-runtime.md`.

### 3. Report page views

Call `tracker.page()` from whatever runs on every navigation. It reads `location` itself, reports one view per change of path, and ignores its argument, so a hook can pass its dependency:

```tsx
// Next.js App Router: render once in the root layout
"use client";
import { usePathname } from "next/navigation";
import { useEffect } from "react";
import { tracker } from "@/lib/analytics";

export function PageViews() {
  const pathname = usePathname();
  useEffect(() => tracker.page(pathname), [pathname]);
  return null;
}
```

TanStack Router: `router.subscribe("onResolved", () => tracker.page())`. SvelteKit: `afterNavigate(() => tracker.page())`. Astro with view transitions: `document.addEventListener("astro:page-load", () => tracker.page())`.

**Keep campaign parameters in the URL of the first page view.** Commerce Engine reads UTM parameters and ad click ids from the page view's URL to set the session's campaign. A redirect that drops the query string before the first `page()` loses the attribution.

## Key Patterns

### Browsing events: map and track

```typescript
const { data, error } = await publicSdk.catalog.getProductDetail({ product_id: slug });
if (error) throw new Error(error.message);
tracker.track(tracker.map.toProductViewed(data.product, { variant: selectedVariantId }));
```

`tracker.track` takes a mapper's envelope **whole**. (A browser SDK's own `analytics.track` doesn't: see "Without the tracker".)

### Server-backed events: gate on the response's `events`

```typescript
import { findServerEvent } from "@commercengine/analytics";

const { data, error, events } = await sdk.cart.applyCoupon({ id: cartId }, { coupon_code });
if (error) return;

if (findServerEvent(events, "Coupon Applied")) {
  tracker.track(tracker.map.toCouponApplied(data.cart, { events }));
  // properties.event_id === the server copy's event_id
}
```

`events` is `[]` on an error and when the call changed nothing worth reporting: a `createCart` that reuses the active cart has no `Cart Created`, a cancel that leaves the status unchanged has no `Order Cancelled`, removing a coupon that isn't applied has no `Coupon Removed`, a quantity change that nets to zero has no `Product Added`. No entry means no server copy, so a browser copy would report a conversion that never happened. If `events` is `undefined`, the installed SDK predates it: upgrade to storefront-sdk 0.17 or later rather than substituting `[]`.

### Product Added / Removed after `addDeleteCartItem`

`addDeleteCartItem` **sets** a line's quantity. The entry's name says whether units were added or removed, and its `quantity` is the difference; the mapper reports that and computes `value` from it. A line set to 0 is gone from the returned cart, so keep the line from before the call:

```typescript
import type { Cart, CartItem } from "@commercengine/storefront";

async function setLineQuantity(cart: Cart, product_id: string, variant_id: string | null, quantity: number) {
  const isLine = (i: CartItem) => i.product_id === product_id && (i.variant_id ?? null) === variant_id;
  const before = cart.cart_items.find(isLine);

  const { data, error, events } = await sdk.cart.addDeleteCartItem(
    { id: cart.id },
    { product_id, variant_id, quantity },
  );
  if (error) return;
  const after = data.cart.cart_items.find(isLine);

  const added = after ?? before;
  if (added && findServerEvent(events, "Product Added")) {
    tracker.track(tracker.map.toProductAdded(added, { cart: data.cart, events }));
  }
  const removed = before ?? after;
  if (removed && findServerEvent(events, "Product Removed")) {
    tracker.track(tracker.map.toProductRemoved(removed, { cart: data.cart, events }));
  }
}
```

Always pass `{ cart: data.cart }`: a `CartItem` has no currency, and the mapper matches the entry on `cart_id`, `product_id` and `variant_id`. `createCart({ items })` returns `Cart Created` only when it creates a cart, and one `Product Added` for **each line it writes**: loop over the entries (`references/mappers.md`).

### Order Completed: the order number is the id

The server records `Order Completed` when the order leaves awaiting payment: paid in full, or accepted on the customer's credit line. No storefront response carries it, so both copies use **the order number exactly as the API returns it**. Send it from the payment-return flow that already shows the shopper the result, once the payment status says so:

```typescript
// Paid in full, or accepted on the customer's credit line: what the server counts as the purchase.
const PURCHASED = ["success", "debit_scheduled", "collection_due"];

const status = await sdk.order.getPaymentStatus(orderNumber); // a plain string
if (status.error || !PURCHASED.includes(status.data.status)) return; // pending: don't send yet

const { data, error } = await sdk.order.getOrderDetails({ order_number: orderNumber });
if (error) return;
tracker.track(tracker.map.toOrderCompleted(data.order)); // event_id === data.order.order_number
```

- `createOrder` is `Order Created` (`toOrderCreated(data.order, { events })`), not a purchase. `payment_required: false` means no gateway payment, not a completed purchase: store credit can leave a bank transfer to settle first. Run the same payment-status check for it.
- A payment that is still `pending` is not a purchase. Don't start a polling loop just for analytics: reuse the return page's own bounded payment-status check, and send nothing if it ends pending.
- `Order Refunded` is server-only: there is no browser mapper.

### Hosted Checkout

```typescript
initCheckout({
  storeId: "store_xxx",
  apiKey: "ak_xxx",
  authMode: "provided", // your Storefront SDK owns the session
  // …token sync from cart-checkout/
  onAnalyticsEvent: tracker.fromCheckout,
});
```

`fromCheckout` forwards checkout's track events with your page's ad-platform identifiers (the checkout iframe is cross-origin and can't read them), drops checkout's identify events because the tracker already follows your session, and fills `Order Completed`'s `event_id` from its `order_id` when the event has none. Forward checkout's `properties` unchanged: checkout stamps server-backed events with the server's `event_id` itself. Needs `@commercengine/checkout` 0.5.0 or later.

### Identity

The tracker handles it: the anonymous id is always Commerce Engine's; a user Commerce Engine knows (`isAnonymous: false`) gets their user id, signed in or not; traits go with it only while the token carries an email or phone; an unchanged identity (a token refresh) is ignored. Without the tracker, see `references/sending.md#identity-without-the-tracker`.

Traits come from `userTraits(user)`: the email lowercased, the phone as digits with its country code (dropped when no country code is known: `UserInfo.countryCode` needs storefront-sdk 0.17.1), text trimmed, blank values left out. The server normalizes its copy of identify the same way, so ad platforms build the same match keys from both.

### Consent

`start()` is what loads the CDP: creating or importing the tracker loads nothing. Call `start()` only once the shopper allows tracking. Calls to `track()` and `fromCheckout` made before `start()` are held in memory (up to 1,000) and sent once the CDP loads, so if events from before consent mustn't reach it at all, don't make those calls until the shopper consents. Ad-platform identifiers (Meta `fbc`/`fbp`, Google `gclid`, TikTok `ttclid`, …) are read unconditionally, including click ids from the URL, so until the shopper consents to them, create the tracker with `mapping: { enrich: false }` (or per platform, `{ enrich: { tiktok: false } }`). That stops the package adding them to event context; a page view's `url` and `search` still carry the address as shown, click ids included. Commerce Engine records its own server events regardless: apply consent rules for those in your CDP.

### Test your wiring

```typescript
import { createTracker, memory } from "@commercengine/analytics/browser";
import { installBrowser, knownUser } from "@commercengine/analytics/testing";

const browser = installBrowser({ href: "https://shop.example.com/products/linen-shirt", title: "Linen Shirt" });
const destination = memory();
const tracker = createTracker({ destination, mapping: { productUrl: ({ slug }) => `/products/${slug}` } });

tracker.start(knownUser({ email: "ann@example.com" }));
tracker.track("Product Reviews Viewed", { product_id: "prod_123" });
destination.makeReady(); // the CDP and its pixels are up: held events go
// destination.calls → load, setIdentity, page, ready, track
browser.uninstall();
```

Runs under `node --test` or Vitest's node environment, with no DOM library. More in `references/browser-runtime.md#testing`.

## Common Pitfalls

| Level | Issue | Solution |
|---|---|---|
| CRITICAL | CDP `anonymousId` / `userId` aren't Commerce Engine's | Page views land in other sessions than the carts and orders they led to. Use the tracker, or set `anonymousId` from `sdk.getUserInfo()` and `identify` with the Commerce Engine user id. |
| CRITICAL | Mapping a mutation without its `events` | The browser copy has no `event_id`, so ad platforms count it and the server copy twice. Destructure `events` from the same call and pass `{ events }`. |
| CRITICAL | Sending a server-backed event without checking for its entry | Gate on `findServerEvent(events, name)`: no entry, no server copy, no conversion. |
| CRITICAL | Deriving or minting ids (`{store}.product_added.…`, a UUID, the cart id) | The only valid ids are the entry's `event_id` and, for `Order Completed`, the order number. Leave `eventId` unset. |
| CRITICAL | `Order Completed` sent after `createOrder`, or while payment is `pending` | `createOrder` is `Order Created`, and `payment_required: false` isn't a purchase on its own. Send `Order Completed` once the payment status is `success`, `debit_scheduled` or `collection_due`. |
| CRITICAL | Rebuilding Hosted Checkout's events in the parent page | Forward `onAnalyticsEvent`; checkout already maps them. |
| HIGH | Sending cart, checkout or order events "for Commerce Engine" | Commerce Engine records its own and counts its own copy. Send a browser copy only for a browser-side destination that needs it. |
| HIGH | Reads not sent (`Product Viewed`, `Cart Viewed`, search, page views) | Commerce Engine doesn't record reads. Without them its traffic and conversion metrics are empty. |
| HIGH | Campaign parameters dropped before the first page view | Keep UTM parameters and click ids in the first `page()` URL after landing. |
| HIGH | Forwarding checkout's identify events while the Storefront SDK owns the session | Two identity paths compete. `fromCheckout` drops them; a hand-written forwarder should forward `track` only. |
| HIGH | The page (a snippet or a tag manager tag) also loads the CDP and calls `identify` or `page` | The destination attaches to an SDK already on the page, but that loader's own calls bypass the tracker: an `identify` replaces the session's identity and its `page` calls add views. Let the destination load the CDP, or keep the page's loader to `load` only. |
| HIGH | Connecting Commerce Engine's server-event integration to the same CDP source the storefront sends from | Commerce Engine receives its own server events back as storefront events. Use a separate source. |
| HIGH | `Product Removed` mapped from the returned cart | A line set to 0 isn't in `data.cart`. Map the line as it was before the call. |
| HIGH | `analytics.track(event)` on a browser SDK | Spread `trackArgs`: `analytics.track(...ce.trackArgs(event))`. Only `tracker.track` takes the envelope whole. |
| HIGH | Standalone mapper called with the bound signature | Standalone is `(entity, ctx, options)`: `toProductAdded(line, {}, { cart, events })`. Prefer `tracker.map.*` or a `createAnalytics` client. |
| MEDIUM | `start()` before consent, or click ids collected before consent | `start()` only after consent; `mapping: { enrich: false }` until ad identifiers are allowed. |
| MEDIUM | Reading the user in a framework wrapper's `onTokensUpdated` on the server | Those callbacks run on the server too. Guard with `typeof window === "undefined"`; in Next.js `clientStorefront()` throws on the server. |
| MEDIUM | RudderStack `identify(...identifyArgs(event))` fails to type-check | RudderStack's `identify` takes a string user id: `if (event.userId) analytics.identify(event.userId, event.traits)`. |
| MEDIUM | Hosted Checkout properties refused by RudderStack's types | Checkout types them `Record<string, unknown>`: cast with `as ApiObject` from `@rudderstack/analytics-js` when forwarding by hand. |
| MEDIUM | No identifiers on events built during SSR | Pass `cookies` (a `Cookie` header or a `CookieAdapter`'s `get`) and `search` (the request's query string) to `createAnalytics`. |
| LOW | Throwing from instrumentation | Analytics must never break the storefront: wrap hand-written sends and their mapping in `try`/`catch`, and never `await` analytics before showing the shopper a result. |

## References

| Reference | When to Use |
|---|---|
| `references/browser-runtime.md` | Tracker options and the six methods, framework wiring and page-view hooks, what the tracker guarantees, Segment and RudderStack specifics, writing a destination, testing |
| `references/mappers.md` | Every mapper: its event, input, the SDK call it follows and its options; the `events` entry fields; property builders and custom events |
| `references/sending.md` | Without the tracker: browser SDK identity and `trackArgs`, server SDKs and raw HTTP, Hosted Checkout forwarding by hand, which field each destination deduplicates on, ad-platform identifiers, SSR |
| `references/commerce-engine-analytics.md` | What Commerce Engine needs from your events: identity, page views and campaigns, sales channels, mobile apps, connecting the CDP in the admin, checking events arrive, troubleshooting |

## See Also

- `cart-checkout/`: the cart mutations whose results carry `events`, and Hosted Checkout setup
- `orders/`: `createOrder`, `getPaymentStatus` and `cancelOrder`
- `auth/`: sign-in flows and `getUserInfo()`, whose results feed identity
- `setup/` and `ssr-patterns/`: `createStorefront`, the framework wrappers and their token callbacks
- `webhooks/`: server-to-server events for your backend, a separate channel. Don't replay webhooks into a CDP: Commerce Engine already sends its server copy.

## Documentation

- **Storefront tracking**: https://www.commercengine.io/docs/analytics/storefront-tracking
- **Browser runtime**: https://www.commercengine.io/docs/analytics/browser-runtime
- **Mapper reference**: https://www.commercengine.io/docs/hosted-checkout/analytics
- **Sessions and attribution**: https://www.commercengine.io/docs/analytics/attribution
- **Package**: https://www.npmjs.com/package/@commercengine/analytics
- **Segment E-Commerce spec (V2)**: https://segment.com/docs/connections/spec/ecommerce/v2/
- **Response `events` entry**: https://llm-docs.commercengine.io/storefront/schemas/StorefrontResponseEvent
