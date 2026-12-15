# Materio Lean MVP: scope, stack and hosting (v0.1)

Supersedes the scale-out plan in `ARCHITECTURE.md` for the first phase. That document
becomes the phase 2 target once order volume justifies it.

## 1. Scope (phase 1)
1. **Customer ordering**: browse catalog, cart, place order, order history and status. Delivered as a mobile-friendly web app (PWA), no app-store build at first.
2. **Admin panel for the internal team and owners**: products, vendors, orders, customers, reports.
3. **Role-based access control (RBAC)**:
   - Admin creates roles and ticks custom permissions for each.
   - Admin creates internal users from those roles, and creates agents from them.
   - Vendors get logins through roles, scoped to their own data.
4. **Delivery**: updated manually from the admin panel, plus a very small delivery-partner page (mobile web): assigned orders, Picked up, Delivered (OTP or photo).
5. **Not in phase 1**: automatic dispatch, route optimisation, live rider tracking, native apps, microservices.

## 2. Stack (TypeScript, one repo, one deployable)

| Concern | Choice | Why |
|---|---|---|
| App | Next.js (App Router), TypeScript | One codebase serves customer site, admin and delivery page |
| UI | Tailwind + shadcn/ui, TanStack Table | Free, fast to build admin screens |
| DB | PostgreSQL (self-managed on the VPS) | One database, JSONB for catalog attributes, PostGIS later |
| ORM | Drizzle or Prisma | Typed migrations |
| Auth | Auth.js or Better Auth, sessions in Postgres | No paid identity service |
| RBAC | Own tables: `permissions`, `roles`, `role_permissions`, `users`, `user_roles`, plus `vendor_id` scope on users | Custom roles are a core requirement, so build it (about 1-2 weeks) |
| Background jobs | pg-boss (Postgres-backed queue) | No Redis needed |
| Maps | Leaflet + OpenStreetMap tiles, pin-drop address; Google only for autocomplete if needed | Free |
| Payments | COD and manual UPI first; Razorpay when ready (no fixed fee, per-transaction only) | Avoids fixed costs |
| Notifications | WhatsApp click-to-chat links and email at first; SMS OTP later after DLT registration | Avoids per-message and setup cost |
| Files | Local disk or Cloudflare R2 | Product images |
| Deploy | Docker Compose, Caddy (auto HTTPS), GitHub Actions | One VPS |

### RBAC design notes
- Permissions are code-defined strings (e.g. `orders.view`, `orders.update_status`, `products.edit`, `users.create`, `roles.manage`).
- Each permission has a scope: `all`, `vendor` (only own vendor's data) or `own` (only records assigned to the user).
- The Owner role is system-protected and cannot be deleted or have its permissions removed.
- Every check happens on the server (`can(user, permission, resource)`). The UI only hides buttons.
- An append-only `audit_log` records who changed what.
- Users can only grant permissions they hold themselves, to prevent privilege escalation.

## 3. Hosting options (prices checked Dec 2026; see caveats)

| Option | Approx monthly | Verdict |
|---|---|---|
| Oracle Cloud Always Free (Mumbai) | ₹0 | Dev/staging only. Idle instances can be reclaimed, and user reports describe limits being cut in 2026. Do not run live orders on it. |
| Single VPS, 2 GB (Lightsail $12, DigitalOcean BLR1 about $12 unverified) | about ₹1,150 + GST | **Recommended start** |
| Single VPS, 4 GB (Lightsail $24) | about ₹2,300 + GST | Upgrade when 2 GB is tight |
| Supabase Pro ($25, first project) | about ₹2,400 | Free plan pauses inactive projects after a week; Pro adds cost and you still need app hosting |
| E2E Networks (Delhi NCR/Chennai, 4 vCPU/8 GB about ₹3,400 per a rival page, unverified) | about ₹3,400 + GST | INR billing and Indian company, but dearer than a VPS |
| In-house server | Static IP ₹200-1,500/mo plus electricity, UPS, hardware | **Not recommended.** No verified saving over a ₹1,150 VPS, and power or ISP outages mean lost orders. |

Rate assumed: ₹96 per USD. Lightsail Mumbai plans include half the data transfer allowance.

**Must-haves wherever it runs:** daily `pg_dump` to off-server storage (Cloudflare R2 or similar),
a tested restore, automatic HTTPS, firewall limited to 80/443/SSH, and uptime monitoring (free tier).

## 4. Running cost and what to quote the client

| Item | Your cost per month |
|---|---|
| VPS 2 GB ($12 at ₹96) | about ₹1,150 |
| GST on cloud bill (18%) | about ₹210 |
| Domain (about ₹800/yr) | about ₹70 |
| Backups, DNS, monitoring | about ₹150 |
| **Your total hosting cost** | **about ₹1,580** |
| Markup (placeholder 30%, edit in `Materio_Cost_Model.xlsx`, Inputs sheet) | about ₹470 |
| **Quote to client** | **about ₹2,050 per month** |

Markup applies to hosting only. The `Lean MVP` sheet in the spreadsheet recalculates all of this
from the exchange rate and markup inputs. App-store accounts apply only if native apps are built
(Apple $99/yr, Google $25 once).

Variable: Razorpay about 2% + GST per online payment (none for COD); SMS about ₹0.2 each only once OTP is added.

## 5. Upgrade path
- Keep modules separate inside the codebase (identity, catalog, orders, delivery, vendors).
- PWA to native later (Capacitor or Expo) against the same API.
- Move Postgres to a managed database and add a second server when load needs it.
- Add PostGIS, OSRM/VROOM dispatch and live tracking from `ARCHITECTURE.md` when volume justifies.

## 6. Open items
- Vendor model: do vendors see and update only their own orders, or also manage their own stock and prices?
- Customer login: phone OTP (needs DLT) or email/Google at first?
- Payments at launch: COD and UPI-manual only, or Razorpay from day one?
- Who owns backups and server maintenance?
