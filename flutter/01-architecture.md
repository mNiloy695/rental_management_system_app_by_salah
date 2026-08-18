# 01 — BariManage Flutter: Senior-Level Architecture

Target: **10 million users** · Lightweight APK · Offline-first · Riverpod · Feature-first Clean Architecture
Consumes the existing Django REST API (`rental_management_system`) as a black box.

---

## 1. System Context

```mermaid
flowchart LR
    subgraph Mobile["Flutter App (this doc)"]
        UI["Screens (go_router)"]
        APP["Application layer (Riverpod)"]
        DATA["Data layer (Dio / Drift / Repos)"]
        LOCAL[("Drift SQLite cache + mutation outbox")]
        SECURE[("flutter_secure_storage")]
    end

    subgraph Backend["Existing BariManage backend (black box)"]
        API["Django REST API\napi.barimanage.com/api"]
        JWT["JWT\naccess 3min / refresh 7d"]
        FCM["FCM push\nfirebase-admin"]
        R2["Cloudflare R2\npresigned uploads"]
    end

    UI --> APP --> DATA
    DATA -->|"HTTPS JSON (Dio)"| API
    DATA <--> LOCAL
    DATA --> SECURE
    API --> JWT
    FCM -.->|"push notification"| UI
    DATA -->|"presigned PUT"| R2
```

- **One API contract, two clients.** The web app (Next.js) and this Flutter app share the same
  Django endpoints; Flutter never calls the web frontend.
- **Auth**: phone + password login, phone-OTP registration/reset; access token 3 min, rotating
  refresh token 7 days, refresh token blacklisted on logout.
- **Media**: direct-to-R2 presigned PUT for uploads (5 min expiry), presigned GET for downloads
  (1 h); the backend already transcodes to WebP 800×800 — the app must not re-encode.

---

## 2. Design Principles (in priority order)

1. **Lightweight** — small APK, low memory, fast startup on mid-range Android (BD market).
   Every dependency is justified; `flutter_lints` + a dependency budget enforce it.
2. **Offline-first** — reads serve from Drift cache instantly; writes queue in an outbox and
   sync when online. The backend already supports idempotency keys — replay is safe.
3. **Layered, feature-first** — domain logic never leaks into widgets; features are folders,
   not packages (keeps build times low, tree shaking effective).
4. **Compile-safe state** — Riverpod with generated providers; no `any`, no stringly-typed state.
5. **Resilient** — fail-open on cache/network (mirrors backend fail-open wrappers), single-flight
   token refresh, retry with exponential backoff, graceful degradation to stale data with
   `lastSyncedAt` banners.

---

## 3. Layer Architecture

```mermaid
flowchart TB
    subgraph P["PRESENTATION"]
        W["Widgets / Screens"]
        P_CTRL["Riverpod Notifiers (AsyncNotifier)"]
    end
    subgraph A["APPLICATION (domain)"]
        USES["Use cases / services"]
        MODELS["Pure domain models"]
    end
    subgraph D["DATA"]
        REPOS["Repository implementations"]
        DTO["DTOs (freezed/json_serializable)"]
        NET["Dio + interceptors"]
        DB["Drift DAOs"]
        CACHE["Cache policy / expiry"]
        OUTBOX["Mutation outbox"]
    end

    W --> P_CTRL --> USES --> REPOS
    REPOS --> NET -->|"REST"| API["Django API"]
    REPOS --> DB --> LOCAL[("SQLite")]
    REPOS --> OUTBOX --> NET
    REPOS --> CACHE
    USES --> MODELS
```

- **Screens** only read providers and call `ref.read(...)`. No business rules in widgets.
- **Notifiers** orchestrate use cases, own loading/error state, map DTO → domain models.
- **Repositories** are the only layer that knows about Dio/Drift. Domain models are
  platform-agnostic (no `json_annotation` in domain).
- **Single-directional dependencies**: presentation → application → data. Domain never imports
  data or presentation.

---

## 4. Project Structure (feature-first)

