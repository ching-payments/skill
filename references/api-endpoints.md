# CHING Public API Endpoint Reference

Base URL: `https://api.ching.co.il/ching/v1`
Auth: `Authorization: Bearer ck_test_<64hex>` or `Authorization: Bearer ck_live_<64hex>`
Content type: `application/json`
Mode toggle: send `X-Livemode: false` to force test mode (live keys default to live).

## ID Prefixes

| Prefix | Resource |
|--------|----------|
| `proj_` | Project |
| `cus_` | Customer |
| `pm_` | Payment method |
| `ch_` | Charge |
| `re_` | Refund |
| `co_` | Checkout session |
| `seti_` | Setup session |
| `prod_` | Product |
| `price_` | Price |
| `sub_` | Subscription |
| `si_` | Subscription item |
| `disc_` | Discount rule (coupon) |
| `di_` | Applied discount (rule bound to a subscription) |
| `evt_` | Webhook event |
| `whsec_` | Webhook secret |
| `ck_test_` / `ck_live_` | API key |

## Customers

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/customers` | Create. Required: `name`. Optional: `email`, `phone` (E.164), `locale`, `taxId`, `metadata`. Fires `customer.created`. |
| POST | `/customers/:id` | Update. All fields optional. Fires `customer.updated`. |
| POST | `/customers/upsert` | Create-or-update by `identifyBy` (`email` / `taxId` / `phone`). Patches the most-recent match in the current mode, else creates. Response carries `action: "created" | "updated"`; `name` required only on create. Fires `customer.created` or `customer.updated`. |
| GET | `/customers/:id` | Retrieve a single customer. |
| GET | `/customers` | List, newest first. Soft-deleted customers are excluded. Paginated: `limit` (1-100, default 100) and `starting_after` (last `id` of the previous page); the response carries `has_more`. |
| DELETE | `/customers/:id` | Soft-delete (tombstone). Charges/documents/subscriptions keep referencing it; saved cards are detached. Returns `409 CUSTOMER_HAS_ACTIVE_SUBSCRIPTION` if a subscription is `active`/`trialing`/`past_due` (cancel it first). Idempotent. Fires `customer.deleted`. |
| GET | `/customers/:id/payment_methods` | List active saved cards on the customer. |
| GET | `/customers/:id/payment_methods/inactive` | List detached cards (history). |

## Payment Methods

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/payment_methods/:id` | Retrieve a saved card. |
| POST | `/payment_methods/:id/detach` | Remove a saved card. No body. |
| POST | `/payment_methods/test-card` | Sandbox only (test mode). Mints a synthetic saved card. Required: `customer`. Optional: `card_index` (integer 0-3; 0 = visa, 1 = mastercard, 2 = amex, 3 = visa ending 0341 that **declines every charge**; default 0). |

There is **no** top-level `GET /payment_methods` listing across the project; query saved cards via `GET /customers/:id/payment_methods` instead.

