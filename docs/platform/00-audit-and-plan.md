# Love Over Coffee café platform: Phase 0 audit and plan

Audit date: 28 Nov 2026. Code audited: branch `feature/supabase-production-setup` at `0699ffd` (PR #1, not merged; `main` is at `fcb6667` and lacks the demo guards). Database audited: demo Supabase `apybenvmbnexfcmgrtnr`, read-only (table list, settings, functions, publications, security advisor). Production Supabase `fzbhkwzcaezfvmeejtuk` was not accessed.

Baseline checks run here: 54 of 54 unit tests pass and `tsc --noEmit` is clean. SQL tests and Playwright browser tests were not run in this audit.

## 1. Summary

The existing site is a stronger foundation than the brief assumes. Menu, cart, server-side pricing, idempotent checkout, Razorpay verification and webhooks, simulated payments, reservations with a capacity lock, status history, role-based admin and demo safety guards already exist and are tested. The platform work is mostly **extension**: add a dine-in order type with table QR codes, a kitchen view, finer staff roles, billing, a WhatsApp inbound channel, an event outbox for n8n, reports and inventory.

Nothing needs to be rebuilt. Two existing pieces need real restructuring, and I need your approval for each before I change them (section 9, items A and B): the three-role permission model, and the rule that unpaid orders can only be cancelled.

## 2. Existing stack

| Layer | What is there |
|---|---|
| App | One Next.js 15 (App Router, React 19, TypeScript) app on Vercel: public site, `/api/*` route handlers and `/admin` dashboard |
| Styling | Tailwind CSS v4 with brand tokens in `globals.css`; Fraunces / DM Sans / Quicksand / Caveat; `motion` for animation; lucide icons |
| Data access | `src/lib/store` interface with two implementations: `supabase.ts` (service role, server only) and `memory.ts` (local preview and CI) |
| Database | Supabase Postgres, RLS on all 22 tables, security-definer functions for multi-step writes |
| Auth | Supabase Auth checks the staff password, then the app issues its own HMAC-signed httpOnly cookie (`loc_admin`, 8 h). Every request re-checks `admin_profiles`, so deactivating staff takes effect at once |
| Payments | Razorpay Orders API, signature check plus payment re-fetch, webhook with event de-duplication, `record_payment()` with row lock. Demo always uses `simulated` |
| Notifications | `src/lib/notify.ts`: Resend email and WhatsApp Cloud API templates, every attempt logged in `notification_logs`. Off in the demo |
| Scheduling | Vercel Cron: reservation reminders daily 10:00 IST, demo purge daily 03:00 IST |
| Validation and security | zod on every input, same-origin check on admin writes, in-memory rate limits, upload MIME and magic-byte checks, CSP and security headers |
| Tests | Vitest unit tests (8 files), SQL tests (`tests/sql`: roles, hardening, transactions, platforms), Playwright journeys and demo tests |
| Demo safety | `DEMO_MODE=true` refuses the production Supabase ref, real Razorpay/Resend/WhatsApp keys, the memory store, shared admin password and `ALLOW_*` flags. Demo seed refuses a database that holds the owner's user id |

## 3. Existing schema (demo database)

| Area | Tables (rows in demo) | Notes |
|---|---|---|
| Staff | `admin_profiles` (1, role manager) | Roles: `owner`, `manager`, `staff` |
| Menu | `categories` (13), `products` (22), `product_images` (4), `product_customizations` (0), `customization_options` (0) | Prices in paise, `null` price = not orderable. Customisations already model sizes (required single choice) and add-ons (multi choice with price deltas) |
| Commerce | `customers` (4), `coupons` (0), `orders` (13), `order_items` (15), `payments` (12), `webhook_events` (0), `order_status_history` (29) | `orders.fulfilment` is `pickup` or `delivery` only. Statuses: pending, confirmed, preparing, ready_for_pickup, out_for_delivery, completed, cancelled |
| Reservations | `reservation_settings` (1), `cafe_tables` (0), `reservations` (9), `reservation_status_history` (17) | `max_covers_per_slot = 24` (this is the "24-guest limit"), `max_guests_per_booking = 10`, 90 min seating, 30 min slots. Advisory lock per date plus an exclusion constraint per table |
| Content | `gallery_images` (15), `website_settings` (4 keys: business, commerce, content, notifications), `external_platforms` (4), `contact_messages` (4) | Demo commerce: tax 5% exclusive, delivery ₹40, free above ₹800, delivery on. These are demo values, not owner-confirmed |
| Logs | `notification_logs` (0) | |

Findings in the demo database:

- **Migration history is empty.** The four migrations were applied through the SQL Editor, so `supabase_migrations.schema_migrations` has no rows. Running `supabase db push` now would try to re-run `init.sql` and fail. New migrations need a recorded baseline first (section 9, item C).
- **No Realtime publication.** Nothing is in `supabase_realtime`. The kitchen view will need one table added.
- **Extensions:** pgcrypto, btree_gist, uuid-ossp, pg_stat_statements, vault. `pg_cron` and `pg_net` are not enabled.
- **Security advisor:** `admin_role()` is callable by anon (intentional; it only returns the caller's own role). `rls_auto_enable()` is callable by anon and signed-in users and is not from this repo's migrations; it looks like a Supabase-managed helper and should be checked. `btree_gist` sits in the public schema. Leaked-password protection is off. `webhook_events` has RLS with no policy, which is correct (server only).

## 4. Current functionality and the existing dashboard

Public routes: `/`, `/menu`, `/menu/[slug]`, `/checkout`, `/order/[token]`, `/reserve`, `/reservation/[token]`, `/book-order`, `/contact`, `/gallery`, `/our-story`, `/cafe-in-vijay-nagar-indore`, plus `robots`, `sitemap`, `llms.txt`.

Admin routes (one authenticated dashboard, `AdminShell` sidebar on desktop, top bar on mobile):

| Route | Module | Minimum role |
|---|---|---|
| `/admin` | Overview | staff |
| `/admin/orders` | Orders (filter, detail, status changes) | staff |
| `/admin/reservations` | Reservations board | staff |
| `/admin/menu` | Menu (categories, products, customisations, photos) | staff to view, manager to edit |
| `/admin/gallery` | Gallery | manager |
| `/admin/content` | Website content | manager |
| `/admin/integrations` | Booking links (District, Zomato, Swiggy, WhatsApp texts) | manager |
| `/admin/settings` | Settings (business, commerce, reservations, notifications) | manager / owner |
| `/admin/login`, `/auth/reset-password` | Sign-in and password reset | – |

There is no separate staff app: staff use the same dashboard with fewer menu items. That stays.

## 5. Feature map: brief to existing modules

Every new feature lands in the existing dashboard, auth, store and database. "New module" means a new item in the existing `AdminShell` navigation, not a new app.

| Brief feature | Where it goes | Exists today | Work needed |
|---|---|---|---|
| Dynamic menu | `/menu` + Admin → Menu | Yes, database-driven, with customisations | Add allergens, dietary tags, bestseller label, subcategories (`categories.parent_id`), scheduled availability |
| Variants, add-ons | Admin → Menu | Yes (`product_customizations`) | Reuse; no new variant tables |
| QR table ordering | `/menu?t=<token>` + new **Tables & QR** module | `cafe_tables` table exists, empty, unused | QR token per table, dine-in order type, table banner on menu and cart, printable cards |
| Ordering modes | Admin → Settings → Commerce | pickup / delivery toggles exist | Add dine-in toggle; wording follows owner decision |
| Cart and checkout | Existing cart drawer and `/checkout` | Yes, server-priced, idempotent | Dine-in path (table, no address), payment policy per order type |
| Kitchen display | New **Kitchen** module (`/admin/kitchen`) | Order statuses exist in Admin → Orders | Realtime ticket queue, big-type layout, alerts |
| Order management | Admin → Orders | Yes | Add source, table, reject/cancel reason, bill link |
| Reservations | Admin → Reservations + `/reserve` | Yes, with capacity lock | Add arrived / seated states, table allocation UI, special closing dates, approval policy |
| Billing | New **Billing** module + order detail | No | Bills table, gapless bill numbers, print view, PDF |
| Payments | Billing module + order detail | Razorpay + simulated done | Counter payments (cash/UPI) by cashier, refund status, payment events |
| Customers | New **Customers** module | `customers` table exists, no UI | List, order history, consent, deletion request |
| Staff and permissions | New **Staff** module (owner only) | Roles in `admin_profiles`, managed by SQL | Invite, role change, deactivate, audit log |
| WhatsApp | Admin → Booking links (click-to-chat) + new **WhatsApp** module | Click-to-chat and outbound templates exist | Inbound webhook, conversations, consent, structured order flow |
| Automation | New **Automation** module | `notification_logs` only | Event outbox, delivery log, retry, failure view |
| Reports | Overview + new **Reports** module | Overview has basic counts | IST-bucketed sales, items, peaks, reconciliation |
| Inventory | New **Inventory** module | No | Phase 9, after ordering, kitchen and billing |
| Mobile app | The existing dashboard as an installable PWA | Dashboard is responsive in part | Manifest, icons, service worker (static shell only), mobile layouts per module |

## 6. Proposed architecture

```
Customer phone / browser ─┐       WhatsApp Cloud API ──► /api/webhooks/whatsapp (signature check)
                          ▼                                     │
            Next.js on Vercel (same app, same routes)           │
            ├─ Public site, /menu?t=<table token>               │
            ├─ /api/* (zod, rate limits, server pricing) ◄──────┘
            ├─ /admin/* existing dashboard + new modules, role-gated, PWA
            └─ src/lib/store (single data layer)
                          │
                          ▼
            Supabase Postgres (one database)
            ├─ orders / order_items / payments / bills / reservations ...
            ├─ automation_events (outbox, written in the same transaction)
            ├─ kitchen_tickets (no money, no phone) ──► Realtime ──► Kitchen screen
            └─ audit_logs
                          │ signed HTTP push (HMAC), retried
                          ▼
            n8n (WF-01 … WF-12) ──► calls back /api/automation/* with its own key
```

Key decisions:

1. **One order pipeline.** Website, QR, WhatsApp and staff-entered orders all go through the existing `createOrder` service and `create_order()` function, with a new `source` column (`web`, `qr`, `whatsapp`, `staff`). No second order store.
2. **Table identity.** Each table gets a random 32-byte `qr_token`. The QR link carries only the token; the server resolves it to a table and rejects inactive or unknown tokens. Deactivating a QR rotates its token, so printed old cards stop working.
3. **Kitchen realtime without leaking data.** Supabase Realtime sends whole rows, and RLS can't hide columns, so streaming `orders` to the kitchen would expose totals and phone numbers. A trigger keeps a separate `kitchen_tickets` table (order number, type, table, items, notes, status, timestamps). Kitchen screens subscribe to that table only, with polling every 10 s as fallback and a visible "reconnecting" state.
4. **Browser sessions for Realtime.** The dashboard uses the app's own cookie, which Realtime can't read. At sign-in the app already gets a Supabase session; the plan keeps the cookie as the source of truth and also hands the browser that short-lived Supabase session, used only for the Realtime subscription. No new auth system.
5. **Permissions, not just roles.** A single permission map (for example `orders.update_status`, `bills.create`, `menu.edit`, `staff.manage`) is checked in API routes and mirrored in SQL by a `has_permission()` function used in RLS. Staff can't change their own role: only the owner can write `admin_profiles`, enforced by RLS and the API.
6. **Outbox for automation.** Every order, status, reservation and bill change writes an `automation_events` row in the same transaction. After the response, the app pushes it to n8n with an HMAC signature and an idempotency key. Failed pushes are retried with backoff, and the Automation module lists failures. If n8n is down, the café keeps working: the kitchen and dashboard read the database directly.
7. **Demo stays safe.** In `DEMO_MODE`, payments stay simulated, and WhatsApp, email and n8n go to a "sink" provider that records what would have been sent without sending it. The existing `demoConfigProblems()` guard gets new checks for WhatsApp app secret, n8n URL and any live gateway key.
8. **Bills.** A `bills` table stores a frozen snapshot of the order, tax lines and café identity, with gapless numbers per financial year from a locked counter. GST fields stay blank and configurable until the owner or accountant confirms them. Print view first, then a server-generated PDF.

## 7. Required migrations (additive only)

Each is a separate, reversible-by-design migration; no table or column is dropped.

| # | Migration | Contents |
|---|---|---|
| M0 | Baseline | Record the four existing migrations in the demo's migration history (no schema change) |
| M1 | Roles and audit | Extend `admin_profiles.role` to owner, manager, kitchen, service, cashier (keep `staff` working as service); `has_permission()`; `audit_logs` with triggers on menu, prices, settings and staff changes |
| M2 | Tables and dine-in | `cafe_tables`: `qr_token`, `qr_active`, `area`, `sort_order`; `orders`: `fulfilment` adds `dine_in`, plus `table_id`, `source`, `cancel_reason`; statuses add `served` and `rejected`; `website_settings.commerce` gets order-type toggles |
| M3 | Menu details | `products`: allergens, dietary tags, label, availability schedule; `categories.parent_id` |
| M4 | Kitchen | `kitchen_tickets` + sync trigger + Realtime publication + kitchen RLS |
| M5 | Billing and payments | `bills`, `bill_counters`, `payment_events`; payments allow `cash` and `upi_counter` and refund status |
| M6 | Reservations | statuses add `arrived`, `seated`; `closures` (special closing dates); approval policy setting |
| M7 | Automation | `automation_events` (outbox), `notification_logs` gets event id, attempts, provider message id |
| M8 | WhatsApp | `whatsapp_contacts` (consent, opt-out), `whatsapp_conversations`, `whatsapp_messages` |
| M9 | Inventory | `inventory_items`, `suppliers`, `inventory_movements`, `recipes` (deduction off until configured) |

Each migration ships with SQL tests in `tests/sql` and is applied to the demo only. Applying them to production is a separate step for later, with your approval.

## 8. External accounts and credentials

| Need | For | Who | Blocks |
|---|---|---|---|
| Meta Business account, verified, with a WhatsApp Business Platform number and approved templates | WhatsApp API ordering and notifications | Café owner | Live WhatsApp only. Demo uses the sink. Verification and template approval can take days |
| WhatsApp provider choice (Meta Cloud API direct, or a BSP such as Gupshup, Interakt, AiSensy) | Same | Owner | Same |
| n8n instance (n8n Cloud or self-hosted) and its URL | Running WF-01 … WF-12 | You / owner | Live workflow tests only. Contracts and exports can be built without it |
| Razorpay account with KYC | Live payments | Owner | Production only; never in the demo |
| GSTIN, GST rate and treatment, bill number format, FSSAI number | Bills | Owner / accountant | Legal bill fields; bills show "to be confirmed" in demo |
| Upstash Redis (or a Supabase-based limiter) | Shared rate limits for public QR ordering | You | Not blocking; in-memory limits work for the demo |
| Vercel Pro (for production) | Vercel Hobby is non-commercial and allows only daily cron jobs | Owner | Production only |

## 9. Decisions I need

Needed from you before the phase that uses them:

- **A. Role model (before Phase 1 roles work).** Replace the three roles with five (owner, manager, kitchen, service, cashier), keeping existing `staff` accounts working as service. This changes `admin_profiles` and every role check, so I'm asking before I do it.
- **B. Dine-in payment rule (before Phase 2).** Today unpaid orders can only be cancelled. For dine-in, the kitchen must cook unpaid orders and the bill is settled at the end. I propose: dine-in orders go to the kitchen unpaid; pickup and delivery keep prepay. This changes a working rule.
- **C. Migration baseline on the demo (before Phase 1).** Record the four existing migrations in the demo's history so new ones can be applied with tracking. No schema or data change.

Café owner decisions (I'll keep these configurable and use clearly labelled demo values meanwhile):

1. Which order types are offered: dine-in, takeaway/pickup, delivery; and the customer-facing word ("pickup" or "takeaway").
2. Table list: labels, seats, areas.
3. Reservations: auto-confirm or staff approval; whether 24 covers per slot and 10 guests per booking stay; buffer between bookings; reminder timing.
4. GST registration, rate, inclusive or exclusive prices, bill format.
5. Real prices, veg marks and opening hours (still unverified).
6. WhatsApp number to use for the API and consent wording.
7. Whether inventory is wanted now, and recipe quantities if so.
8. Open copy questions from QA: "Scheme No. 51" in the footer, and the phone mention in the Contact title.

## 10. Risks

| Risk | Effect | Mitigation |
|---|---|---|
| Demo migration history empty | New migrations can collide | M0 baseline first |
| PR #1 unmerged, `main` lacks demo guards | Merging the wrong branch would deploy without guards | All work branches from the feature branch; PRs target it, never `main` |
| Realtime leaking order data to kitchen | Privacy | Separate `kitchen_tickets` table |
| Vercel Hobby cron is daily only | No frequent retries or reminders from Vercel | Retries run on request plus an n8n or Supabase `pg_cron` schedule (pg_cron needs enabling on the demo) |
| In-memory rate limits | Public QR ordering can be spammed across instances | Database-backed or Redis limiter in Phase 2 |
| WhatsApp approval lead time | Phase 6 live tests wait on Meta | Build against the sink and recorded payloads; mark as not live |
| GST and legal invoice details | Wrong tax on bills | Configurable, blank until confirmed |
| Free-form AI ordering | Wrong orders | Structured flow with explicit confirmation; AI only later, behind validation |
| Scope size | Long project | Phases with tests and a demo check after each |

## 11. Implementation sequence and effort

Effort is focused engineering days by me, excluding waiting on approvals or third parties.

| Phase | Scope | Effort |
|---|---|---|
| 1. Foundation | Remaining QA fixes (Esc and focus traps, pink contrast, reservation errors together, 500 on crafted input, invalid dates, font weight), M0 + M1, permission map, dashboard nav for new modules, Staff module | 2–3 days |
| 2. QR menu and ordering | M2 + M3, Tables & QR module with printable cards, dine-in flow, order-type toggles, shared limiter | 3–4 days |
| 3. Kitchen | M4, `/admin/kitchen` realtime queue, alerts, ageing, reconnect | 2 days |
| 4. Owner and staff dashboards | Overview metrics, order and reservation upgrades (M6), Customers module, audit view | 3 days |
| 5. Billing and payments | M5, bills, print and PDF, counter payments, refund status, gateway contracts | 2–3 days |
| 6. WhatsApp | M8, webhook, consent, structured order flow, templates, sink in demo | 3–4 days |
| 7. n8n | M7, outbox, signed push, retries, WF-01 … WF-12 exports and docs, Automation module | 3 days |
| 8. PWA | Manifest, icons, service worker, mobile layouts for every module | 1–2 days |
| 9. Reports and inventory | Reports module, M9 inventory foundation, stock alerts | 3–4 days |
| 10. QA and demo deploy | Full test suites, Edge checks at the 10 widths, security review, demo deploy, final report | 2 days |
| **Total** | | **24–30 days** |

Status as of this audit:

- Done: Phase 0 audit.
- In progress elsewhere: the two High mobile fixes (menu button overflow, blank page tops with Reduce motion) are being made in the website thread; Phase 1 builds on that commit.
- Pending: Phases 1–10.
- Blocked on others: live WhatsApp, live n8n runs, live payments, legal bill fields.