```
lib/
├── main.dart                  # entry, bootstrap, ProviderScope
├── app/
│   ├── app.dart               # MaterialApp.router, theme, i18n
│   ├── router.dart            # go_router: public/auth/owner/tenant shells
│   ├── theme/                 # colors, typography, components (Material 3)
│   └── l10n/                  # ARB files: en.arb, bn.arb (generated)
├── core/
│   ├── api/                   # Dio client, interceptors, token store interface
│   ├── auth/                  # session state, token refresh, biometric lock
│   ├── cache/                 # Drift database, DAOs, TTL policies
│   ├── sync/                  # outbox engine, WorkManager jobs, connectivity
│   ├── errors/                # Failure types, error mapper (backend envelope)
│   ├── network/               # connectivity watcher, retry policy
│   ├── push/                  # FCM wiring, token registration, routing
│   ├── utils/                 # currency (BDT), date, validation
│   └── widgets/               # shared: StatCard, StatusBadge, EmptyState, AppButton
├── features/
│   ├── auth/                  # login, register, forgot/reset password
│   ├── owner_dashboard/       # dashboard widgets + notifier
│   ├── properties/            # list/detail/create/edit
│   ├── tenants/               # list/detail/create/edit, documents
│   ├── agreements/            # list/detail/create/edit
│   ├── invoices/              # list/detail, payments history, SMS reminder
│   ├── payments/              # list/create
│   ├── expenses/              # list/create, summary
│   ├── utility_bills/         # owner create/list, submissions review
│   ├── wallet/                # balance, recharge, SMS logs
│   ├── subscription/          # packages, checkout, success
│   ├── reports/               # date-range filters, charts
│   ├── maintenance/           # owner tracking
│   ├── announcements/         # owner broadcast
│   ├── notifications/         # in-app feed, read status
│   ├── to_let/                # public listings + owner listings
│   ├── tenant_dashboard/      # tenant portal
│   ├── tenant_property/       # property view
│   ├── tenant_agreement/      # agreement view
│   ├── tenant_invoices/       # invoice list/detail/pay
│   ├── tenant_payments/       # history
│   ├── tenant_utility_bills/  # view + submit proof
│   ├── tenant_maintenance/    # request CRUD
│   └── profile/               # owner + tenant profile, change password
└── shared/                    # shared domain models (User, PaginatedResponse<T>)
```

Each feature folder:

```
properties/
├── domain/            # models, use cases (pure Dart)
├── data/              # repository impl, DTOs, DAOs (if local state needed)
└── presentation/      # screens, widgets, notifiers, providers
```

---

## 5. State Management — Riverpod

