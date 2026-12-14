# Sending Without the Tracker, Deduplication Fields and Identifiers

Use this when the browser runtime doesn't fit: you load the CDP yourself, you send from a server, or you post to an HTTP endpoint. A mapper returns the Segment / RudderStack **HTTP Tracking API** payload (`{ type: "track", event, properties, context }`), not a browser SDK's argument list, so dispatch it the way your target expects.

```typescript
// lib/analytics.ts
import { createAnalytics } from "@commercengine/analytics";

export const ce = createAnalytics({
  productUrl: ({ slug }) => (slug ? `/products/${slug}` : undefined),
});
```

## Browser SDKs

```typescript
analytics.track(...ce.trackArgs(ce.toCartViewed(cart)));
```

`trackArgs(event)` returns `[event.event, event.properties, { context } | undefined]`. The third element carries the collected ad-platform identifiers, so spread all three. Identity is ambient: the SDK attaches the `userId` / `anonymousId` it holds. `trackArgs` leaves out the envelope's identity, `timestamp` and `messageId`, which is why the deduplication id travels in `properties.event_id`. Never pass the envelope itself (`analytics.track(event)`): the SDK reads it as the event name.

From 0.4.1 these calls type-check against `@rudderstack/analytics-js` and `@segment/analytics-next` with no cast, as long as the mapping context gives no `context` of its own with non-text values.

### Identity without the tracker

Set the CDP's identity from the Commerce Engine session on start-up and on every token change (sign-in, sign-up, sign-out), so browser events land in the same sessions as Commerce Engine's server events. The tracker does all of this, and skips unchanged identities; these helpers mirror what its destinations do:

```typescript
// RudderStack
import type { UserTraits } from "@commercengine/analytics";
import { RudderAnalytics } from "@rudderstack/analytics-js";

export const analytics = new RudderAnalytics();
analytics.load(import.meta.env.VITE_RUDDERSTACK_WRITE_KEY, import.meta.env.VITE_RUDDERSTACK_DATA_PLANE_URL);

export function setIdentity(anonymousId: string, userId?: string, traits?: UserTraits): void {
  // identify merges into the stored traits, so clear them first, and the previous user id when
  // this visitor has none. Keep the session; the anonymous id is set right after.
  analytics.reset({ entries: { userId: userId === undefined, userTraits: true, sessionInfo: false } });
  analytics.setAnonymousId(anonymousId);
  if (userId) analytics.identify(userId, traits ?? {}); // an anonymous visitor has no userId
}

// When the SDK ends the session (onTokensCleared), drop the old identity too.
export function clearIdentity(): void {
  analytics.reset({ entries: { userId: true, userTraits: true, sessionInfo: false } });
}
```

```typescript
// Segment: Analytics.js issues a new anonymous id when a different user is identified,
// so clear its identity first, then set Commerce Engine's.
import type { UserTraits } from "@commercengine/analytics";
import { AnalyticsBrowser } from "@segment/analytics-next";

export const analytics = AnalyticsBrowser.load({ writeKey: import.meta.env.VITE_SEGMENT_WRITE_KEY });

export async function setIdentity(anonymousId: string, userId?: string, traits?: UserTraits): Promise<void> {
  // Wait for Analytics.js: while it loads, Segment runs a buffered setAnonymousId before a
  // buffered reset, which would then clear it.
  const [instance] = await analytics;
  instance.reset();
  instance.setAnonymousId(anonymousId);
  if (userId) await instance.identify(userId, traits ?? {});
}

// When the SDK ends the session (onTokensCleared), drop the old identity too.
export async function clearIdentity(): Promise<void> {
  const [instance] = await analytics;
  instance.reset();
}
```

```typescript
// Either CDP: call on start-up and from the SDK's onTokensUpdated. Send the first page view
// after it resolves, so the CDP has Commerce Engine's ids before it.
export async function syncAnalyticsIdentity(): Promise<void> {
  try {
    await sdk.ensureAccessToken();
    const info = await sdk.getUserInfo(); // null without a session
    if (!info) return;
    const event = ce.toIdentify(info);
    await setIdentity(info.anonymousId, event.userId, event.traits);
  } catch (error) {
    console.warn("Analytics identity sync failed", error); // never interrupt the storefront
  }
}
```

