# Mapper Reference

Every mapper is exported in two forms:

- **Bound** (recommended): `a.toX(input, options?)` on a client. `tracker.map` is one (built from the tracker's `mapping`), and `createAnalytics(context)` returns one. The client's context (hooks, `enrich`, `cookies`, `search`, identity) applies automatically.
- **Standalone**: `toX(input, ctx?, options?)`. `ctx` is a `MapContext` and comes second, so pass `{}` when you have none: `toProductAdded(line, {}, { cart, events })`.

`toProductsSearched(query)`, `toCartViewed(cart)` and `toIdentify(source)` take no options. `findServerEvent`, `withEventId`, `userTraits` and `normalizePhone` / `normalizeEmail` are standalone only.

Every mapper returns a `TrackEvent` envelope. With the browser runtime, send it whole: `tracker.track(event)`. With a browser SDK of your own, spread it: `analytics.track(...a.trackArgs(event))`. The examples below use `const a = tracker.map`.

## Server-Backed Events

Pass the `events` of the **same** response, and send only when `findServerEvent(events, name)` finds the entry. Each mapper picks its own entry out of `events` and copies its `event_id`. An explicit, non-blank `eventId` option wins over the entry. Leave it unset unless you got the server's id some other way.

| Event | Bound mapper | Input | After this SDK call | Entry matched on | Options |
|---|---|---|---|---|---|
| `Cart Created` | `a.toCartCreated` | `data.cart` | `sdk.cart.createCart` | `cart_id` | `events`, `eventId` |
| `Cart Deleted` | `a.toCartDeleted` | the `Cart` **as it was before** the call (deleting returns no cart) | `sdk.cart.deleteCart` / `deleteUserCart` | `cart_id` | `events`, `eventId` |
| `Product Added` | `a.toProductAdded` | the `CartItem` after the call (or before it, if gone) | `sdk.cart.addDeleteCartItem`, `sdk.cart.createCart` | `cart_id`, `product_id`, `variant_id` | `cart`, `cartId`, `events`, `eventId` |
| `Product Removed` | `a.toProductRemoved` | the `CartItem` **before** the call | `sdk.cart.addDeleteCartItem` | `cart_id`, `product_id`, `variant_id` | `cart`, `cartId`, `events`, `eventId` |
| `Checkout Started` | `a.toCheckoutStarted` | `data.cart` | `sdk.cart.updateCartAddress` | `cart_id` | `orderId`, `affiliation`, `events`, `eventId` |
| `Coupon Applied` | `a.toCouponApplied` | `data.cart` | `sdk.cart.applyCoupon` | `cart_id` | `couponCode`, `events`, `eventId` |
| `Coupon Removed` | `a.toCouponRemoved` | `data.cart` | `sdk.cart.removeCoupon` | `cart_id` | `couponCode`, `events`, `eventId` |
| `Product Added to Wishlist` | `a.toProductAddedToWishlist` | the `WishlistItem` from `data.products`, or the catalog `Product` / `ProductDetail` on screen | `sdk.cart.addToWishlist` | `product_id`, `variant_id` | `variant`, `events`, `eventId` |
| `Product Removed from Wishlist` | `a.toProductRemovedFromWishlist` | the `WishlistItem` being removed, or the `Product` | `sdk.cart.removeFromWishlist` | `product_id`, `variant_id` | `variant`, `events`, `eventId` |
| `Order Created` | `a.toOrderCreated` | `data.order` | `sdk.order.createOrder` | `order_number` | `affiliation`, `events`, `eventId` |
| `Order Cancelled` | `a.toOrderCancelled` | `data.order` (an `OrderDetail`) | `sdk.order.cancelOrder` | `order_number` | `affiliation`, `events`, `eventId` |

Notes per event:

- **`Product Added` / `Product Removed`.** Pass `cart` (preferred) or `cartId`. With neither, `cart_id` isn't compared. The entry's `quantity` (the units this call added or removed) replaces the line's own quantity. `value` is `price × quantity`, rounded to 4 decimal places, and is left out when it isn't positive. A zero or missing quantity counts as 1 for `value`. `variant_id` is compared as "no variant" when both sides are `null`, `undefined` or `""`.
- **`createCart({ items })`.** Returns `Cart Created` only when it actually creates a cart, and one `Product Added` for **each line it writes**, including when it adds to the active cart it reused. Loop over the entries (below).
- **`Checkout Started`.** The server reports it **each time an address is set on the cart**, even an unchanged one, so send the browser copy from the same `updateCartAddress` result.
- **`Coupon Removed`.** The cart `removeCoupon` returns no longer carries the code, so the mapper reads it from the entry (or from `couponCode`). `coupon_id` and `discount` are left out. If an `applyCoupon` response also carries a `Coupon Removed` entry (for a code the new one replaced), map it with `a.toCouponRemoved(data.cart, { events })` as well. It reads the old code from its own entry.
- **Wishlist.** The request names a product and a variant (`variant_id: null` only for a product without variants), and the entry repeats both. `addToWishlist`, `removeFromWishlist` and `getWishlist` return `WishlistItem`s in `products` (storefront-sdk 0.17+), which the mappers accept from analytics 0.4.0. A `WishlistItem` is matched on its own product and variant. A `Product` is matched on its id and then described as the variant the entry names. Pass `variant` only to override that.

```typescript
// createCart: one Cart Created at most, and a Product Added per line written.
const created = await sdk.cart.createCart({ items });
if (!created.error) {
  const { cart } = created.data;
  if (findServerEvent(created.events, "Cart Created")) {
    tracker.track(a.toCartCreated(cart, { events: created.events }));
  }
  for (const entry of created.events) {
    if (entry.event !== "Product Added") continue;
    const line = cart.cart_items.find(
      (i) => i.product_id === entry.product_id && (i.variant_id ?? null) === entry.variant_id,
    );
    if (line) tracker.track(a.toProductAdded(line, { cart, events: created.events }));
  }
}

// Wishlist: map the WishlistItem the response returns.
const { data, error, events } = await sdk.cart.addToWishlist({ product_id, variant_id });
if (error) return;
if (findServerEvent(events, "Product Added to Wishlist")) {
  const item = data.products.find(
    (p) => p.product_id === product_id && (p.variant_id ?? null) === variant_id,
  );
  if (item) tracker.track(a.toProductAddedToWishlist(item, { events }));
}

// Delete: the response has no cart, so map the one you already hold.
const deleted = await sdk.cart.deleteCart({ id: cart.id });
if (!deleted.error && findServerEvent(deleted.events, "Cart Deleted")) {
  tracker.track(a.toCartDeleted(cart, { events: deleted.events }));
}

// Cancel: map the OrderDetail the response returns.
const cancelled = await sdk.order.cancelOrder(
  { order_number },
  { cancellation_reason: "Changed my mind", refund_mode: "original-payment-mode" },
);
if (!cancelled.error && findServerEvent(cancelled.events, "Order Cancelled")) {
  tracker.track(a.toOrderCancelled(cancelled.data.order, { events: cancelled.events }));
}
```

## Order Completed

| Event | Bound mapper | Input | When | Id | Options |
|---|---|---|---|---|---|
| `Order Completed` | `a.toOrderCompleted` | `Order` / `OrderDetail` (`getOrderDetails` → `data.order`) | payment has succeeded (`getPaymentStatus` → `status: "success"`) | `order_number`, verbatim | `affiliation`, `eventId` |

It takes no `events` option: its id never comes from a response.

## Events With No Server Id

These are built without `event_id`, because no response returns an entry for them.

| Event | Bound mapper | Input | Typical source | Options |
|---|---|---|---|---|
| `Products Searched` | `a.toProductsSearched` | the query string | your search box | none |
| `Product Viewed` | `a.toProductViewed` | `Product`, `ProductDetail`, `Item` or `WishlistItem` | `sdk.catalog.getProductDetail({ product_id })` → `data.product` | `variant` |
| `Product Clicked` | `a.toProductClicked` | `Product`, `ProductDetail`, `Item` or `WishlistItem` | a product card click | `position` (1-based), `variant` |
| `Product List Viewed` | `a.toProductListViewed` | an array of any of those | `listProducts` → `data.products`, `searchProducts` → `data.skus` | `listId`, `category` |
| `Product List Filtered` | `a.toProductListFiltered` | an array of any of those | a filtered `listProducts` | `listId`, `category`, `filters`, `sorts` |
| `Cart Viewed` | `a.toCartViewed` | `Cart` | `sdk.cart.getCart({ id })` / `getUserCart()` → `data.cart` | none |
| `Checkout Step Viewed` / `Completed` | `a.toCheckoutStepViewed` / `a.toCheckoutStepCompleted` | `Cart` | your checkout steps | `step`, `shippingMethod`, `paymentMethod` |
| `Payment Info Entered` | `a.toPaymentInfoEntered` | `Cart` | the shopper chooses a payment method (browser-only) | `step`, `shippingMethod`, `paymentMethod`, `orderId`, `eventId` |
| `Order Updated` | `a.toOrderUpdated` | `Order` / `OrderDetail` | your own order updates | `affiliation` |

List mappers set each product's `position` from its index (1-based). `filters` and `sorts` are `{ type, value }` objects.

## Products and Variants

`Product` and `ProductDetail` describe the parent product: its variants live in `variants[]`, and when it has variants its own `pricing`, `sku` and `images` are the default variant's. Pass the selected variant as an object or an id: `a.toProductViewed(data.product, { variant: selectedVariantId })`. Without one, the product's default variant (`is_default`) is used, in list events too. A resolved variant overrides `variant` / `variant_id` / `variant_slug`, and also `sku`, `price`, `image_url` and the stock and promotion flags. `currency` comes from the variant whose price is reported, then the product's pricing, then `ctx.currency`.

`Item`, `WishlistItem`, `CartItem` and `OrderItem` already describe one variant inline. An `Item`'s `slug` is the variant's when `variant_id` is set.

## What Each Event Carries

- **Product object** (every product event and every entry in `products`): `product_id`, `sku`, `name`, `variant` (variant name), `variant_id`, `variant_slug`, `variant_name`, `product_slug`, `product_type`, `brand` (from your hook), `category`, `category_ids`, `category_slugs`, `tags`, stock / backorder / subscription / promotion flags, `price` (selling price), `listing_price`, `selling_price`, `selling_price_excluding_tax`, tax fields, line discounts, subscription fields, compact `attributes` keyed by attribute key or name, `seller_id`, `quantity`, `position`, `url` (from your hook) and `image_url`. Empty slugs are left out.
- **Cart bag** (`Cart Viewed`, `Cart Created`, `Cart Deleted`, and inside `Checkout Started`): `cart_id`, `currency`, `value` / `total` (grand total), `subtotal`, `subtotal_including_tax`, tax, `shipping`, `discount` (`total_savings`, else coupon + promotion), coupon and promotion amounts and savings, loyalty and credit amounts, `cart_items_count`, `status` and `products`.
- **`Checkout Started`** adds `value` (grand total), `revenue` (subtotal), `shipping`, `tax`, `discount`, `coupon`, plus `order_id` and `affiliation` when passed.
- **Order bag** (every order event): `order_id` (the order number), `cart_id`, `checkout_id` (the same cart id, since Commerce Engine has no separate checkout id), `value` / `total` (grand total), `revenue` / `subtotal`, `shipping`, `tax`, `discount`, coupon and promotion fields, `status`, `payment_status`, `order_date`, loyalty and credit amounts, `currency` and `products`. `Order Completed` adds `subtotal`.
- **Checkout step / `Payment Info Entered`**: `checkout_id` and `cart_id` (both the cart id), `step`, `payment_method`, and `shipping_method`, derived from `cart.fulfillment_preference` (delivery provider / courier, collect-in-store pickup location, or both). `Payment Info Entered` adds `order_id` when passed.
- **`Coupon Applied` / `Removed`**: `cart_id`, `coupon_id` (Applied only), `coupon_name` and `coupon_code` (both the code), `discount` (Applied only) and `currency`.

Addresses, shipments, raw promotion objects, inventory and seller details are left out by default. Add them yourself only when a destination needs them. Non-finite numbers (`Infinity`, `NaN`) are stripped from every bag.

## The `events` Entries

`events` is `StorefrontResponseEvent[]`. Every entry has `event` (the discriminator) and `event_id` (a server-issued ULID), plus:

| `event` | Other fields |
|---|---|
| `Cart Created`, `Cart Deleted`, `Checkout Started` | `cart_id` |
| `Product Added`, `Product Removed` | `cart_id`, `product_id`, `variant_id` (`null` when the product has no variants), `quantity` (units added or removed) |
| `Coupon Applied`, `Coupon Removed` | `cart_id`, `coupon_code` |
| `Order Created` | `order_number`, `cart_id` (`null` when the order didn't come from a cart) |
| `Order Cancelled` | `order_number` |
| `Product Added to Wishlist`, `Product Removed from Wishlist` | `product_id`, `variant_id` |

The methods that return `events` are listed in the Decision Tree in `SKILL.md`. Every other SDK method keeps the plain `ApiResult<T>`, without `events` in its type. Code that builds these results itself (test doubles, wrappers) must now include `events` (for example `events: []`).

## `findServerEvent(events, name, match?)`

It returns the first entry with that name whose fields equal every defined key of `match`, typed for that event, or `undefined`. Keys left `undefined` aren't compared. It accepts `undefined` and never throws: it skips anything that isn't an object, or whose event name or `match` fields differ. It doesn't check that the entry carries an `event_id`, so code that builds `events` itself (test doubles, wrappers) must include one.

```typescript
const entry = findServerEvent(events, "Product Added", { cart_id: cart.id, product_id, variant_id: null });
entry?.quantity; // typed: number
```

## Custom Events and `trackEvent`

`a.trackEvent(name, properties)` builds any event. For a name in the Segment e-commerce spec, the properties are checked against the event and a field it doesn't define is refused. A name outside the spec takes any properties, and from 0.4.1 the envelope keeps the type you gave them. Use it for spec events with no source entity (`Promotion Viewed` / `Clicked`, `Coupon Entered` / `Denied`, `Product Shared`, `Cart Shared`, `Product Reviewed`, `Wishlist Product Added to Cart`) and for your own events. With the tracker you can also skip the builder: `tracker.track("Size Guide Opened", { product_id })`.

Don't send an event Commerce Engine records itself this way (`Cart Updated`, `Cart Created`, `Order Created`, …): it would reach your destinations twice. For those, use the mapper with the response's `events`.

The bound property builders inherit your hooks: `a.productProperties(source, { variant, position })`, `a.cartItemProperties(item)`, `a.orderItemProperties(item)`, `a.cartProperties(cart)`, `a.checkoutStepProperties(cart, options)`, `a.paymentInfoEnteredProperties(cart, options)` and `a.orderProperties(order, { affiliation })`. Reuse them instead of rebuilding cart or order fields:

```typescript
// Your own event, with the canonical cart fields:
tracker.track(a.trackEvent("Gift Wrap Selected", { ...a.cartProperties(cart), gift_wrap: "premium" }));

// A spec event with no source entity:
tracker.track(a.trackEvent("Promotion Viewed", { promotion_id: "promo_1", name: "Sale" }));

// A coupon the API refused (no server copy, so no event_id):
const { error } = await sdk.cart.applyCoupon({ id: cart.id }, { coupon_code });
if (error) {
  tracker.track(a.trackEvent("Coupon Denied", { cart_id: cart.id, coupon_name: coupon_code, reason: error.message }));
}
```

An event built with `trackEvent` carries no `event_id`. `withEventId(properties, explicitId?, knownId?)` adds one, preferring a non-blank `explicitId` over `knownId`, and returns the properties unchanged when neither applies; use it only with an id the server gave you.

To type your own events strictly, augment the spec map:

```typescript
import type { CartProperties } from "@commercengine/analytics";

declare module "@commercengine/analytics" {
  interface EcommerceEventProperties {
    "Gift Wrap Selected": CartProperties & { gift_wrap: string };
  }
}
```

## Types (0.4.1)

- Property shapes (`SegmentProduct`, `CartProperties`, `OrderProperties`, every `…Properties`) are types of JSON values (`PropertyValue`, `PropertyObject`), not interfaces. `EcommerceEventProperties` is still an interface, for augmentation.
- An envelope's `context` is `AmbientIdentifiers` (text values) when the mapping context gave no `context`, or one of text values only; `SegmentContext` otherwise. With the first, `analytics.track(...a.trackArgs(event))` type-checks against `@rudderstack/analytics-js` and `@segment/analytics-next` with no cast. A `context` of your own with non-text values is for a server or HTTP send; cast the options if you pass such an event to a browser SDK.
- `userTraits` returns `UserTraits` and `toIdentify` returns `IdentifyEvent<UserTraits>`.
- `ProductSource` is `Product | ProductDetail | Item | WishlistItem`.

## Upgrading from 0.2.x

Commerce Engine's server copies now carry the response's `event_id`, and the order number for `Order Completed`, so a page on 0.2.x (which derives ids such as `{store}.order_completed.{order}`) no longer deduplicates. Upgrade to 0.4.1 with storefront-sdk 0.17 or later:

- Delete `storeId` from `createAnalytics` (a type error since 0.3.0). The SDK's own `createStorefront({ storeId })` is unchanged.
- Pass `{ events }` from the same response to every server-backed mapper, and gate on `findServerEvent`.
- `toOrderRefunded` is gone: refunds are server-only. The id derivation API (`deriveEventId`, `buildEventId`, `eventSlug`, …) is gone too.
- `withEventId(properties, explicitId?, knownId?)` replaces `withEventId(eventName, properties, ctx, explicitId?)`.
- `Cart Created`, `Cart Deleted` and `Order Created` are typed entries of `EcommerceEventProperties`: remove any declaration merge that typed them differently.

Then confirm once in a destination (for example Meta Events Manager's test events) that the browser and server copies of one event arrive with the same `event_id`.
