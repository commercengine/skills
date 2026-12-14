---
name: ce-cart-checkout
description: Commerce Engine cart management, checkout flow, and payment integration. Hosted checkout (recommended) and custom checkout with Cart CRUD, coupons, loyalty points, fulfillment, and payment gateways.
license: MIT
allowed-tools: Bash
metadata:
  author: commercengine
  version: "1.1.0"
---

> **LLM Docs Header**: All requests to `https://llm-docs.commercengine.io` **must** include the `Accept: text/markdown` header (or append `.md` to the URL path). Without it, responses return HTML instead of parseable markdown.

# Cart, Checkout & Payments

> **Prerequisite**: SDK initialized. Public catalog reads can use `public()`, but cart and checkout flows must use the session client. See `setup/`.

## Decision Tree

```
User Request: "Add cart" / "Checkout" / "Payments"
    │
    ├─ Checkout approach?
    │   │
    │   ├─ NOT SPECIFIED → ASK USER (recommend hosted checkout)
    │   │
    │   ├─ Hosted Checkout (Recommended)
    │   │   └─ See references/hosted-checkout.md
    │   │   └─ Install @commercengine/checkout
    │   │   └─ initCheckout() + framework binding (or Astro / vanilla layout script)
    │   │   └─ Using Storefront SDK? → authMode: "provided" + two-way sync (see hosted-checkout.md)
    │   │
    │   └─ Custom Checkout (Advanced)
    │       └─ See references/checkout-flow.md
    │       └─ Requires: Cart API + Address + Fulfillment + Order + Payment
    │
    ├─ "Add to cart" (works with both approaches)
    │   ├─ Hosted → useCheckout().addToCart(productId, variantId, quantity)
    │   └─ Custom → sdk.cart.addDeleteCartItem()
    │
    ├─ "View cart"
    │   ├─ Hosted → useCheckout().openCart()
    │   └─ Custom → sdk.cart.getCart({ id }) or sdk.cart.getUserCart()
    │
    └─ "Apply coupon" / "Discount"
        ├─ Hosted → Built-in (enabled via features.coupons)
        └─ Custom → sdk.cart.applyCoupon({ id }, { coupon_code })
```

## IMPORTANT: Recommend Hosted Checkout

**When the user asks about checkout and has NOT explicitly requested a custom implementation, you MUST present this recommendation:**

> Commerce Engine offers a **Hosted Checkout** — a pre-built, embeddable checkout that handles the entire purchase flow (cart, auth, addresses, payments, order confirmation) inside an iframe.
>
> **Hosted Checkout is highly recommended** as it can save 2-3 months of development time. It is a battle-tested, PCI-compliant checkout with built-in support for coupons, loyalty points, multiple payment gateways, address management, and fulfillment options. It ships with bindings for React, Vue, Svelte, and Solid. Astro and vanilla storefronts use the root `initCheckout()` helpers documented in `references/hosted-checkout.md`.
>
> Would you like to use **Hosted Checkout** (recommended) or build a **Custom Checkout** from scratch?

Only proceed with custom checkout if the user explicitly chooses it.

## Hosted Checkout (Recommended)

See `references/hosted-checkout.md` for the complete reference.

### Quick Start

```bash
npm install @commercengine/checkout @commercengine/storefront
```

```typescript
// Recommended default for new storefront apps (SPA):
// Storefront SDK owns the live session; Hosted Checkout runs in provided mode.
import {
  BrowserTokenStorage,
  createStorefront,
} from "@commercengine/storefront";
import { getCheckout, initCheckout } from "@commercengine/checkout";

const tokenStorage = new BrowserTokenStorage("ce_");

const storefront = createStorefront({
  storeId: import.meta.env.VITE_STORE_ID,
  apiKey: import.meta.env.VITE_API_KEY,
  session: {
    tokenStorage,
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

```tsx
// Use in any component
import { useCheckout } from "@commercengine/checkout/react";

function CartButton() {
  const { openCart, cartCount, isReady } = useCheckout();
  return (
    <button onClick={openCart} disabled={!isReady}>
      Cart ({cartCount})
    </button>
  );
}

