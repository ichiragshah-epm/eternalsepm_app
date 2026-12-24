# Eternals EPM Web Platform

Eternals EPM is being developed as a responsive web platform. There is no Android app requirement.

## EP-01 — Separate website foundation

The repository now contains two independent React + TypeScript + Vite web applications:
- `apps/member` — member-facing website.
- `apps/admin` — administrator website.

The earlier `/member` and `/admin` static preview pages are retained as simple previews. The existing root `index.html` prototype is also unchanged.

### Run locally
- Install dependencies from the repository root with `npm install`.
- Start member website: `npm run dev:member`.
- Start admin website: `npm run dev:admin`.
- Build both: `npm run build`.

## Planned shared platform

Both websites are intended to connect to one shared backend and database.

### Member website
- Registration and secure OTP login
- Member profile
- Communities, groups and sports discovery
- Upcoming sessions and event details
- First-come-first-served bookings
- Capacity limits and waitlist
- Wallet, top-ups and event payments
- Cancellation, refund and on-time credit rules
- Booking history and notifications

### Admin website
- Super Admin, Community Admin and Group Admin roles
- Admin authentication with multi-factor protection
- Community, group and member management
- Session creation, publishing and booking-open dates
- Capacity, eligibility and pricing configuration
- Booking and waitlist management
- Cancellation, refunds, wallet ledger and reporting
- Audit trail

## Planned architecture
- Separate responsive web applications
- Shared API/backend
- PostgreSQL database
- OTP identity provider
- Payment gateway suitable for India
- Notification integrations

## Current status and limitations
EP-01 establishes the two frontend application foundations and their separate entry points. It does not yet provide production authentication, backend storage, live booking concurrency, wallet accounting or payment processing. These capabilities belong to later backlog stories and must be tested before real members use the platform.

The static preview pages and existing root prototype do not make the production platform live. Production deployment will require suitable application hosting and a database; GitHub Pages alone is not sufficient for the complete platform.