- `toIdentify` sets `userId` only for a user who isn't anonymous (`is_anonymous` / `isAnonymous`), not by login state: a signed-out but known shopper stays identified. It takes a `verifyOtp` or `loginWithPassword` result's content, a `User`, or the `UserInfo` from `sdk.getUserInfo()`. Tokens never become traits.
- `identify(...ce.identifyArgs(event))` fits Segment's types. RudderStack's `identify` takes the user id as a string, so guard it: `if (event.userId) analytics.identify(event.userId, event.traits)`.
- Never call `identify(undefined, traits)`. An anonymous visitor's id goes through the CDP's anonymous-id API.
- Call `analytics.page()` on every page load and client-side route change, with the campaign parameters still in the URL of the first one.

## Server SDKs and Raw HTTP

A server has no ambient session, no `document.cookie` and no address bar. Put identity on the envelope, and read identifiers from the request:

```typescript
import { createAnalytics, findServerEvent } from "@commercengine/analytics";

const server = createAnalytics({
  userId,                                              // a server SDK needs userId or anonymousId
  cookies: request.headers.get("cookie") ?? undefined, // or a getter, such as a CookieAdapter's get
  search: new URL(request.url).search,                 // click ids from the request's query string
});

const { data, error, events } = await sdk.cart.applyCoupon({ id: cartId }, { coupon_code });
if (error) return;
if (findServerEvent(events, "Coupon Applied")) {
  const event = server.toCouponApplied(data.cart, { events });

  // Server SDK object form (@segment/analytics-node, @rudderstack/rudder-sdk-node):
  nodeAnalytics.track({
    userId: event.userId,
    event: event.event,
    properties: event.properties,
    context: event.context,
  });

  // Or raw HTTP: POST the envelope unchanged, with your CDP's auth headers.
  await fetch("https://cdp.example.com/v1/track", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(event),
  });
}
```

To set `messageId` or `timestamp` on one envelope (never as defaults, which would make a CDP drop later events as duplicates), use `ce.withEventMetadata(event, { messageId: crypto.randomUUID(), timestamp: new Date().toISOString() })`.

## Hosted Checkout by Hand

Cart and checkout calls inside Hosted Checkout don't return `events` to your code. Checkout emits its own envelopes, `track` and `identify`, through `onAnalyticsEvent` (`@commercengine/checkout` 0.5.0+). Its iframe is cross-origin and can't read your first-party cookies, so attach your page's identifiers while forwarding.

When your Storefront SDK owns the session (`authMode: "provided"`), forward `track` only. The SDK's token changes drive `identify`:

```typescript
import { initCheckout } from "@commercengine/checkout";
import type { AnalyticsEvent } from "@commercengine/checkout";
import type { ApiObject } from "@rudderstack/analytics-js";
import { ce } from "./lib/analytics";

initCheckout({
  storeId: "store_xxx",
  apiKey: "ak_xxx",
  authMode: "provided",
  // Plus the token wiring of provided mode (initial tokens, onTokensUpdated both ways, and a new
  // session from the SDK's onTokensCleared): see cart-checkout/references/hosted-checkout.md.
  onAnalyticsEvent: (event: AnalyticsEvent) => {
    if (event.type !== "track") return;
    // Checkout types properties as Record<string, unknown>: Segment takes them as they are,
    // RudderStack's types need the cast.
    analytics.track(event.event, event.properties as ApiObject, ce.ambientContext());
  },
});
```

When checkout owns the session (`authMode: "managed"`), forward its identify envelopes too: `identify(event.userId, event.traits)` when `event.userId` is set, otherwise set `event.anonymousId` through the CDP's anonymous-id API.

- Use the bound `ce.ambientContext()`: it applies the client's `enrich` and `cookies`, so a consent opt-out covers forwarded events too. Both forms return `undefined` when there is nothing to attach.
- Forward `event.properties` unchanged. Checkout builds its envelopes with the same mappers and stamps each server-backed event with the `event_id` from its own mutation's `events`. Don't derive, overwrite or strip `event_id`. An envelope without one is an event with no server copy to match.
- With the tracker, all of this is `onAnalyticsEvent: tracker.fromCheckout`.

## Which Field Each Destination Deduplicates On

