# What Commerce Engine Analytics Needs From Your Events

Commerce Engine builds its sessions, attribution and metrics (sessions, page views, visitors, conversion rate, attributed revenue) from two sources: the server events it records on its own, and the events your storefront sends through its Segment or RudderStack source. The Storefront API has no endpoint for client-side events (`POST /analytics/track` was removed in storefront-sdk 0.16.0): browser and app events reach Commerce Engine only through your CDP, and only while the store's integration with that CDP is active.

## What Commerce Engine Records on Its Own

The cart, checkout, coupon, wishlist, order, payment, refund, account, address and newsletter changes in this table, made through the API, plus an `identify` when a shopper signs in, signs up or checks out as a guest. You send nothing for these.

| Area | Events |
|---|---|
| Cart | `Cart Created`, `Cart Deleted`, `Product Added`, `Product Removed`, `Cart Updated` (stored only, not forwarded) |
| Checkout | `Checkout Started`, each time an address is set on the cart |
| Coupons | `Coupon Applied`, `Coupon Removed` |
| Wishlist | `Product Added to Wishlist`, `Product Removed from Wishlist` |
| Orders | `Order Created`, `Order Completed`, `Order Cancelled` |
| Payments | `Payment Successful`, `Payment Failed`, `Payment Debit Scheduled`, `Payment Collection Due`, `Payment Status Updated`, `Payment Retry Initiated` |
| Refunds | `Refund Initiated`, `Order Refunded`, `Refund Failed` |
| Accounts | `Login Successful`, `Signup Successful`, `Guest User Created`, `Anonymous Identity Merged`, `User Account Deleted` |
| Addresses | `Customer Address Added`, `Customer Address Updated`, `Customer Address Removed` |
| Newsletter | `Newsletter Subscribed` |

Where a browser copy and the server copy of one event both arrive, Commerce Engine counts its own server copy. Browser copies are still stored and forwarded, so don't send them "for Commerce Engine": send one only for a browser-side destination that needs it, with the server's `event_id`.

**Commerce Engine doesn't record reads.** Page views, product and list views, searches and cart views come only from your storefront.

## Identity

Commerce Engine stores each event, and the session it belongs to, under the event's `userId`, or its `anonymousId` when there's none.

| Identifier | Send | Why |
|---|---|---|
| `anonymousId` | the Commerce Engine anonymous id (`anonymousId` from `sdk.getUserInfo()`) | joins anonymous browsing to the same visitor's server events; on sign-in Commerce Engine moves that session to the account |
| `userId` | the Commerce Engine user id, through `identify`, once the shopper is known | joins browsing to the shopper's account, orders and later sessions |
| session id | nothing | Commerce Engine forms sessions itself |

The browser runtime does this for you. Without it, see `sending.md#identity-without-the-tracker`.

## Sessions and Attribution

- A session is one visit by one visitor. An event from the shopper extends it; after 2 hours without one, the next event starts a new session.
- When a visitor signs in, signs up or checks out as a guest, their current session moves to the account.
- Events the shopper didn't cause, such as a payment provider's callback, join a session only while it's active; they never start or extend one.
- Every session records where the visit came from, from the **campaign parameters and click ids in the URL of the page view** the shopper landed on. A URL with UTM parameters or an ad click id is a campaign landing: the session's last touch, and the visitor's first touch if they have none yet. The referrer of the session's first page is used when the URL has no campaign.
- An order is attributed to the session it was placed in (the session of its `Order Created`).

So: call `page()` on every page load and client-side route change, and keep the query string in the URL of the first page view after landing. A redirect that drops it before the first `page()` loses the attribution.

## Sales Channel

Every event and session belongs to one of the store's sales channels. Commerce Engine takes a storefront event's channel from the first of:

1. `store_channel_id` in the event's `properties` (track, page and screen calls);
2. `store_channel_id` in the event's `context` (how an `identify` names one).

An event that names none belongs to the store's storefront channel: its only web or app storefront channel, or the default one when it has several. With several and no default, the event has no sales channel. A storefront's channel id is `channel.id` from `sdk.getUserInfo()`, the channel its API key belongs to. A session's channel is the channel of its earliest event that names one.

## Mobile Apps

Send events with the Segment or RudderStack mobile SDK, with the same identity rules.

- **Screens.** A `screen` call per screen, named in its `name`. Commerce Engine counts screens as page views.
- **Channel.** An app's events are stored under the `Mobile App` channel when the SDK reports an Android or iOS device, or the call's `channel` is `mobile`.
- **Deep links.** A `Deep Link Opened` track call with the link in its `url` property when a link opens the app. Commerce Engine reads it as the app's landing.
- **Install attribution.** An attribution SDK's `Install Attributed` track call, with the credited campaign in its `campaign` property, sets the visitor's first touch when they have none yet.

## Connecting Commerce Engine to Your CDP

While the store's Segment or RudderStack integration is active, Commerce Engine accepts your storefront's events from that CDP, and forwards its own server events to the source you connect, so your destinations receive orders, payments, cart changes and account events with the shopper's first-touch campaign and ad-platform identifiers attached. To connect it:

1. In the admin, open **Settings** → **Store** → **Analytics**.
2. Select **Connect** on the Segment or RudderStack card and enter the credentials the form asks for.
3. Select **Test connection**, then **Save** when it succeeds.
4. Make sure the integration's switch shows **Active**. While it's inactive, Commerce Engine neither accepts storefront events from that CDP nor forwards events to it.

**Connect a different source from the one your storefront sends from.** Forwarded events reach every destination on their source, so connecting the storefront's own source sends Commerce Engine's server events back to it as storefront events. Commerce Engine records its server events with or without the integration, but your storefront's events need it: Commerce Engine refuses the events the CDP sends it unless the integration is active.

## Consent

Commerce Engine has no consent setting of its own:

- **Browser events**: load the CDP (with the tracker, call `start()`) only once the shopper allows it. The tracker holds events tracked before `start()` and sends them once the CDP loads, so don't track them before consent if they mustn't be sent.
- **Ad-platform identifiers**: the package reads click ids and platform cookies for every event it builds; use `enrich: false` until the shopper consents. It keeps them out of event context, not out of a page view's `url`.
- **Server events**: recorded for every shopper, and forwarded while an integration is active. Apply consent rules for those destinations in your CDP.

## Checking and Troubleshooting

Open the storefront, then **Analytics** → **Live Events** in the admin: your page views appear as Commerce Engine stores them. **Analytics** → **Sessions** lists sessions and their events.

| Symptom | Check |
|---|---|
| No events in Live Events | The CDP SDK is loaded (with the tracker: `start()` was called and the destination has its keys) and sends to the source Commerce Engine receives storefront events from, and the store's integration with that CDP shows **Active** under **Settings** → **Store** → **Analytics**. |
| Page views and orders in different sessions | The CDP's `anonymousId` is the Commerce Engine anonymous id and `userId` the Commerce Engine user id. |
| Campaign missing from sessions | The first `page()` after landing has the campaign parameters in its URL. |
| Events under the wrong sales channel | They carry the right `store_channel_id`, or the store has one default storefront channel. |
| Orders counted twice in an ad platform | Browser copies pass the response's `events` to the mapper, `Order Completed` uses `toOrderCompleted`, and the destination reads `properties.event_id` (`sending.md`). |