| Concern | Mechanism |
|---|---|
| Server state | `AsyncNotifierProvider` per feature; refetch policies: `Refresh.whileVisible`; `retry` on failure |
| Cache | Drift as source of truth for cached entities; Riverpod notifiers read repo (memory + SQLite) |
| Client state | `NotifierProvider` (form state, filters, pagination cursor) |
| Auth session | `AuthController` (Notifier) — status: unknown / unauthenticated / authenticated(owner|tenant) / locked |
| UI ephemera | local `StateProvider`s inside feature scope; no global UI store (unlike web's zustand) |

Rules:

- One `AsyncNotifier` per list/detail view; never keep server lists in widget state.
- All providers auto-dispose except session, connectivity, and sync engine.
- Mutations: optimistic update in Drift + outbox → notify; rollback on failure.
- No `ChangeNotifier`/`setState` beyond widget-local focus/animation state.

---

## 6. Offline-First Engine

```mermaid
flowchart LR
    WRITE["User action"] -->|"1. write to outbox (idempotency_key)"| OUTBOX[("SQLite outbox")]
    OUTBOX -->|"2. optimistic UI + local DB update"| UI["UI reflects change instantly"]
    OUTBOX -->|"3. connectivity available"| DISPATCH["SyncWorker (WorkManager)\nserial queue, backoff"]
    DISPATCH -->|"POST/PATCH/DELETE with idempotency_key"| API["Django API"]
    API -->|"4. 2xx"| ACK["mark outbox row done"]
    API -->|"4xx idempotency conflict"| RESOLVE["adopt server state, drop row"]
    API -->|"5xx/network"| RETRY["retry w/ exponential backoff\n(15s → 30min), cap 24h"]
```

- **Read path**: try Drift (TTL per entity, default 5 min to match dashboard cache) → show stale +
  `lastSyncedAt`; refresh in background; if offline show stale + offline banner.
- **Write path**: every mutation generates `idempotency_key` (UUID v4, persisted). Backend
  payments/subscription already honor idempotency — replay is safe, no double-charge.
- **Sync jobs** (WorkManager): `syncOutbox` (expedited, network-connected, not low-battery),
  `prefetchDashboard` (periodic 15 min), `refreshTokenWarmup` when session near expiry.
- **Conflict policy**: server wins for money entities (invoices, payments, wallet); last-write-wins
  for labels (property name, tenant notes). Rejected writes surface a per-row conflict banner.
- Money-sensitive screens (payments, recharge) require online state; local draft is kept.

---

## 7. Networking — Dio

- Single `Dio` instance: `baseUrl = https://api.barimanage.com/api`, `connectTimeout 10s`,
  `receiveTimeout 15s`, `Accept-Language` from locale.
- **Auth interceptor**: attaches `Authorization: Bearer <access>` from secure storage (memory
  cache first). On 401 → **single-flight refresh** (`/auth/token/refresh/`), queued requests
  replay; refresh failure → sign-out to `/login`.
- **Error interceptor**: maps backend envelope `{success:false, message, errors}` + DRF
  `detail`/`non_field_errors` → typed `Failure(message, fieldErrors)`. Network errors →
  `OfflineFailure` → triggers outbox/offline UI.
- **Pagination**: DRF page-number contract `{count,next,previous,results}`; `PagedQuery<T>`
  helper with `page` + `search` + filter params; infinite scroll via `loadMore` (page_size 20).
- **Media**: `getMediaUrl()` resolves R2 presigned GET URLs through the API response fields;
  uploads go through `POST /auth/presigned-upload-url/` → direct R2 PUT (WebP optimized by
  backend — client uploads original, backend transcodes).
- Retry policy: GET idempotent requests retried ×2 with jittered backoff; POST never auto-retried
  (outbox owns retries).
- Certificate pinning: pinned public keys (see §9); disabled in `dev` flavor only.

---

## 8. Auth & Session

```mermaid
sequenceDiagram
    participant U as User
    participant S as Screen
    participant A as AuthController
    participant K as SecureStorage
    participant API as Django API

    U->>S: enter app
    S->>A: bootstrap()
    A->>K: read refresh token
    K-->>A: token (or none)
    alt no token
        A-->>S: unauthenticated → /login
    else token near expiry
        A->>API: POST /auth/token/refresh/
        API-->>A: new access+refresh
        A->>K: store (rotate)
        A-->>S: authenticated(role)
    else token valid
        A-->>S: authenticated(role)
    end
    S-->>S: role → owner /dashboard or tenant /tenant
```

- **Storage**: access token in memory only; refresh token in `flutter_secure_storage`
  (Keychain/Keystore), rotating on every refresh; logout calls `POST /auth/logout/`
  (backend blacklists) then wipes storage + Drift (per-account DB partitioning).
- **Biometric lock**: optional app lock (`local_auth`); on resume, if lock enabled and
  background > 2 min → lock screen, biometric/passcode re-auth, session remains valid.
- **Multi-account**: single account per install (matches web); tenant + owner roles are not
  simultaneously logged in — role gate redirects cross-portal.
- **Forgot password**: `POST /otp/send/` (type `reset_password`) → `POST /otp/verify/`
  → `reset_token` held in memory → `POST /otp/reset-password/`. Never persisted.
- **Register**: OTP two-step; after successful register, auto-login (reuse web flow semantics).

---

## 9. Security (OWASP MASVS-informed)

| Control | Implementation |
|---|---|
| Secrets | None in binary. `--dart-define` for non-secret config; secrets (API keys) server-side only |
| Token at rest | `flutter_secure_storage` (Keystore/Keychain, AES-GCM on Android) |
| Transport | TLS 1.2+ only; certificate/public-key pinning (non-dev flavors) |
| Data at rest | Drift encrypted via `sqlcipher_flutter_libs` + key in secure storage (device-level toggle for perf on low-end) |
| Input | Client-side validation mirrors backend (E.164 phone, BDT amounts, NID format); never trust client — server is authority |
| Tamper | Android: Play Integrity API check on login + wallet screens (non-blocking degrade); iOS: App Attest on sensitive actions |
| Privacy | Min SDK target 23+; no clipboard leakage of credentials; screenshots blocked on wallet/lock screen (`FLAG_SECURE`) |
| Logging | No PII in logs; redaction interceptor for sensitive fields (password, OTP, tokens) |

---

## 10. UI/UX, i18n, Theming, Accessibility

- **UI/UX stack (GitHub-sourced)**: **shadcn_flutter** (84 components, standalone ecosystem,
  BSD-3) as the design system — mirrors the existing web frontend's shadcn/base-ui
  `base-nova` palette for one design language across web + mobile. Full token map, component
  map, and adoption plan in **[04-ui-ux-design-system.md](./04-ui-ux-design-system.md)**.
  Material widgets only where platform behavior matters (keyboard, date picker).
- **i18n**: ARB (en, bn) via `flutter_gen`/`gen_l10n`; locale from system or in-app switcher
  (persisted); `Accept-Language` header mirrors locale; Bengali numerals via `intl` BDT
  formatter (matches `src/lib/currency.ts` behavior, incl. "Taka in words" for receipts).
  `ShadcnLocalizations.delegate` registered for shadcn_flutter strings.
- **Theme**: shadcn_flutter tokens seeded to the web palette — primary `#0B5A3E`,
  accent gold `#B8944F` (light) / `#C9A96E` (dark), off-white `#FAF9F6` / charcoal `#121212`,
  radius 12px, light + dark from system; BN font stack (Noto Sans Bengali) bundled-subset
  to avoid tofu glyphs and network fonts.
- **Accessibility**: minimum tap target 48dp (`Density.comfortable`), semantics labels on
  icon actions, contrast ≥ 4.5:1, screen-reader-safe flows for forms (error announcement),
  dynamic type support.
- **Layout**: owner portal responsive (list ⇄ grid at 600dp), tenant portal single-column;
  BottomNav ≤ 5 destinations on mobile, NavigationRail on tablet.

---

## 11. Feature Map ↔ Backend Endpoints

| Feature | Primary endpoints | Local cache | Offline write |
|---|---|---|---|
| Auth | `/api/auth/*`, `/api/otp/*` | session | — |
| Owner dashboard | `/api/owner-dashboard` | 5 min TTL | — |
| Properties | `/api/property/`, `…/{id}/invoices/` | yes | yes |
| Tenants | `/api/tenant/`, `…/agreements/`, `…/invoices/` | yes | yes (create) |
| Agreements | `/api/agreements`, `…/without-invoice?month_date=` | yes | yes |
| Invoices | `/api/invoices`, `…/payments/` | yes | no (online check) |
| Payments | `/api/payments` | yes | outbox + online check |
| Expenses | `/api/expenses`, `…/summary/` | yes | yes |
| Utility bills | `/api/utility-bills`, `submit-payment`, `review-payment` | yes | yes (owner), proof online |
| Wallet | `/api/wallet/balance`, `/transactions`, `/recharge`, `/send-sms`, `/sms-logs` | 30 s TTL | recharge online |
| Subscription | `/api/packages`, `/auth/subscription*`, `/subscription/gateway/*` | yes | — |
| Reports | `/api/reports` | request-scoped | — |
| Maintenance | `/api/tenant/maintenance-requests` | yes | yes |
| Announcements | `/api/property/announcements/` | yes | yes |
| Notifications | `/api/notifications`, `unread-count`, `mark-all-as-read`, `register-device` | read-status only | queued read-state |
| To-Let | `/api/to-let/*`, `/api/to-let/areas/`, `…/contact/` | yes (public, 1 h) | yes |
| Tenant portal | `/api/tenant-dashboard` | 5 min TTL | — |

---

## 12. Push Notifications (FCM)

- Registration: on login → `POST /api/notifications/register-device/` with FCM token;
  on logout → `unregister-device` (mirrors web `useSignOut`).
- Foreground: silent badge/feed update only (in-app feed is source of truth; no intrusive toast).
- Background/terminated: notification tap → deep link via `go_router` (payload `type` →
  route, e.g. `invoice`, `payment`, `announcement`, `utility_bill`).
- Token rotation: refresh on `onTokenRefresh`, re-register.
- Notification read state sync: `mark-as-read` queued in outbox (battery-friendly batch 60 s).

---

## 13. Deep Links

| Route | Opens |
|---|---|
| `/login`, `/register`, `/reset-password` | auth |
| `/dashboard`, `/properties/:id`, `/invoices/:id`, `/payments`, `/utility-bills`, `/wallet`, `/reports`, `/notifications` | owner |
| `/tenant`, `/tenant/invoices/:id`, `/tenant/utility-bills/:id` | tenant |
| `/to-let/:id` | public listing |

Unified links (`barimanage.com/app/...`) → `go_router`; unknown/unauthenticated targets redirect
to login with `redirectTo` param (post-auth return).

---

## 14. 10-Million-User Client Design

The client must behave well when the platform serves 10M users:

- **Bandwidth budget** ≤ 150 KB per screen load (p95). Enforced by: pagination (20/page),
  dashboard aggregates from cached endpoints, WebP media via R2, `If-None-Match`/ETag
  conditional GETs, no redundant refetches (staleTime ≥ 5 min).
- **Backpressure**: single-flight refresh; request coalescing for identical in-flight GETs
  (dashboard prefetch storms); max 2 concurrent background sync jobs; outbox global rate
  limiter (30 req/min) to avoid hammering the API during outage recovery.
- **Caching tiers**: L1 memory (Riverpod), L2 Drift, L3 HTTP cache (Dio `Cache-Control`).
  Stale-while-revalidate everywhere.
- **Startup**: cold start < 300 ms to first frame on mid-range Android (Profile mode);
  deferred initialization of analytics/push; lazy imports for charts/PDF.
- **Push fan-out**: unread-count badge is refreshed from `/api/notifications/unread-count/`
  (small payload) rather than full feed; push payload carries no PII.
- **Sync safety at scale**: outbox honors server `429`/`Retry-After`; idempotency keys prevent
  duplicate money ops when replaying after client crash; per-entity TTL prevents stale-cache
  stampede on cold-cache days (e.g., month-start invoice generation).
- **Observability without noise**: 1% sampling of debug traces; breadcrumbs only; no user PII
  in events.