The browser copy and the server copy share `properties.event_id`, and both use `properties.order_id` for the order number. Their `messageId`s always differ. Check that each destination reads the shared field:

| Destination | Meta event ID taken from | What to do |
|---|---|---|
| RudderStack Facebook Pixel and Conversions | `properties.event_id`, falling back to `messageId` | nothing |
| Segment Facebook Conversions API (Actions) | its Event ID field, which defaults to `messageId` | map Event ID to `properties.event_id` |
| Segment Facebook Pixel (classic, device mode) | always `messageId` | it can't carry the server's id; deduplication needs a destination that reads `properties.event_id` |

GA4 doesn't use an event id for purchases: it matches them on `transaction_id`, which Segment and RudderStack fill from `properties.order_id`. The order mappers set `order_id` to the order number, so it already matches the server's copy.

Confirm once, in a destination's test view (for example Meta Events Manager's test events), that the browser and server copies of one event arrive with the same `event_id`.

## Destination Identifiers, Collected Automatically

Ad platforms match a conversion to the click that caused it with an identifier their tag wrote into a first-party cookie, or a click id on the landing URL. Every **track** mapper collects whatever is available and puts it at the **top level of `context`**, where destinations read it. `trackArgs` delivers it as the third argument. Identify envelopes aren't enriched.

| Platform | `context` keys | Read from |
|---|---|---|
| Meta | `fbc`, `fbp` | `_fbc`, `_fbp` cookies |
| Google | `gclid`, `gbraid`, `wbraid`, `ga_client_id` | URL params; `_gcl_aw` and `_ga` cookies |
| TikTok | `ttclid`, `ttp` | URL param; `_ttp` cookie |
| Snapchat | `sccid`, `scid` | `ScCid` (or `sc_click_id`) URL param; `_scid` cookie |
| Reddit | `rdt_cid`, `rdt_uuid` | URL param; `_rdt_uuid` cookie |
| Microsoft | `msclkid` | URL param |
| LinkedIn | `li_fat_id` | URL param |
| X / Twitter | `twclid` | URL param |
| Pinterest | `epik` | URL param, else `_epik` cookie |

- Absent identifiers are left out: no placeholders, no empty strings.
- Meta's `context.fbc` / `context.fbp` are confirmed against RudderStack's Facebook Conversions destination. The others use each platform's conventional key, so check your destination's field mapping before relying on them.
- `fbc` is read only from the `_fbc` cookie the Meta pixel writes; the package never builds one from `fbclid`. Only Google's default cookie names (`_ga`, `_gcl_aw`) are read.
- Click ids exist only on the landing page's URL. The package reads them and doesn't persist them; it never writes cookies or storage. For an event you send later, pass the query string of the page the event was made on as `search` (the tracker does this for you).
- Collection never throws: a blocked `document.cookie`, a failing getter or one platform erroring leaves the event unenriched.

`ce.ambientContext()` returns `{ context }` for an envelope the package didn't build (Hosted Checkout's); `ce.readAmbientIdentifiers()` returns the context object itself. On a client, a `search` passed to either takes the place of the client's own.

### Consent

Collection is unconditional: click ids are read from the URL even before a consent dialog resolves. Enforce consent yourself:

```typescript
const noTracking = createAnalytics({ enrich: false });                 // collect nothing
const noTikTok = createAnalytics({ enrich: { tiktok: false } });       // one platform off
const pinnedFbp = createAnalytics({ context: { fbp: "fb.1.123.456" } }); // explicit values win
const once = ce.withContext({ enrich: false });                        // one-event override
analytics.track(...once.trackArgs(once.toCartViewed(cart)));
```

Platform names for `enrich` are `meta`, `google`, `tiktok`, `snapchat`, `reddit`, `microsoft`, `linkedin`, `twitter` and `pinterest` (exported as `ENRICHER_NAMES`). `withContext` merges nested `context` objects: an explicit value wins, and `undefined` leaves the client's value in place. With the tracker, set `mapping: { enrich: false }`, and don't call `start()` until the shopper allows tracking.

### Server-side rendering

During SSR there is no `document.cookie` or `window.location`, so events carry no identifiers unless you pass `cookies` (a `Cookie` header string or a getter) and `search` (the request URL's query string) to `createAnalytics`, a mapper's context, `ambientContext` or `readAmbientIdentifiers`.
