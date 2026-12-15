# Materio Lean MVP: reference guide (v0.2)

Internal working document. It contains your real costs and margin, so **do not send it to the client**.
Client-facing documents are `CLIENT_HOSTING_PROPOSAL.md` and `CLIENT_ESTIMATE.md`.

This supersedes the scale-out plan in `ARCHITECTURE.md` for phase 1. That document is the phase 2 target
once order volume justifies it. `Materio_Cost_Model.xlsx` holds the scale-up cost model.

**How to read confidence tags.** `[V]` = found in a source this project checked (still often vendor-published).
`[S]` = secondary or conflicting source. `[A]` = my assumption or general knowledge, verify before relying on it.

---

## 1. Commercial summary

| Item | Value |
|---|---|
| Client budget for development and testing | ₹70,000 (4 weeks minimum, 6 weeks maximum) |
| Payment schedule offered to client | 30% at start (₹21,000), 40% after roles and admin demo (₹28,000), 30% on go-live (₹21,000) |
| Managed hosting quoted to client | ₹3,000 per month, flat |
| Your hosting cost (2 GB VPS) | about ₹1,580 per month (section 9) |
| Your hosting margin (2 GB VPS) | about ₹1,420 per month, about ₹17,000 per year |
| Warranty offered | 30 days of bug fixes after go-live |

Exchange rate used everywhere: **₹96 per USD** `[A]`. Re-check before buying.

---

## 2. Scope of phase 1

**In scope**
1. **Customer ordering**: browse catalog, cart, place order, order history and live status. Mobile-friendly web app installable as a PWA. No app-store release.
2. **Admin panel** for internal team and owners: products and categories, vendors, customers, orders, basic reports.
3. **Role-based access control (RBAC)**: owners create roles and choose permissions; create internal users, agents and vendor logins from roles; vendors see only their own data.
4. **Delivery**: status updated manually from the admin panel, plus a tiny delivery-partner web page (assigned orders, Picked up, Delivered, OTP or photo).

**Out of scope (phase 2 and later)**: automatic dispatch, route optimisation, live rider tracking, native Android/iOS apps,
online payments via Razorpay (can be switched on if the client wants it sooner, see open items), multi-city, microservices.

**Gap to raise with the client.** Selling goods in India normally needs GST tax invoices. They are **not** in the estimate.
A simple invoice PDF per order is a small add-on. Decide whether it is in or out before you start, and confirm
the rules with their accountant `[A]`.

### Actors
| Actor | What they do |
|---|---|
| Customer | Orders, tracks, views history |
| Owner | Full control, manages roles and users |
| Internal staff / agents | Run day-to-day operations according to their role |
| Vendor user | Sees and updates only their own orders (and stock or prices if the client decides so) |
| Delivery partner | Sees only assigned orders, marks pickup and delivery |

---

## 3. Order lifecycle

`PLACED` → `CONFIRMED` → `PACKED` → `OUT_FOR_DELIVERY` → `DELIVERED`
with `CANCELLED` and `REJECTED` allowed from early states.

| Transition | Who | Notes |
|---|---|---|
| PLACED | Customer | Stock check at checkout if stock is tracked |
| CONFIRMED / REJECTED | Staff or vendor | Rejection needs a reason |
| PACKED | Vendor or staff | |
| OUT_FOR_DELIVERY | Staff assigns a delivery partner | Assignment is manual |
| DELIVERED | Delivery partner | OTP or photo proof |
| CANCELLED | Customer (before CONFIRMED) or staff | Reason stored |

Every transition is written to `order_status_history` with user, time and note. No automatic timers in phase 1;
the "60 minutes" is a displayed target (an expected-by time) and a column staff can filter on.

---

## 4. Architecture

One server, one repository, one deployable app. Everything runs under Docker Compose.

```
Internet → Cloudflare DNS → VPS (India region)
                              ├─ Caddy (HTTPS, reverse proxy)
                              ├─ App container: Next.js (customer site, admin, delivery page, API routes)
                              ├─ Worker (pg-boss jobs; can run inside the app process at first)
                              ├─ PostgreSQL
                              └─ Backup job (nightly pg_dump → off-server storage)
```

- **Modular monolith.** Folders for identity, catalog, orders, vendors, delivery, reporting. Modules talk through functions, not each other's tables, so they can be split out later.
- **Sizing.** A 2 GB server runs this at launch volume, but that is an estimate `[A]`. Add swap, set memory limits per container and measure before the first real orders. Move to 4 GB if memory is tight (see cost impact in section 9).
- **Staging.** Use the Oracle free tier or a second small compose project for staging only, never for live orders.