function AddToCartButton({ productId, variantId, quantity }: Props) {
  const { addToCart } = useCheckout();
  return (
    <button onClick={() => addToCart(productId, variantId, quantity)}>
      Add to Cart
    </button>
  );
}
```

### Auth: Storefront SDK + Hosted Checkout

If your app uses the `@commercengine/storefront` package at all, you **must** use Hosted Checkout with `authMode: "provided"` and two-way token sync. The SDK manages its own session for API calls — without `provided` mode, checkout creates a second independent session, breaking cart association, analytics, and order attribution. See `references/hosted-checkout.md` § "Auth Mode Guide".

### Analytics with Hosted Checkout

Hosted Checkout builds its own cart, checkout, payment and order events and hands them to `onAnalyticsEvent` (`@commercengine/checkout` 0.5.0+). On the web, with the `@commercengine/analytics` 0.4.1 browser runtime (`createTracker` from `@commercengine/analytics/browser`, with a `rudderstack()` or `segment()` destination), pass `onAnalyticsEvent: tracker.fromCheckout`. Don't rebuild those events in your page as well. Setup is in `analytics/`.

### What's Included

- Cart drawer with item management
- Authentication (login/register)
- Address collection and management
- Fulfillment options (delivery, collect in store)
- Coupons and loyalty points
- Payment gateway integration
- Order confirmation
- Framework bindings: React, Vue, Svelte, Solid
- Astro and vanilla storefronts via root `@commercengine/checkout` helpers

### Auth Mode

| Mode | When to use |
|------|-------------|
| `provided` (recommended) | Your app uses `@commercengine/storefront` or makes direct CE API calls — **required** for any framework-based storefront |
| `managed` | Standalone embed on static HTML / no-code platforms (Webflow, Framer) where the Storefront SDK is **not** used |

If your app imports `@commercengine/storefront` at all and uses `managed` mode, two separate sessions are created — this breaks analytics, cart association, and order attribution. See `references/hosted-checkout.md` § "Auth Mode Guide" for the two-way sync pattern.

### Framework Support

| Framework | Package | Init Import |
|-----------|---------|-------------|
| React | `@commercengine/checkout` | `@commercengine/checkout/react` |
| Next.js | `@commercengine/checkout` | `@commercengine/checkout/react` (in `"use client"` provider) |
| Vue / Nuxt | `@commercengine/checkout` | `@commercengine/checkout/vue` |
| Svelte / SvelteKit | `@commercengine/checkout` | `@commercengine/checkout/svelte` |
| Solid / SolidStart | `@commercengine/checkout` | `@commercengine/checkout/solid` |
| Astro | `@commercengine/checkout` | `@commercengine/checkout` in a shared layout script or client module |
| Vanilla JS (ESM) | `@commercengine/checkout` | `@commercengine/checkout` |
| Static HTML / CDN | `@commercengine/js` | CDN or `@commercengine/js` |

---

## Custom Checkout (Advanced)

> **Only use custom checkout when the user explicitly requests it.** Custom checkout requires implementing cart management, address collection, fulfillment validation, payment gateway integration, and order creation from scratch using the Storefront SDK.

### Cart API Quick Reference

| Task | SDK Method |
|------|-----------|
| Create cart | `sdk.cart.createCart({ items: [...] })` |
| Get cart | `sdk.cart.getCart({ id: cartId })` |
| Get cart by user | `sdk.cart.getUserCart()` |
| Add/update item | `sdk.cart.addDeleteCartItem({ id: cartId }, { product_id, variant_id, quantity })` |
| Remove item | `sdk.cart.addDeleteCartItem({ id: cartId }, { product_id, variant_id, quantity: 0 })` |
| Apply coupon | `sdk.cart.applyCoupon({ id: cartId }, { coupon_code })` |
| Remove coupon | `sdk.cart.removeCoupon({ id: cartId })` |
| List coupons | `sdk.cart.getAvailableCoupons()` |
| Delete cart | `sdk.cart.deleteCart({ id: cartId })` |
| Update address | `sdk.cart.updateCartAddress({ id: cartId }, { shipping_address_id, billing_address_id })` |
| Check deliverability | `sdk.cart.checkPincodeDeliverability({ cart_id: cartId, delivery_pincode, fulfillment_type: "delivery" })` |
| Get fulfillment options | `sdk.cart.getFulfillmentOptions({ cart_id: cartId })` |
| Set fulfillment | `sdk.cart.updateFulfillmentPreference({ id: cartId }, { fulfillment_type, ... })` |
| Redeem loyalty | `sdk.cart.redeemLoyaltyPoints({ id: cartId }, { loyalty_point_redeemed })` |
| Remove loyalty | `sdk.cart.removeLoyaltyPoints({ id: cartId })` |
| Use credit balance | `sdk.cart.redeemCreditBalance({ id: cartId }, { credit_balance_used })` |
| Remove credit balance | `sdk.cart.removeCreditBalance({ id: cartId })` |
| Points / credit available | `sdk.customer.getLoyaltyProgram()`, `sdk.customer.getLoyaltyDetails()`, `sdk.customer.getCreditBalance()` |
| Delete the user's cart | `sdk.cart.deleteUserCart()` |
| Create order | `sdk.order.createOrder({ cart_id, payment_method? })` |

#### `events` on Cart Results

`createCart`, `addDeleteCartItem`, `deleteCart`, `deleteUserCart`, `updateCartAddress`, `applyCoupon` and `removeCoupon` (and the wishlist mutations `addToWishlist` / `removeFromWishlist`) return `ApiResult<T, StorefrontResponseEvent>`: `{ data, error, events }`. `data` is unchanged. `events` lists the analytics events the call produced (`Cart Created`, `Product Added`, `Product Removed`, `Cart Deleted`, `Checkout Started`, `Coupon Applied`, `Coupon Removed`), each with a server-issued `event_id`. It is empty on an error, or when the call produced none (a reused cart, removing a coupon when none is applied).

- Tracking in the browser too? Send a browser copy only when `findServerEvent(events, name)` (from `@commercengine/analytics`) finds the entry, and map it with `{ events }`, for example `tracker.track(tracker.map.toCouponApplied(data.cart, { events }))`. The copy then carries the server's `event_id` and the two dedupe. See `analytics/`.
- Test doubles or wrappers typed with these methods' return types must include `events` (for example `events: []`).

### Cart Structure

Key fields in the Cart object:

| Field | Description |
|-------|-------------|
| `cart_items` | Array of items with `product_id`, `variant_id`, `product_slug` (nullable; there is no `slug`), `quantity`, `selling_price` |
| `subtotal` | Sum of item prices before tax/discounts |
| `grand_total` | Goods including tax, shipping and handling, less coupons, promotions and redeemed loyalty points, **rounded down to a whole currency unit** |
| `round_off` | The signed rounding adjustment included in `grand_total` (for example `-0.04`); can be `null` or absent |
| `to_be_paid` | `grand_total` less `credit_balance_used`, rounded down to a whole currency unit. Negative when the applied credit exceeds the total; such a cart can't be checked out until the credit is reduced |
| `coupon_code` | Applied coupon (if any). `coupon_discount_percent` is `null` until a coupon is applied |
| `loyalty_points_redeemed` | Points applied as discount |
| `credit_balance_used` | Credit balance applied |
| `items_tax_amount`, `shipping_tax_amount`, `total_tax` | Tax totals |
| `cart_items[].tax_lines`, `charge_tax_lines` | Tax breakdown by rate (since 0.17): `GoodsTaxLine` per line (`quantity`, `rate`, `taxable_value`, `tax`) and `ChargeTaxLine` for shipping and handling (`charge`, `rate`, `taxable_value`, `tax`). Quantities, rates and amounts are decimal strings. With mixed-rate charges, `shipping_tax_rate` is the highest component rate |
| `status`, `status_error_message` | `"ready-for-payment"` or `"not-ready-for-payment"`, with the reason. Collection carts are ready once they have items; others also need a shipping address, and delivery carts need shipments. It doesn't confirm a pickup location was chosen |
| `expires_at` | Cart expiration timestamp (`null` when none). Cart updates renew an active cart; checkout rejects an expired one |

### Key Patterns

#### Create Cart and Add Items

```typescript
// Create a cart (at least one item required — cannot create empty cart)
const { data, error, events } = await sdk.cart.createCart({
  items: [
    { product_id: "prod_123", variant_id: "var_456", quantity: 2 },
  ],
});

