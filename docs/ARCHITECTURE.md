# Materio: Architecture & Build Plan (v0.1)

Status: draft from client diagram plus six-track research. Stars, licenses and
commit dates below are **unverified** unless marked. GitHub API access was blocked
during research, so re-check every dependency's LICENSE before adopting it.

## 1. Decisions (confirmed by client)

| # | Decision |
|---|---|
| 1 | Launch in **one city** first (city TBD; Bengaluru or Mumbai suggested) |
| 2 | "60 min" is a **target ETA, not a hard guarantee**. Missing it is tracked as an SLA metric and escalated, but there is no automatic penalty. Scheduled slots remain available as an option. *(Interpretation of the client's answer; confirm.)* |
| 3 | Vendors are **both** Materio-run hubs and third-party shops |
| 4 | Language: **TypeScript** everywhere |

## 2. Changes to the client diagram
- Drop **Stripe** (invite-only for Indian businesses). Razorpay only.
- Drop **MongoDB**. Postgres JSONB covers flexible catalog attributes.
- **Modular monolith** plus one separate dispatch service. No microservices or Kubernetes at MVP.
- Add the **Driver app** to the UI layer (it only appears in the workflow strip today).
- Fix the Vendor App box: the Catalog to Payment steps are the *customer* journey. The vendor flow is accept, confirm stock, pack, hand over.

## 3. Target stack

| Layer | Choice | Notes |
|---|---|---|
| Commerce core | Medusa (MIT) + Mercur (MIT core) | Spike required, see section 5 |
| Dispatch/SLA service | Node/TypeScript (NestJS), Postgres + PostGIS, Redis, H3 | Custom, core differentiator |
| Routing | OSRM (table/route) + VROOM (solver) | Separate bike and van profiles |
| Timers | BullMQ + `sla_deadline` column + 30s reconciler | Temporal as a later upgrade |
| Mobile | Expo/React Native monorepo, 3 apps | Customer, vendor, driver |
| Maps | MapLibre display; Google/Ola for geocoding and pin-drop | |
| Admin/ops | Refine (MIT) + Next.js | |
| Payments | Razorpay (UPI, Route for payouts); COD in-app | |
| SMS/OTP/WhatsApp | MSG91 (TRAI DLT registration required) + FCM | |
| GST | GSP API (e.g. ClearTax / Masters India) | Not embedding GPL code |
| Cloud | AWS ap-south-1 | |

**Avoid:** Fleetbase (AGPL, weak dispatch), Vendure (GPLv3), ERPNext/Frappe (GPL, heavy),
Bagisto/Spree (paid multi-vendor), CodeCanyon clones (paid, restricted).

## 4. Order lifecycle and SLA
States: CREATED, VENDOR_PENDING, VENDOR_ACCEPTED, RIDER_ASSIGNED, PICKED_UP, DELIVERED,
plus CANCELLED / REJECTED. Store transitions in an append-only `order_events` table.

Client timeline (targets): T0 placed; T5-10 vendor validated; T10-15 dispatch;
T15-25 pickup; T25-50 transit; T50-60 delivered.
Escalation checkpoints at T+10 / T+25 / T+45 min widen the search radius, reassign, or
fall back to a 3PL (Porter first). Inventory is reserved at order creation with a TTL.

Realistic 60-min SKUs: paint, hardware, plumbing, electrical, and cement up to
about 10 bags from hub stock. Plywood, bulk cement and aggregates: 2-hour or scheduled slots.

## 5. Spike plan (1-2 weeks, before committing)
1. Stand up Medusa + Mercur locally. Verify vendor-scoped inventory and pricing, the Mercur LICENSE and which features are enterprise-only.
2. Add a Razorpay payment module (check for a maintained community plugin first) and a Razorpay Route payout path.
3. Prototype the dispatch service: H3 + Redis GEO shortlist, then VROOM, over an OSRM India extract.
4. Run the order workflow with BullMQ + reconciler. Decide on Temporal with evidence.
5. Verify Enatega app frontends' LICENSE files before forking any UI.
Fallback if Mercur fails: Medusa + custom vendor module.

## 6. Compliance checklist
- TRAI DLT registration (about 1-2 weeks lead time).
- GST invoicing and e-way bill (goods over Rs 50k; verify thresholds).
- DPDP Act: itemised consent, location retention limits, deletion flow. Core duties apply from about May 2027.
- Transistorsoft background geolocation needs a paid license for release builds (or use expo-location).

## 7. Risks
- Cement margin is thin (about 3-6%, unverified). Needs a mix with paint/hardware and a minimum order value.
- Heavy-vehicle entry rules in Mumbai/Delhi.
- Vendor stock accuracy for third-party shops.
- Dunzo lesson: do not subsidise speed without density.

## 8. Open items
- Which city?
- Hub inventory ownership vs third-party vendor stock sync (both models).
- Contractor credit/B2B terms.
- Confirm the "60-min target, not guarantee" interpretation.