---

## 5. Technology choices

| Concern | Choice | Why / caveat |
|---|---|---|
| App | Next.js (App Router), TypeScript | One codebase for customer, admin and delivery pages |
| UI | Tailwind, shadcn/ui, TanStack Table | Free; fast admin screens |
| Database | PostgreSQL | JSONB for flexible product attributes; PostGIS can be added later |
| ORM | Drizzle or Prisma | Typed schema and migrations. Pick one and stay with it |
| Auth | Auth.js or Better Auth, sessions stored in Postgres | No paid identity service. Check that the chosen library supports the login methods you need |
| RBAC | Own tables (section 6) | Custom roles are a core requirement, so build it (about 1 to 2 weeks) |
| Jobs | pg-boss (queue on Postgres) | No Redis to run |
| Maps | Leaflet with OpenStreetMap tiles and pin-drop address | Free. Google Maps is optional; its India pricing and free tier are in section 12 |
| Payments | COD and manual UPI at launch | Razorpay later: 2% plus 18% GST per online payment, no setup fee or AMC `[V]` |
| Notifications | WhatsApp click-to-chat links and email at first | SMS OTP only after DLT registration |
| Files | Local disk or Cloudflare R2 for images | R2 free tier size not verified `[A]` |
| Deploy | Docker Compose, Caddy, GitHub Actions | Single VPS |

**Why not an existing platform?** Medusa, Saleor and similar tools were researched earlier. For this scope the
custom RBAC and manual delivery flow would fight their models, and Medusa's finer-grained RBAC sits in
paid enterprise packages `[S]`. A small custom app is faster and has no license risk.

---

## 6. Data model (outline)

| Table | Key columns |
|---|---|
| `users` | id, name, email, phone, password_hash, type (staff / vendor / delivery / customer), vendor_id (nullable), is_active |
| `roles` | id, name, is_system (Owner is system) |
| `permissions` | key (e.g. `orders.update_status`), description |
| `role_permissions` | role_id, permission_key, scope (`all` / `vendor` / `own`) |
| `user_roles` | user_id, role_id |
| `vendors` | id, name, contact, address, is_active |
| `categories`, `products` | catalog; `attributes` JSONB (brand, grade, size, unit) |
| `vendor_products` | vendor_id, product_id, price, stock (only if vendors manage stock) |
| `addresses` | user_id, line, lat, lng, pincode |
| `orders` | id, customer_id, vendor_id, status, total, payment_method, expected_by, delivery_otp_hash |
| `order_items` | order_id, product_id, qty, unit_price |
| `order_status_history` | order_id, from, to, user_id, note, at |
| `deliveries` | order_id, partner_id, picked_up_at, delivered_at, proof_photo_url |
| `payments` | order_id, method, amount, status, reference |
| `audit_log` | user_id, action, entity, entity_id, before, after, at (append-only) |

Indexes to add from day one: `orders(status, created_at)`, `orders(vendor_id)`, `order_status_history(order_id)`.
Keep money in integer paise to avoid rounding errors.

---

## 7. RBAC detail

**Permission catalogue (starter list)**
`products.view|create|edit|delete`, `vendors.view|manage`, `orders.view|update_status|assign_delivery|cancel`,
`customers.view`, `reports.view`, `users.view|create|edit|disable`, `roles.view|manage`, `deliveries.view_assigned|update`, `audit.view`.

**Scope** (stored per permission per role)
- `all`: every record.
- `vendor`: records belonging to the user's `vendor_id`.
- `own`: records assigned to the user (delivery partner, agent).

**Starter role templates** (editable by the owner): Owner (system, protected), Admin, Operations, Support agent, Vendor manager, Vendor staff, Delivery partner.

**Rules**
1. Every check is on the server: `can(user, 'orders.update_status', order)`. The UI only hides buttons.
2. A user can only grant permissions they hold themselves, and only up to their own scope. This stops privilege escalation.
3. The Owner role cannot be deleted or stripped, and there must always be at least one active owner.
4. Changing a role's permissions takes effect on the next request (no long-lived cached permissions).
5. Disabling a user invalidates all of their sessions.
6. Every role, user and permission change goes to `audit_log`.
7. Vendor users are always filtered by `vendor_id` in the query itself, not after loading data.

**Interpretation of the brief.** "Create roles → create users → create agents → give vendors access" is built as:
roles are templates of permissions; staff, agents and vendor users are all users assigned a role; vendor users additionally carry a `vendor_id`.
Confirm this reading with the client.