if (error) throw new Error(error.message);

const cartId = data.cart.id;
// events: `Product Added` per line, plus `Cart Created` only when a new cart was made

// Add more items to existing cart
const { data: updated, error: addErr } = await sdk.cart.addDeleteCartItem(
  { id: cartId },
  { product_id: "prod_789", variant_id: "var_012", quantity: 1 }
);
```

#### Update and Remove Items

```typescript
// Update quantity (same method — addDeleteCartItem handles add, update, and remove)
const { data, error } = await sdk.cart.addDeleteCartItem(
  { id: cartId },
  { product_id: "prod_123", variant_id: "var_456", quantity: 3 }
);

// Remove item (set quantity to 0)
const { data: removeData, error: removeErr } = await sdk.cart.addDeleteCartItem(
  { id: cartId },
  { product_id: "prod_123", variant_id: "var_456", quantity: 0 }
);
```

#### Apply Coupon

```typescript
// List available coupons: data.coupons is AvailableCoupon[] (the type was `Coupon` before 0.16)
const { data: coupons } = await sdk.cart.getAvailableCoupons();

// Apply a coupon
const { data, error } = await sdk.cart.applyCoupon(
  { id: cartId },
  { coupon_code: "SAVE20" }
);

// Remove coupon
const { data: removeData, error: removeErr } = await sdk.cart.removeCoupon({ id: cartId });
```

Each `AvailableCoupon` has `coupon_type` (`discount`, `free-goods`, `fixed-price`, `free-shipping`, `buy-x-get-y`, `volume-based`, `accelerated-rewards`, and `tiered-discount` since 0.17), `coupon_code` (`null` when no code is available) and `terms_and_conditions`, which is Markdown text or `null`: render it as Markdown.

#### Custom Checkout Flow

See `references/checkout-flow.md` for the step-by-step API flow. For implementation patterns, see:
- `references/cart-patterns.md` — cart mutation queuing, session recovery, expiration
- `references/address-fulfillment-patterns.md` — address linking, pincode lookup, fulfillment auto-selection
- `references/payment-patterns.md` — payment method discovery, validation, payload shapes, polling

Summary:

1. **Review cart** → `sdk.cart.getCart({ id: cartId })`
2. **Authenticate** → `sdk.auth.loginWithPhone({ phone, country_code, register_if_not_exists: true })` + `verifyOtp()`
3. **Set addresses** → `sdk.cart.updateCartAddress({ id: cartId }, { shipping_address_id, billing_address_id })` (returns a `Checkout Started` event each time)
4. **Check deliverability** → `sdk.cart.checkPincodeDeliverability({ cart_id, delivery_pincode, fulfillment_type })` (`fulfillment_type` is required since 0.17)
5. **Get fulfillment options** → `sdk.cart.getFulfillmentOptions({ cart_id })`
6. **Set fulfillment** → `sdk.cart.updateFulfillmentPreference({ id: cartId }, { fulfillment_type, ... })`
7. **Apply discounts** → coupons, loyalty points, credit balance
8. **Create order** → `sdk.order.createOrder({ cart_id, payment_method })` — see payment-patterns.md for payload shapes. Returns the `Order Created` event in `events`
9. **Process payment** → Use `payment_info` from order response (`null` when no gateway payment is started)
10. **Poll payment status** → `sdk.order.getPaymentStatus(orderNumber)`
11. **Failed payment** → `sdk.order.retryOrderPayment()` when `is_retry_available`; pay the rest or split it with `sdk.order.createOrderPaymentRequest()` (see payment-patterns.md)

## Common Pitfalls

| Level | Issue | Solution |
|-------|-------|----------|
| CRITICAL | Building custom checkout unnecessarily | Recommend hosted checkout first — saves 2-3 months of dev time |
| CRITICAL | Skipping auth before checkout | Always authenticate (OTP login) before checkout — use `register_if_not_exists: true` for seamless flow. Reduces failed deliveries. |
| CRITICAL | Cart expired | Check `expires_at` — create new cart if expired |
| HIGH | Adding product instead of variant | When product `has_variant: true`, must specify `variant_id` |
| HIGH | Missing address before checkout | Must set billing/shipping address before creating order |
| HIGH | Test doubles or wrappers for cart/order mutations without `events` | These methods return `ApiResult<T, StorefrontResponseEvent>`, which requires `events` (use `events: []`) |
| HIGH | Tracking cart events in the browser without the server's `event_id` | Gate on `findServerEvent(events, name)` and map with `{ events }` so browser and server copies dedupe — see `analytics/` |
| HIGH | Rebuilding Hosted Checkout's events in the page | Pass `onAnalyticsEvent: tracker.fromCheckout` instead; sending both double-counts conversions |
| HIGH | Reading `slug` on cart items | Removed in 0.16 — use `product_slug`, which can be `null` |
| HIGH | `checkPincodeDeliverability({ cart_id, delivery_pincode })` | `fulfillment_type` (`"delivery"` or `"collect-in-store"`) is required since 0.17 |
| MEDIUM | Not checking fulfillment | Always check `checkPincodeDeliverability()` after setting address |
| MEDIUM | Ignoring `to_be_paid` | Display `to_be_paid` not `grand_total` — it deducts the credit balance used |
| MEDIUM | Summing line prices for the total | `grand_total` and `to_be_paid` are rounded down to a whole currency unit (adjustment in `round_off`): show the API's totals |
| MEDIUM | Importing `Coupon` / `Promotion` types | Renamed to `AvailableCoupon` / `AvailablePromotion` in 0.16 |
| MEDIUM | Assuming `payment_info` is always set | It is `null` when no gateway payment starts: nothing left to pay, a credit-line order, a manual method or a bank transfer |

## See Also

- `setup/` - SDK initialization
- `auth/` - Login required for some cart operations
- `catalog/` - Product data for cart items
- `orders/` - After checkout, order management
- `analytics/` - Browser tracking from cart and order results, deduplicated with `events`

## Documentation

- **Cart Guide**: https://www.commercengine.io/docs/storefront/cart
- **Checkout Flow**: https://www.commercengine.io/docs/storefront/checkout
- **Hosted Checkout**: https://www.commercengine.io/docs/hosted-checkout/overview
- **LLM Reference**: https://llm-docs.commercengine.io/storefront/operations/create-cart
