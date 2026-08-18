# Login — Public

Phone + password sign-in for owners and tenants against the Django JWT API.

## 1. Purpose & Role
- Public (both roles). Phone (E.164, BD) + password → JWT pair (access 3 min, refresh 7 days).
- On success the app routes by `role`: `property_owner` → owner dashboard, `tenant` → tenant portal.
- Failed attempts are throttled server-side (10/min per phone/IP) — the app surfaces the
  remaining-cooldown message and disables submit during cooldown.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/login` | Login form (phone, password, show/hide, submit) | public |
| `/login?redirectTo=/dashboard/properties` | Login with post-auth return target | public |

## 3. Screen Flow

```mermaid
flowchart TD
    A["App start"] --> B{AuthController bootstrap}
    B -->|"valid session"| C["Redirect by role\nowner→/dashboard, tenant→/tenant"]
    B -->|"no/expired session"| D["/login"]
    D --> E["Enter phone + password"]
    E --> F["Submit (client validates E.164 + length)"]
    F --> G{"POST /api/auth/login/"}
    G -->|"2xx + tokens"| H["Store tokens\naccess→memory, refresh→secure storage"]
    H --> I["Register FCM device token"]
    I --> J["Route by role"]
    G -->|"400/403"| K["Show backend message\n(throttle/credentials)"]
    G -->|"network fail"| L["Offline error + retry"]
    J --> M["Dashboard"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | submit spinner, fields disabled | — |
| Error | inline error banner (credentials, locked, throttle cooldown) | API envelope `message` |
| Success | route by role; toast `logged_in` | JWT from API |
| Offline | full-screen offline state with retry (login requires network) | — |

## 5. API Contract — Request & Response (all cases)

### 5.1 POST /api/auth/login/ (public — no envelope on errors)

```http
POST /api/auth/login/
Content-Type: application/json
{ "phone": "01612345678", "password": "Secret123", "country_code": "BD" }
```

**200 — Success**
```json
{
  "message": "Logged in successfully.",
  "user": {
    "id": 7, "full_name": "Sajid Karim", "phone": "+8801612345678",
    "role": "property_owner", "is_subscription_active": true
  },
  "tokens": { "refresh": "eyJ...", "access": "eyJ..." }
}
```
- `role`: `property_owner` | `tenant` → route owner/tenant portal.
- `is_subscription_active`: false → owner forced to `/dashboard/subscription`.
- Tenant login `phone` may be the auto-generated login phone (not E.164) — exact-match first, then E.164 normalization fallback.

**400 — Invalid credentials** (raw errors, no envelope)
```json
{ "detail": ["Phone number or password is incorrect."] }
```
**400 — Disabled account**
```json
{ "detail": ["This account is disabled."] }
```
**400 — Malformed body** `{"phone": ["This field is required."], ...}`
**429 — Throttled** (10/min per phone/IP scope)
```json
{ "detail": "Request was throttled. Expected available in 42 seconds." }
```
**Network failure** → `OfflineFailure` → offline screen (login requires connectivity).

### 5.2 POST /api/auth/token/refresh/

```http
POST /api/auth/token/refresh/
Content-Type: application/json
{ "refresh": "<rotating refresh token>" }
```
- **200** → `{"access": "eyJ..."}` (blacklist rotation; old refresh invalidated).
- **401** → `{"detail": "Token is invalid or expired", "code": "token_not_valid"}` → full sign-out to `/login`.

### 5.3 POST /api/auth/logout/ (public, takes refresh token)

- **200** → `{"message": "Logged out successfully."}`
- **400** → `{"refresh": "Please provide the refresh token."}` | `{"refresh": "This refresh token is invalid or has expired."}`

### 5.4 POST /api/notifications/register-device/ (after login)

- **201** → `{"id": 3, "token": "...", "device_type": "android", "created_at": "...", "updated_at": "..."}`
- **400** → envelope `{"success": false, "message": "Validation failed", "errors": {"token": "This field is required."}}` — non-blocking (log + continue).

## 6. Offline & Sync
- Login is **online-only** (no credential cache). No offline behavior beyond retry UI.

## 7. Push & Deep Links
- `/login?redirectTo=...` — post-login return (deep link while unauthenticated).
- FCM: token registration happens here so all later pushes are bound to this device.

## 8. Edge Cases & Validation
- Phone normalized to E.164 (`+8801XXXXXXXXX`); BN digit input accepted and converted.
- Password max attempts → server throttle message shown verbatim.
- Biometric lock enabled → login success additionally stores lock permission.
- Already-authenticated user visiting `/login` → immediate role redirect (never flash login).