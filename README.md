# Eternals EPM Web Platform

Eternals EPM is being developed as a responsive web platform. There is no Android app requirement.

## Separate websites
- `/member` — member-facing website.
- `/admin` — separate administrator website.
- Both will use one shared backend and database when that layer is implemented.
- The existing root `index.html` remains the current prototype and is not replaced by this foundation work.

## Member website
- Registration and secure OTP login
- Member profile
- Communities, groups and sports discovery
- Upcoming sessions and event details
- First-come-first-served bookings
- Capacity limits and waitlist
- Wallet, top-ups and event payments
- Cancellation, refund and on-time credit rules
- Booking history and notifications

## Admin website
- Super Admin, Community Admin and Group Admin roles
- Admin authentication with multi-factor protection
- Community, group and member management
- Session creation, publishing and booking-open dates
- Capacity, eligibility and pricing configuration
- Booking and waitlist management
- Cancellation, refunds, wallet ledger and reporting
- Audit trail

## Planned architecture
- Responsive member and administrator web frontends
- Shared API/backend
- PostgreSQL database
- OTP identity provider
- Payment gateway suitable for India
- Notification integrations

## Current status
This branch creates the separate website foundations only. It does not yet provide production authentication, backend storage, live booking concurrency, wallet accounting or payment processing. Those must be implemented and tested before real members use the platform.

The current GitHub Pages deployment can preview the static foundations at `/member/` and `/admin/` after merge and publication. Production backend features will require application hosting and a database; GitHub Pages alone is not sufficient.