## Charges (one-time payments)

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/charges` | Create. Required: `customer`, `payment_method`, `amount` (positive integer, agorot). Optional: `currency` (default `ils`), `description`, `installments: { count }` (`count` integer min 1, default 1), `metadata`. Always automatic capture - the saved-card API does not accept `capture_method=manual` (use checkout sessions for that). |
| GET | `/charges/:id` | Retrieve a charge. Response includes `capture_method`, `authorized_at`, `capturable_until`, `captured_at`, `amount_captured`, `cancellation_reason` for J4J5 manual-capture charges. |
| GET | `/charges` | List, newest first. Optional `?customer=cus_*` and `?subscription=sub_*` filters. Paginated: `limit` (1-100, default 100) and `starting_after` (last `id` of the previous page); the response carries `has_more`. |
| POST | `/charges/:id/capture` | Capture a manual-capture charge currently in `requires_capture`. Optional body: `amount` (integer agorot, partial capture - must be ≤ original authorized amount; difference auto-released to customer). Fires `charge.captured`, issues the tax document, emails the receipt. Errors: `charge_not_capturable`, `capture_amount_too_large`, `charge_authorization_expired`, `provider_error`. |
| POST | `/charges/:id/cancel` | Cancel (void) a manual-capture charge in `requires_capture`. Optional body: `cancellation_reason` (`requested_by_customer` / `fraudulent` / `abandoned`; default `requested_by_customer`). Fires `charge.canceled`. CHING-side release is immediate; customer's bank may take up to 10 days to release the hold. Errors: `charge_not_cancelable`. For captured charges use `POST /refunds` instead. |

Charge statuses: `pending`, `processing`, `succeeded`, `failed`, `canceled`, `requires_capture` (new - manual-capture authorization awaiting capture/cancel).

Charge `capture_method`: `automatic` (default; J4 - charge immediately) or `manual` (J5 - authorize then capture). Manual capture is only enabled via the checkout sessions API; the daily sweep auto-cancels held charges at `capturable_until` (~7 days after authorization).

## Checkout Sessions (hosted payment page)

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/checkout_sessions` | Create. Required: `customer` (`cus_*` - must already exist; no auto-create), `success_url`, `cancel_url`, and a mode selector: `price` alone (single one-time or recurring price id), `line_items` alone (ad-hoc cart), or **both `price` and `line_items`** (mixed: recurring plan + one-time items; the `price` must be recurring or it is rejected with `mixed_requires_recurring_price`). There is no `mode` field; the keys you send pick the mode. Optional: `create_document` (default true), `capture_method` (`automatic` default; or `manual` for J4J5 authorize-then-capture - only valid for one-time prices or carts with a new card; rejected for recurring prices and for mixed), `coupon_codes` (array of code strings, max 20, each ≤64 chars - pre-applied to the session so the hosted page shows them already attached as removable chips), `payment_methods` (embedded checkout only; array of `"card"`/`"wallet"`, omit/`[]` = both; rejected for recurring/mixed with `payment_methods_not_supported_for_recurring`), `background_color` (embedded checkout only; CSS hex), `auto_open_wallets` (embedded checkout only; boolean - opens the digital-wallet sheet on load; requires wallets enabled + `"wallet"` in `payment_methods`; rejected with `express_checkout_disabled`/`auto_open_wallets_requires_wallet`/`auto_open_wallets_not_supported_for_recurring`, and not supported with `capture_method: manual`), `subscription_data.trial_end` (recurring `price` or mixed only; ISO 8601 date-time up to 730 days ahead: the subscription starts `trialing` and its first charge - and billing day - is that moment, overriding the price's `trial_period_days`; rejected for carts/one-time prices with `trial_end_not_supported`). Returns `{ id, url, embed_url, expires_at }` - `embed_url` is the button-only iframe page (`/checkout/:id/embed`). TTL 30 minutes. Every supplied `coupon_codes` entry is validated up front: an unknown code is rejected with `400 discount_code_not_found` (runtime states like expired/exhausted/no-matching-target are not errors - they simply produce no chip). |
| GET | `/checkout_sessions/:id/public` | Public, no auth. Used by the hosted page. Includes a read-only discount preview: `discounts` (the rules currently reducing this session: `[{ id, code, name }]` - automatic matches plus any persisted code), `discount_lines` (`[{ name, amount_agorot }]`), `total_discount_agorot`, and `plan_discount_agorot` (the portion landing on a recurring plan line; 0 when there is no plan line). |
| POST | `/checkout_sessions/:id/discount` | Public. Apply a coupon code to a pending session: body `{ code }`. A code may map to several rules (one coupon, different effects per product/price); every gate-passing rule that actually reduces a line is linked. Returns the recomputed discount summary (`{ discounts, discount_lines, total_discount_agorot, plan_discount_agorot }`). Errors: `invalid_code` (404, no rule under the code), `session_not_pending` (409), `expired` / `exhausted` / `inactive` (all rules gated out), `not_applicable` (400, gate-passing but nothing in the cart matched - currency mismatch or target absent). Idempotent. |
| DELETE | `/checkout_sessions/:id/discount/:code` | Public. Remove a previously-applied code from the session (unlinks every rule the code maps to). Returns the recomputed discount summary. |
| POST | `/checkout_sessions/:id/confirm` | Public. Submitted by the hosted page after the customer pays. |

`line_items` shape (same for the cart branch and the mixed branch):

```json
[
  {
    "name": "Annual seat",
    "description": "Workspace seat for one year",
    "image_url": "https://example.com/seat.png",
    "amount_agorot": 49900,
    "quantity": 3,
    "price": "price_annualSeat"
  }
]
```

`price` and `product` are optional. A line item is ad-hoc by default and has no link to a CHING product/price, so product/price-targeted discounts do **not** apply to it (only order-level discounts do). Set `price` (the CHING price id; also resolves its parent product) or `product` to make the line eligible for product/price-targeted discounts; an unknown id returns `400 line_item_target_not_found`. Required when you sell CHING-catalog items you want to discount; not needed for pure e-commerce SKUs that aren't CHING products.

**Embedded checkout.** Every one-time price or cart session is also embeddable as a button-only widget via the `embed_url` (`/checkout/:id/embed`) - render it in an `<iframe allow="payment">` to keep the customer on your page instead of redirecting. `payment_methods` picks which buttons appear and `background_color` themes it (text colors are derived from the background). `auto_open_wallets` opens the digital-wallet sheet automatically on load (a loader shows first, and dismissing it falls back to the buttons); it requires wallets enabled for the account and `"wallet"` among `payment_methods`. The iframe needs `allow="payment"` + HTTPS for Apple Pay / Google Pay (card works regardless). On completion the embed posts `{ type: "ching-checkout-result", status: "success" | "failed", session_id }` to the parent window - a UX signal only; fulfil on the `charge.succeeded` webhook. Embedded checkout is immediate-charge only (one-time price or cart); `payment_methods` is rejected for recurring/mixed.

## Setup Sessions (save card without charging)

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/setup_sessions` | Create. Required: `customer`, `success_url`, `cancel_url`. Optional: `metadata`, `subscription` (`sub_*` of the same customer, `active`/`trialing`/`past_due`: when the session succeeds the new card becomes that subscription's payment method - a hosted update-card page). Returns `{ id, url, expires_at, subscription }`. TTL 24 hours. |
| GET | `/setup_sessions/:id` | Merchant-authenticated retrieve. |
| POST | `/setup_sessions/:id/cancel` | Cancel a pending setup session. No body. |
| GET | `/setup_sessions/:id/public` | Public, no auth. Used by the hosted page. |

Statuses: `pending`, `requires_action`, `succeeded`, `canceled`, `failed`, `expired`.

## Subscriptions (recurring billing)

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/subscriptions` | Create. Required: `customer`, `price` (must be recurring). Optional: `payment_method` (required for paid prices; may be omitted only when the price has `unit_amount === 0`), `discounts` (array of `{ code }` or `{ discount: "disc_*" }` entries to attach; automatic product/price rules targeting this price attach on their own too), `metadata`, and a per-subscription first charge date: `trial_end` (ISO 8601 date-time, up to 730 days ahead) **or** `trial_period_days` (integer 1-730) - the subscription starts `trialing`, nothing is charged now, and the first charge and billing day are that moment (overrides the price's trial; useful when moving subscribers from another provider). Errors: `trial_conflict` (both sent), `invalid_trial`. Each attached rule becomes an `applied_discount` (`di_*`) that reduces the first and renewal charges for its `duration`. |
| GET | `/subscriptions/:id` | Retrieve (expanded `items`). Also returns a next-charge estimate: `next_charge_subtotal` (gross before discounts), `next_charge_discount_amount`, `next_charge_amount` (charged amount = subtotal - discount), all agorot, plus `next_charge_discounts` (one entry per discount reducing that charge: `name`, `value_type`, `value`, `duration`, `amount_off`, and `charges_remaining` for `n_charges` / `ends_at` for `until_date`, both null otherwise). When the next renewal is the pro-rata completion of an intro period, `next_charge_subtotal` is already the pro-rata amount. When a scheduled plan change (`pending_price`) takes effect at the next renewal, the estimate is already at the pending price - the price the renewal will charge. Empty/absent when no discount applies. GET-only - not on list or create. Also carries `pending_price`/`pending_effective_at` - the price a scheduled plan change will switch to at renewal (both null when none pending). |
| GET | `/subscriptions` | List, newest first (each row carries `customer_name`). Paginated: `limit` (1-100, default 100) and `starting_after` (last `id` of the previous page); the response carries `has_more`. |
| POST | `/subscriptions/:id/cancel` | Cancel. Optional body: `cancel_at_period_end` (boolean, default false). `true` keeps the subscription running until `current_period_end`, then the renewal cron cancels it (`subscription.updated` now, `subscription.canceled` at period end). `false` cancels **immediately and for good**, also when a cancellation was already scheduled (it overrides it and returns `cancel_at_period_end: false`) - it never undoes a scheduled cancellation; use `/resume` for that. Cancelling an already-canceled subscription is a no-op. |
| POST | `/subscriptions/:id/resume` | Undo a scheduled cancellation (`cancel_at_period_end: true`). The subscription keeps its period and renews as usual - no charge now, no new subscription. Returns the subscription (same shape as GET) and fires `subscription.updated` with `cancel_at_period_end: false`. No-op (no event) when nothing is scheduled. `409 subscription_not_resumable` for a `canceled`/`incomplete_expired` subscription - create a new one instead. |
| POST | `/subscriptions/:id/change_price` | Switch the subscription to a different recurring price without canceling. Required body: `price` (recurring price visibleId; a one-time price is rejected with `price_not_recurring`). Optional: `change_timing` (`immediately` \| `at_period_end`). Auto-routes by default: an **upgrade** (new price costs more per day) applies now and is charged **prorated for the days left** in the current period **minus a credit for the unused part of the old plan** - the smaller of the old plan's price and what was actually paid this period, times the share of the period left; same currency and billing cycle only, none during a trial. Optional `credit_unused: false` charges the prorated new price in full. (`current_period_end` is unchanged - the full price bills at the unchanged renewal); a **downgrade** is scheduled to apply at `current_period_end`. The current period is never refunded, so `change_timing: immediately` on a downgrade returns `400 DOWNGRADE_IMMEDIATE_NOT_SUPPORTED`; `at_period_end` defers an upgrade to renewal with no charge now. Returns `{ kind: upgrade\|downgrade\|same, applied, scheduled_for, charge_amount, charge_currency, credit_amount, subscription }` - `applied` true when the new price is live now (else scheduled), `charge_amount`/`charge_currency` describe the prorated charge taken now (null when nothing charged). An applied upgrade swaps the item and issues a tax document (`charge.succeeded`); either path fires `subscription.updated`. Switching to the current price is a no-op (`kind: same`) that clears any pending change. |
| POST | `/subscriptions/:id/discounts` | Attach a discount to a running subscription (compensation: a free month, 50% off the next charge). Body: exactly one of `discount` (`disc_*` visibleId) or `code` (a coupon code, as at checkout - a code shared by several rules attaches every rule that fits). Attaching is the redemption: it counts toward `max_redemptions` / `max_redemptions_per_customer` now. Nothing is charged now - the discount reduces the next renewal(s) according to its `duration` (100% + `once` = the next renewal is free; `n_charges` = the next N). For `active` / `trialing` / `past_due` subscriptions (`409 subscription_not_discountable` otherwise). The discount must be on, inside its `active_from`/`active_until` window, under its `max_redemptions` caps, target the subscription's product or price and match its currency (`409 discount_inactive` / `discount_max_redemptions_reached`, `400 discount_not_applicable`). Intro-by-days discounts are start-only (`400 discount_not_supported`). The same discount can't be active twice (`409 discount_already_attached`). Returns the subscription; `next_charge_*` shows the reduced amount and `discounts[]` lists the attached discounts with their `di_*` ids. Fires `discount.applied`. |
| DELETE | `/subscriptions/:id/discounts/:applied_id` | Remove an attached discount (`di_*`, from the subscription's `discounts[]`). It stops reducing charges from the next renewal; charges already reduced are not changed. The applied discount is kept with `status: canceled`. `404 applied_discount_not_found`; `409 applied_discount_not_active` when it already completed or was removed. Returns the subscription and fires `discount.removed`. |
| POST | `/subscriptions/:id/delay_next_charge` | Give free days: push the next charge out. Required body: `days` (integer 1-365). Extends the current period (or trial) and moves `billing_cycle_anchor` by the same days, so every later renewal moves too (the billing day shifts; the renewal after the delay is a full period). Nothing charged or refunded. `active` / `trialing` only - a `past_due` charge is already owed (`409 subscription_not_delayable`; attach a discount instead). `409 subscription_renewing` if it's renewing at that moment - fetch and retry. Fires `subscription.updated` with the new `current_period_end` and `previous_period_end`. |
| POST | `/subscriptions/:id/payment_method` | Move the subscription onto another saved card of the same customer: renewals (and a pending dunning retry) charge it. Required body: `payment_method` (`pm_*`). Nothing charged now. Renewals always charge the subscription's own card, not the customer's default, so this (or a setup session created with `subscription`) is how a customer changes cards. A `past_due` subscription whose retries stopped for lack of a card is retried on the next cron run. Errors: `400 payment_method_not_owned`, `400 payment_method_inactive`, `409 subscription_not_updatable`. Fires `subscription.updated` with `default_payment_method`. |
| POST | `/subscriptions/:id/simulate_renewal` | **Test keys only** (`400 test_mode_only` with a live key). Runs now what the renewal cron would run when the subscription is due: the renewal, the trial's first charge, or for a `past_due` subscription its next dunning retry - same code path, so charges, period roll, retry schedule, cancel-after-last-retry, webhooks and emails behave as in live. Returns `{ outcome, charge, failure_message, subscription }`; `outcome` is `renewed` / `declined` / `canceled` / `no_payment_method` / `locked` / `frozen` / `error`. `409 subscription_not_renewable` unless `active`/`trialing`/`past_due`. Pair with test card 0341 to walk through dunning. |
| GET | `/subscriptions/:id/public` | Customer-facing, uses callback token. |

Statuses: `active`, `canceled`, `incomplete`, `incomplete_expired`, `past_due`, `trialing`.

Lifecycle:
- `incomplete` -> `incomplete_expired` after 23 hours if first charge never succeeds.
- `active` -> `past_due` on a failed renewal. By default retries 3, 7 and 14 days apart, then `canceled`. Each project can change this in the dashboard (Settings → Failed renewals): the retry gaps (0-8 retries, 1-30 days apart) and whether the subscription is canceled after the last retry or left `past_due` with no more retries (`subscription.past_due` with `reason: dunning_exhausted` and `next_retry_at: null`). `subscription.past_due` always carries `next_retry_at`.
- `subscription.trial_will_end` fires 3 days before `trial_end`.

## Discounts & Coupons

A **discount rule** (`disc_*`) reduces what a customer pays. It is either **automatic** (applies on its own whenever a matching product/price/order is bought) or a **code** (the customer types it at checkout). Rules can target the whole `order`, specific `products`, or specific `prices`. When a rule is attached to a subscription it becomes an **applied discount** (`di_*`) that reduces charges for its `duration`.

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/discounts` | Create a rule. See body fields below. Fires `discount.created`. |
| GET | `/discounts` | List, newest first. Paginated: `limit` (1-100, default 100) and `starting_after` (last `id` of the previous page); the response carries `has_more`. |
| GET | `/discounts/:id` | Retrieve a rule (includes its resolved `targets`). |
| POST | `/discounts/:id` | Update **mutable** fields only: `name`, `active`, `active_from`, `active_until`, `max_redemptions`, `max_redemptions_per_customer`, `metadata`. Value/type/target_type/duration are frozen once the rule exists so already-applied discounts keep their terms. Fires `discount.updated`. |
| POST | `/discounts/:id/targets` | Replace the full set of product/price targets: body `{ targets: [visibleId, ...] }`. Ids must match the rule's `target_type` (`products` → `prod_*`, `prices` → `price_*`). Rejected for `order` rules with `targets_not_supported`. Fires `discount.updated`. |
| POST | `/discounts/:id/archive` | Soft-delete (archive) a rule. An archived rule never matches at checkout/renewal, but already-attached applied-discounts run out their own duration. Idempotent. Fires `discount.deleted`. |
| GET | `/discounts/:id/redemptions` | Read-only detail: `{ redemptions: [...], applied_discounts: [...] }`. Each redemption carries `customer`, `customer_name`, `customer_email`, `subscription`, `charge`, `charge_amount`, `currency`, `amount_saved`, `created` (free-plan/trial redemptions carry null charge/amount). Each applied-discount carries `subscription`, `status`, `charges_applied`, `duration_charges`, `started_at`, `ends_at`. |

`POST /discounts` body fields:

| Field | Required | Notes |
|-------|----------|-------|
| `name` | yes | 1-255 chars. |
| `redemption` | yes | `automatic` or `code`. |
| `code` | when `redemption=code` | Normalized to UPPERCASE; charset `[A-Z0-9_-]{1,64}`. **Not unique** - several rules may share one coupon code to reduce different products/prices differently. Must be omitted for `automatic` rules. |
| `target_type` | yes | `order` (whole order/cart, apportioned across lines), `products`, or `prices`. |
| `targets` | when `products`/`prices` | Array of product or price visibleIds the rule reduces. Unknown id → `400 target_not_found`. |
| `value_type` | yes | `percent` (`value` = basis points, 2500 = 25%, max 10000), `amount` (`value` = agorot to subtract), or `override` (`value` = agorot target unit price). |
| `value` | yes | Integer ≥ 0. |
| `value_tax_mode` | `override` only | `inclusive` (default) or `exclusive` - whether the override price is quoted incl. or excl. VAT. |
| `currency` | for `amount`/`override` | e.g. `ils`. Must be omitted for `percent`. |
| `duration` | yes | `once`, `n_charges`, `until_date`, or `forever` - how long the rule keeps reducing once attached to a subscription. |
| `duration_charges` | when `n_charges` | Positive integer. |
| `duration_until` | when `until_date` | ISO 8601 datetime. |
| `intro_period_days` | no | Positive integer, max 3650; only with `duration: "once"` (else `400 intro_period_days_requires_once`). Intro price by days: a subscription that starts with this rule reducing its first charge gets a first period of this many days instead of a full interval, its first renewal is a pro-rata charge (full price × remaining days of the original first period ÷ days in that period, line suffixed `(חיוב יחסי עד DATE)`), and after that it renews at the full price on the original billing day. Ignored when it is not shorter than the first full period. Example: monthly ₪290, 14 days at ₪1 → ₪1 today, ~₪160 on day 14, ₪290 a month after signup. |
| `active_from` / `active_until` | no | ISO 8601 window the rule is eligible. |
| `max_redemptions` / `max_redemptions_per_customer` | no | Positive integer caps on **redemptions** - a redemption is the discount attaching to a subscription or checkout, so caps are checked then. A discount already attached keeps reducing renewals for its `duration` even after a cap is reached, and renewals do not count as new redemptions. |
| `active` | no | Boolean, default true. |
| `metadata` | no | Object. |

Discount object (`object: "discount"`): `id`, `name`, `redemption`, `code`, `target_type`, `targets` (resolved visibleIds), `value_type`, `value`, `value_tax_mode`, `currency`, `duration`, `duration_charges`, `duration_until`, `intro_period_days`, `active_from`, `active_until`, `max_redemptions`, `max_redemptions_per_customer`, `times_redeemed`, `active`, `archived`, `metadata`, `livemode`, `created`.

Customers get an email 7 days before a completed intro price is followed by the regular price (no API call needed).

Applied-discount status (`di_*`): `active` (still reducing charges), `completed` (its duration ran out), `canceled` (the subscription ended or the merchant detached it).

To use a code at checkout, send it via `coupon_codes` on `POST /checkout_sessions`, or apply it on the hosted page via `POST /checkout_sessions/:id/discount`. To attach a rule to a subscription created over the API, pass `discounts` on `POST /subscriptions`.

## Refunds

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/refunds` | Required: `charge`, `amount` (positive integer, agorot). Optional: `reason` (`requested_by_customer` / `duplicate` / `fraudulent`), `metadata`. There is no "defaults to remaining" - the caller must supply the exact amount. |
| GET | `/refunds/:id` | Retrieve. Refunds carry `document`: `null`, or `{ status: issued \| skipped \| failed, number, pdf_url }` when the project issues refund documents automatically (dashboard Settings → Refund documents, Glance invoicing): a credit note for the refunded amount against the charge's invoice-receipt (with its negative receipt), or for an exempt dealer (עוסק פטור) a receipt cancellation on a full refund and a negative receipt on a partial one. The refund itself never fails because of the document. |
| GET | `/refunds` | List, newest first. Paginated: `limit` (1-100, default 100) and `starting_after` (last `id` of the previous page); the response carries `has_more`. |

Statuses: `pending`, `succeeded`, `failed`.

## Products

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/products` | Create. Required: `name`. Optional: `description`, `image_url` (must be a URL), `features` (array of `{ title, subtitle? }`), `unlisted` (bool; rejected when sent via API key — dashboard only), `metadata`. |
| POST | `/products/:id` | Update. All fields optional: `name`, `description` (nullable), `image_url` (nullable URL), `features` (nullable array), `active` (bool), `unlisted` (bool), `metadata`. |
| POST | `/products/upload_image` | Upload an image and get back a URL to use as `image_url`. Required: `content` (base64, no `data:` prefix, max ~2MB). Optional: `content_type` (`image/png` / `image/jpeg` / `image/webp` / `image/gif`; default `image/png`), `filename` (without extension). |
| GET | `/products/:id` | Retrieve. |
| GET | `/products` | List, newest first. Paginated: `limit` (1-100, default 100) and `starting_after` (last `id` of the previous page); the response carries `has_more`. |

## Prices

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/prices` | Create. Required: `product`, `unit_amount` (non-negative integer in agorot — 0 is allowed for free plans), `type` (`one_time` or `recurring`). For recurring: nested `recurring: { interval: "month" \| "year", interval_count?: integer >= 1 (default 1), trial_period_days?: integer >= 0 }`. Optional top-level: `currency` (default `ils`), `tax_mode` (`inclusive` or `exclusive`; default `inclusive`), `metadata`. There is no top-level `name`, `active`, or `trial_period_days` on create. |
| POST | `/prices/:id` | Update (strict — unknown fields rejected). Required: `apply_mode` (`now` / `new_subscribers_only` / `scheduled`). Optional: `unit_amount`, `trial_period_days` (nullable), `tax_mode`, `effective_date` (ISO 8601 datetime; required when `apply_mode === "scheduled"`), `metadata`. |
| DELETE | `/prices/:id/pending_migration` | Cancel a previously-scheduled price change before it takes effect. No body. |
| GET | `/prices/:id` | Retrieve. |
| GET | `/prices` | List. Optional `?product=prod_*` filter and `?active=true|false|all` (default returns active only). Paginated: `limit` (1-100, default 100) and `starting_after` (last `id` of the previous page); the response carries `has_more`. |

## Webhook endpoints

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/webhooks` | Required: `url` (any valid URL — HTTPS strongly recommended but not enforced by the schema), `events` (non-empty array of event-type strings, or `["*"]`). Returns the `whsec_*` secret **once**. Store it immediately. |
| GET | `/webhooks` | List configured endpoints. |
| DELETE | `/webhooks/:id` | Remove an endpoint. |

## Billing Portal

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/billing_portal_sessions` | Required: `customer`. Optional: `return_url` (must be a URL). Returns `{ url, expires_at }`. TTL 30 minutes. |

## Documents (invoices)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/documents` | List, newest first. Paginated: `limit` (1-100, default 100) and `starting_after` (last `id` of the previous page); the response carries `has_more`. |
| GET | `/documents/:id` | Retrieve metadata. |
| GET | `/documents/:id/pdf` | Download PDF binary. |

Document types align with Israeli tax requirements: `tax_invoice_receipt`, `receipt`, etc. Issued automatically when a charge succeeds (controlled by `create_document` on Checkout sessions).

## Error response shape

All errors return HTTP 4xx/5xx with body:

```json
{
  "success": false,
  "error": {
    "status": 400,
    "code": "INVALID_FIELD",
    "message": "Human-readable message (may be Hebrew)",
    "issues": [
      { "path": "amount", "message": "must be a positive integer" }
    ]
  }
}
```

Common codes: `WRONG_CREDENTIALS` (401), `NO_ACCESS` (403), `LIVE_KEY_INACTIVE` (403), `NOT_FOUND` (404), `INVALID_FIELD` (422), `EMAIL_EXISTS` (409), `PROJECT_NOT_FOUND` (404), `PROJECT_ARCHIVED` (403 - the project was archived from the dashboard; its keys stop working until it is restored).

## Conventions

- All amount fields are integers in **agorot** (1 ILS = 100 agorot). Never send floats.
- All timestamps are ISO 8601 UTC strings.
- List responses are `{ success: true, has_more, data: [...] }` — there is no `object: "list"` envelope.
- List endpoints return newest first and page with `limit` (1-100, default 100) and `starting_after` (the last `id` you got); keep going while `has_more` is true. An unknown cursor returns `400 invalid_starting_after`. Server-side filtering is supported only on `GET /charges?customer=...&subscription=...` and `GET /prices?product=...&active=...`.
- Idempotency: send an `Idempotency-Key` header (1-255 chars, e.g. a UUID) on any `POST`. The first request runs; a retry with the same key and body within 24 hours returns the saved response (same status and body) with `Idempotent-Replayed: true` and does not run again. Same key with a different body: `400 idempotency_key_reused`. Same key while the first request is still running: `409 idempotency_key_in_use` (retry shortly). Keys are per project and mode.