**Security basics**: password hashing with a modern algorithm (argon2 or bcrypt), login rate limiting, secure session cookies,
optional two-factor for owners, no secrets in the repository.

---

## 8. Delivery handling

- **Manual flow**: staff assign a partner in the admin panel. The partner opens a mobile web page, sees only their orders, taps Picked up, then Delivered.
- **Proof**: a 4-digit OTP is shown on the customer's order page and entered by the partner. This works without SMS. A photo upload is the fallback.
- **No live tracking** in phase 1. Optional later: partner shares location while on a delivery.
- **PWA limits**: installable on Android Chrome and iOS Safari; background location and reliable push notifications are weaker than native apps, especially on iOS `[A]`. That is the main reason to move to native apps in phase 2.

---

## 9. Hosting: options, recommendation and your costs

### Options compared

| Option | Monthly | Status | Verdict |
|---|---|---|---|
| Oracle Cloud Always Free | ₹0 | Idle rule: an instance can be reclaimed if its 95th-percentile CPU stays under 20% over 7 days `[V]`. Reports of 2026 cuts to the Ampere allowance conflict `[S]` | Dev/staging only |
| **VPS 2 GB** (AWS Lightsail Small, $12 with public IPv4 `[V]`; IPv6-only $10) | about ₹1,150 + 18% GST | Lightsail Mumbai plans include half the data allowance of the listed bundles `[V]`. Confirm the Mumbai price in the console, since docs and pages differed | **Recommended start** |
| VPS 4 GB (Lightsail Medium, $24 `[V]`) | about ₹2,300 + GST | | Upgrade when memory is tight |
| DigitalOcean Bangalore | about $12 for 2 GB `[S]` | Per-plan Bangalore prices not confirmed | Comparable alternative |
| Supabase Pro | $25, about ₹2,400 `[V]` | Free plan pauses inactive projects after about a week `[S]`; you still need app hosting | Not needed for this design |
| E2E Networks | about ₹3,400 + GST `[S]` (rival's page) | Data centres Delhi NCR and Chennai, not Mumbai `[V]` | INR billing, but dearer |
| In-house server | static IP ₹200 to 1,500 per month `[S]` plus electricity, UPS and hardware | No verified power or uptime data | **Not recommended**: no saving over a ₹1,150 VPS, and outages lose orders |

### Server checklist
1. Ubuntu LTS, SSH key login only, root login disabled.
2. Firewall allowing only 80, 443 and SSH. fail2ban and automatic security updates.
3. Docker and Docker Compose; Caddy for automatic HTTPS.
4. Swap file and per-container memory limits.
5. Nightly `pg_dump` to off-server storage, keep 7 to 14 days, **and a restore test before go-live and monthly after**.
6. Weekly provider snapshot of the server (cheap, quick rollback).
7. Uptime monitoring with email or WhatsApp alerts (a free tier is usually enough `[A]`).
8. Secrets in environment files outside the repository.
9. Deploy via GitHub Actions to the server, with a documented rollback command.

### Your monthly cost (2 GB plan, ₹96 per USD)

| Item | ₹ |
|---|---|
| VPS 2 GB ($12) | 1,152 |
| GST on cloud bill (18%) `[A]` | 207 |
| Domain (about ₹800 per year) | 67 |
| Backups, DNS, monitoring | 150 |
| **Your cost** | **1,576** |
| **Client pays** | **3,000** |
| **Margin** | **1,424 (about 47% of the price)** |

**Watch-outs**
- **4 GB plan**: $24 × 96 = ₹2,304, plus GST ₹415, domain ₹67 and backups ₹150 = **about ₹2,935**. At a ₹3,000 flat fee your margin nearly disappears, so quote an upgrade fee in advance (the client proposal already says upgrades are quoted before any change).
- **GST on your invoice**: if the ₹3,000 is GST-inclusive and you are GST-registered, about ₹458 of it is output GST, partly offset by input credit on the cloud bill. Ask your accountant. The client document does not state GST either way.
- **Exchange rate**: each ₹5 move in the dollar rate changes the 2 GB server cost by roughly ₹70.
- **`Materio_Cost_Model.xlsx`**: the `Lean MVP` sheet defaults to a 30% markup (₹2,050). To mirror a ₹3,000 quote, set the markup on the Inputs sheet to about 90%.

### Variable costs outside hosting (client pays directly or you pass through)
Razorpay about 2% plus GST per online payment, none for COD `[V]`; SMS about ₹0.13 to 0.25 each `[S]` plus DLT registration; WhatsApp message fees `[A]`; Apple $99 per year and Google $25 one-time only if native apps are built `[A]`.

---

## 10. Build and test plan (4 to 6 weeks)

| Week | Build | You test |
|---|---|---|
| 1 | Repo, CI, server, database, auth, roles, permissions, users | Login, permission matrix, escalation attempts, disabled users |
| 2 | Admin panel: products, vendors, customers, orders, basic reports | CRUD, vendor-scoped views, audit log entries |
| 3 | Customer app: catalog, cart, checkout (COD, UPI manual), order history and status | Full order flows on Android Chrome and iOS Safari |
| 4 | Delivery page, OTP and photo proof, end-to-end tests, fixes, go-live | Whole lifecycle, backup restore, rollback |
| 5 to 6 | Buffer for client feedback and fixes | Retest changed areas |

**Test checklist you run yourself**
- Every role: log in and confirm it can do only what was granted. Try URLs and API calls directly, not just buttons.
- A vendor user cannot see another vendor's orders by changing an ID in the URL.
- A user cannot create a role or user with more permission than they hold.
- Cancel, reject and double-submit cases for orders (double-click on place order must not create two).
- Large order, many items, long addresses, Hindi or other non-English text.
- Slow network and small screens (₹8,000-class Android phone).
- Backup and restore on a clean server.
- Smoke test: 50 simultaneous users placing orders (a simple script is enough).

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| One server is a single point of failure | Backups, snapshots, tested restore; promise no uptime figure to the client |
| Data loss | Off-server nightly backups and restore tests |
| Scope creep inside ₹70,000 | Written scope, one feedback round per milestone, changes quoted separately |
| Client decisions arrive late | Ask the five open questions in week 1; the timeline is conditional on them |
| Memory pressure on 2 GB | Limits, swap, measure early; upgrade fee agreed in advance |
| Missing GST invoices | Raise now; add a simple invoice PDF if needed |
| Personal data (phone, addresses) | Collect only what is needed, show a privacy notice, allow deletion. India's DPDP Act core duties apply from about May 2027 `[S]`; build consent and deletion in from the start |
| PWA limits on iOS | Set expectations; native apps are the phase 2 answer |

---

## 12. Upgrade path and triggers

Move to the next step when you see any of these sustained: memory above about 80%, CPU above about 70%, database slow queries,
or the client wanting live tracking or dispatch.

1. Resize the VPS (2 GB → 4 GB).
2. Move Postgres to a managed database and add a second app server.
3. Native apps (Capacitor or Expo) against the same API.
4. PostGIS, OSRM/VROOM dispatch, live tracking and SLA timers from `ARCHITECTURE.md`.
5. Razorpay, SMS OTP and WhatsApp notifications as volume and budget allow.

Google Maps India reference prices `[V]`: Geocoding and Directions-type Essentials calls about $1.50 per 1,000 after a 70,000 free monthly allowance;
Pro-tier calls $3.00 per 1,000 after 35,000 free. Legacy APIs are being replaced by newer ones, so check the live page before using it.

---

## 13. Open items

1. Vendor model: do vendors only update their own orders, or also manage stock and prices? This changes the data model (`vendor_products`) and the estimate.
2. Customer login: email or Google at first, or phone OTP (needs DLT registration)?
3. Payments at launch: COD and manual UPI only, or Razorpay from day one?
4. Launch city and delivery area.
5. Role list the client expects first.
6. GST invoices in or out of scope.
7. Is ₹3,000 per month GST-inclusive?
8. Who owns backups and server maintenance after handover?

---

## 14. Sources checked (Dec 2026)

- AWS Lightsail pricing: https://aws.amazon.com/lightsail/pricing and bundle docs https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-bundles.html
- Oracle Always Free: https://docs.oracle.com/iaas/Content/FreeTier/resourceref.htm
- Supabase pricing: https://supabase.com/pricing
- E2E Networks pricing: https://www.e2enetworks.com/pricing.md
- Razorpay pricing: https://razorpay.com/pricing
- Google Maps India pricing: https://developers.google.com/maps/billing-and-pricing/pricing-india
- Static IP price range (ISP marketing material): https://www.airtel.in/b2b/insights/blogs/static-ip-for-education-price-security

Anything tagged `[S]` or `[A]` above was not confirmed from an authoritative source. Check prices on the provider's page the day you buy.
