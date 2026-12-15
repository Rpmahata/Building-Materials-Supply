# Materio: Phase 1 Platform and Managed Hosting Proposal

## 1. What we will build first

A focused first version of Materio that lets you start taking and managing orders now, and grow later.

**Customer ordering (mobile-friendly web app)**
- Browse the catalog, add to cart, place orders, and track order status.
- Works on any phone browser and can be added to the home screen. No app-store release is needed to launch.

**Admin panel for your team and owners**
- Manage products, vendors, orders and customers, with basic business reports.
- **Role-based access:** owners create roles (for example Operations, Support, Vendor Manager) and choose exactly what each role can see and do.
- Owners create team members and agents from those roles. Vendors get their own logins that show only their own orders.
- A change history records who did what.

**Delivery**
- Delivery status is updated from the admin panel.
- A very small mobile page for delivery partners: see assigned orders, mark Picked up and Delivered, and confirm with an OTP or photo.

**Later phases (not included now):** automatic dispatch, route optimisation, live rider tracking and native Android/iOS apps. The platform is built in separate modules so these can be added as order volume grows.

## 2. Technology

| Area | Choice |
|---|---|
| Application | One TypeScript web application (Next.js) for customers, admin and delivery partners |
| Database | PostgreSQL |
| Access control | Custom roles and permissions, enforced on the server |
| Maps | OpenStreetMap with pin-drop addresses |
| Payments | Cash on delivery and UPI at launch; online payments via Razorpay can be switched on when you are ready |
| Hosting | Cloud server in an Indian region, with HTTPS and automatic daily backups |

## 3. Managed hosting: ₹3,000 per month

One fixed monthly fee covers running the platform for you.

**Included**
- Production cloud server hosted in India, sized for the launch phase.
- Secure HTTPS website and admin access.
- Automatic daily database backups, stored off the server, with restore checks.
- Uptime monitoring and alerts.
- Regular security and software updates.
- Deployments of approved updates.
- Business-hours support for hosting and server issues.

**Not included (billed separately, based on actual use)**
- Domain name registration and renewal.
- Payment gateway charges (Razorpay charges a percentage per online payment; none for cash on delivery).
- SMS or WhatsApp messages, if enabled.
- Paid map services, if used instead of the free map option.
- New features or changes beyond the agreed scope.

**Growth:** if traffic outgrows the launch server, we will tell you in advance and quote the upgrade before making any change.

## 4. Decisions we need from you
1. Should vendors only see and update their own orders, or also manage their own stock and prices?
2. How should customers log in at launch: email or Google, or phone OTP (needs SMS registration)?
3. Payments at launch: cash on delivery and UPI only, or online payments from day one?
4. Which city and delivery area do we launch in?
5. Which roles do you expect to need first (for example Owner, Operations, Support, Vendor, Delivery)?

## 5. Next steps
1. You confirm the decisions above.
2. We agree the build scope and schedule.
3. We set up hosting, then build and release in stages for your review.
