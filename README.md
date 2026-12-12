<p align="center">
  <img src="https://www.orderlyapp.app/images/app-icon-rounded.png" width="112" alt="Orderly app icon" />
</p>

<h1 align="center">Orderly</h1>

<p align="center">
  <strong>Orders do not stop when the Wi-Fi does.</strong>
</p>

<p align="center">
  An offline-first order and customer manager for independent sellers and small businesses.
</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/orderly-order-tracker/id6783097161">App Store</a>
  ·
  <a href="https://play.google.com/store/apps/details?id=lk.orderly.app">Google Play</a>
  ·
  <a href="https://www.orderlyapp.app/">Website</a>
  ·
  <a href="docs/engineering.md">Engineering notes</a>
</p>

<p align="center">
  <code>Flutter</code> · <code>Drift</code> · <code>SQLite</code> · <code>Firebase</code> · <code>Provider</code> · <code>offline-first</code>
</p>

<p align="center">
  <a href="https://github.com/SenithUmesha/orderly-app/actions/workflows/docs-check.yml"><img src="https://github.com/SenithUmesha/orderly-app/actions/workflows/docs-check.yml/badge.svg" alt="Docs integrity" /></a>
</p>

---

## product and release checkpoint

Orderly is available on the **App Store and Google Play**. The private mobile source is at **1.15.5+114** (December 2026 checkpoint). The [US App Store](https://apps.apple.com/us/app/orderly-order-tracker/id6783097161) lists **1.15.5**; Google Play lists matching purchase/restore and crash-fix notes (checked December 11, 2026). The public listings do not establish exact signed build numbers or service rollout.

Recent source improvements include:

- Archive and restore completed orders without losing history.
- Attach up to three private photos per order, add captions, and recover queued media transfers; eligible accounts can synchronize photos when cloud photo service is available.
- Media-inclusive `.orderly` backups and restore for supported data.
- Account & Security settings, separate contact email and customizable app accent colors.
- System default, English, Sinhala, Tamil, Spanish, Brazilian Portuguese and German language choices.
- More resilient offline synchronization, onboarding, purchase/restore feedback and privacy-conscious diagnostics.

The established Needs Attention dashboard, editable customer messages, Order Again, recent/favourite items and persistent order-detail actions remain part of the product. As an independently operated commercial product, Orderly also includes purchase/restore support, entitlement reconciliation, and feedback-driven improvements from paying customers. Pro Lifetime remains a one-time purchase with a US$49.99 reference price and store-localized checkout.

---

## why i built it

A lot of small businesses do not need a giant ERP.

They need to know:

- who ordered what
- how much is still unpaid
- what needs to be delivered next
- whether they already replied to the customer
- what needs attention today
- what the business actually made

And they need all of that to keep working when the connection is bad.

```text
customer messages you
        ↓
log the order
        ↓
local database commits immediately
        ↓
customer + balance + dashboard update
        ↓
sync catches up when the network is ready
```

That local-first loop is the core of the product.

---

## a quick look

Screenshots from the current [product website](https://www.orderlyapp.app/), preserved here in the same gallery order.

<p align="center">
  <img src="assets/screenshots/screenshot-dashboard.webp" width="23%" alt="Orderly Dashboard" />
  <img src="assets/screenshots/screenshot-quick-add.webp" width="23%" alt="Orderly Quick Add Order" />
  <img src="assets/screenshots/screenshot-orders.webp" width="23%" alt="Orderly Order List" />
  <img src="assets/screenshots/screenshot-order-detail.webp" width="23%" alt="Orderly Order Details" />
</p>

<p align="center">
  <img src="assets/screenshots/screenshot-customers.webp" width="30%" alt="Orderly Customers" />
  <img src="assets/screenshots/screenshot-customer-history.webp" width="30%" alt="Orderly Customer History" />
  <img src="assets/screenshots/screenshot-receipt.webp" width="30%" alt="Orderly PDF Receipt" />
</p>

<p align="center">
  <img src="assets/screenshots/screenshot-insights.webp" width="30%" alt="Orderly Sales Insights" />
  <img src="assets/screenshots/screenshot-branding.webp" width="30%" alt="Orderly Receipt Branding" />
  <img src="assets/screenshots/screenshot-app-color-changed.webp" width="30%" alt="Orderly App Appearance" />
</p>

<p align="center">
  <img src="assets/screenshots/screenshot-languages.webp" width="30%" alt="Orderly App Languages" />
  <img src="assets/screenshots/screenshot-whatsapp-templates.webp" width="30%" alt="Orderly Message Templates" />
  <img src="assets/screenshots/screenshot-settings.webp" width="30%" alt="Orderly Settings and Data" />
</p>


---

## what it does

### fast order capture

Orders can include multiple line items, customer details, payment state, delivery or pickup information, order source, notes, discounts, delivery fees, partial payments, settlement dates, courier details, and custom timestamps for past orders.

Known customers can be filled from phone history. Recent and favourite items speed up repeat entry, while **Order Again** lets a seller start from an existing order and review it before saving a new one.

### follow-up that stays actionable

A dedicated **Needs Attention** surface on Dashboard brings together overdue work, orders due today, payment follow-ups, and unanswered customers with direct links back into matching order views.

Daily reminders can surface the same operational context and open Dashboard when tapped.

### customer communication

Order detail keeps **Chat, Call, and More** visible while scrolling, so contact actions do not disappear on long orders.

WhatsApp can open as a blank chat or use reusable message templates for common moments. Receipt and reply actions are fully labelled instead of hidden behind ambiguous icons.

### payments that are actually useful

Orders can be unpaid, partially paid, or paid. Balance due is calculated from the real order charge and advance already received.

That state feeds order cards, customer history, dashboard metrics, receipts, and reporting.

### receipts without another tool

Completed orders can produce branded PDF receipts inside the app.

Business details, logo, accent colour, payment information, line items, totals, and customer details flow into the generated document, which can be previewed and shared directly.

### customer history grows from the orders

Customer profiles surface order history, lifetime value, unpaid balance, repeat-customer context, frequently ordered items, and quick contact actions.

Phone numbers are normalized using the selected seller market so matching remains useful across countries.

### dashboard built around decisions

The dashboard focuses on operational information:

- revenue today / this week / longer ranges
- orders created today
- pending work
- deliveries due
- outstanding balances
- customers waiting for a reply
- Needs Attention follow-ups
- best customers and popular items

Most cards deep-link back into filtered order views so analytics stay connected to an action.

### local formats and language choices

Seller-market settings drive local currency display, date formatting, phone normalization, payment options, sample data, and courier hints without changing the lifetime purchase price.

The current source supports **System default, English, Sinhala, Tamil, Spanish, Brazilian Portuguese, and German**. Check the installed store version for availability.

### your data is not trapped

Orderly supports CSV import/export, PDF export, printing, and receipt sharing. The current source supports full `.orderly` backup/restore for supported orders, customers, business settings, preferences and optional order photos.

### archive and private order photos

Completed orders can be archived and restored. Each order can have up to three photos with captions. Photos are managed separately from the normal order-entry workflow, with private local storage and retryable cross-device synchronization for eligible accounts when the service is enabled.

---

## the fun part: sync

Orderly treats the local SQLite database as the working copy of the app.

```text
UI action
   ↓
repository
   ↓
Drift / SQLite transaction
   ├── write the entity
   ├── mark the row dirty
   └── enqueue an outbox mutation
            ↓
        UI is already done
            ↓
      SyncService runs later
            ↓
         Firestore
```

When connectivity returns, the sync engine drains pending mutations and refreshes remote state.

Remote data cannot simply replace the local database because there may be local edits that have not reached the server yet. The merge path preserves dirty rows, removes only clean rows that disappeared remotely, and applies remote rows only when they do not overwrite pending local work.

The production app also handles reconnect-triggered sync, app-resume sync, overlapping sync triggers, first-device hydration, remote account deletion, pending offline changes, and server-side entitlement changes.

More detail is in **[docs/engineering.md](docs/engineering.md)**.

---

## architecture

```text
Flutter UI
   ↓
Provider / feature state
   ↓
Repositories
   ↓
┌───────────────────────────┐
│ Drift / SQLite            │  ← working local state
│ + outbox + sync metadata  │
└─────────────┬─────────────┘
              ↓
         SyncService
              ↓
      Cloud Firestore
```

| Area | Choice |
| --- | --- |
| Mobile | Flutter / Dart |
| State | Provider |
| Local database | Drift + SQLite |
| Cloud | Firebase Authentication + Cloud Firestore |
| Sync | Local outbox + dirty rows + merge-based refresh |
| Analytics | Firebase Analytics |
| Diagnostics | Crashlytics + Performance + structured app logging |
| Documents | CSV + PDF + print/share pipelines |
| Purchases | App Store / Google Play in-app purchase flows |
| Localization | Flutter gen-l10n + ARB |
| Automation | GitHub Actions |

---

## commercial model

Every new account starts with a full-feature **20-order trial**.

**Orderly Pro Lifetime** is a one-time purchase that removes the order cap permanently. Cloud backup and sync are included during the trial and with Pro. Existing data stays accessible after the trial ends.

The current reference price is **US$49.99**. Apple and Google provide the actual checkout price in the customer's store currency. There is no recurring subscription.

---

## shipping it

Orderly is live on **iOS/iPadOS** and **Android**.

The private production repository has checks for formatting, static analysis, tests, purchase/restore, social-auth configuration, pricing-model consistency, and release validation. Its build-time checks help prevent a release artifact from silently shipping with the Pro purchase path disabled. Test counts and signed artifact checks are release-specific; this public showcase does not assert current private CI or live store verification.

This public repository is the **product + engineering showcase**. The production source remains private because it contains commercial app code, backend integration, signing configuration, and release infrastructure.

---

## one more thing

The goal was never to build the most complicated order-management system possible.

It was to make the common path reliably boring:

> a customer sends an order → you log it → it stays there → you know what happens next.

Making that statement stay true offline, across devices, through app restarts, and through conflicting edits is where most of the engineering went.

---

Built by [Senith Umesha](https://github.com/SenithUmesha).
