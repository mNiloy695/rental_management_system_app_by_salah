# BariManage Flutter App — Documentation Index

End-to-end documentation for the **lightweight Flutter client** of the BariManage rental
management platform (RMS). The Flutter app is a greenfield mobile client that consumes the
existing Django REST API (`rental_management_system`) as a black box.

## Core Docs

| File | Covers |
|---|---|
| [01-architecture.md](./01-architecture.md) | Senior-level architecture: Clean Architecture (feature-first), Riverpod, offline-first engine (Drift + mutation outbox), Dio networking + single-flight token refresh, auth/security, i18n, theming, feature map, 10M-user client design |
| [02-build-guide.md](./02-build-guide.md) | End-to-end build: bootstrap, flavors, dependency budget, module build order, codegen, lint, testing, CI/CD, fastlane, staged rollout, feature flags |
| [03-performance-reliability-scale.md](./03-performance-reliability-scale.md) | Performance budgets (startup, frame, size, memory), observability (Sentry/Firebase/RUM), reliability targets, scale playbook (canary, kill-switch, backpressure) |
| [04-ui-ux-design-system.md](./04-ui-ux-design-system.md) | **GitHub-sourced UI/UX stack**: shadcn_flutter (primary) vs Forui (fallback) — evaluation, design tokens (web base-nova palette parity), web→Flutter component map, theme rules, adoption plan |

## Page Docs (`pages/`)

One document per feature, each with a screen-flow diagram, state matrix, **full API contract
with request/response examples and every response case** (success, validation, auth, conflict,
throttle, network), offline behavior, and push touchpoints.

| Area | Page docs |
|---|---|
| [Auth](./pages/auth/) | Login · Register · Forgot Password · Reset Password |
| [Owner portal](./pages/owner/) | Dashboard · Properties · Tenants · Agreements · Invoices · Payments · Utility Bills · Utility Bill Submissions · Expenses · Wallet · Subscription · Reports · Maintenance · Announcements · Notifications · To-Let · Profile |
| [Tenant portal](./pages/tenant/) | Dashboard · Property · Agreement · Invoices · Payments · Utility Bills · Maintenance · Notifications · Profile |

## Conventions

- Every page doc follows the template in [pages/00-template.md](./pages/00-template.md).
- API paths reference the production base `https://api.barimanage.com/api`.
- JWT: access token 3 min, refresh token 7 days (rotating, blacklisted on logout).
- Error envelope: `{ success: false, message, errors }`.
- Pagination: DRF page-number, `page_size` 20 (max 200), response `{ count, next, previous, results }`.