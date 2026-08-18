# Page Doc Template — Conventions

Every page doc in `pages/` follows this template. Keep each doc between 80–150 lines.

---

## Template

```markdown
# <Feature> — <Role> Portal

One-line description of the feature in the BariManage domain.

## 1. Purpose & Role
- Who uses it (owner / tenant / public), what problem it solves, key business rules.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/path` | List/detail/form | owner / tenant / public |

## 3. Screen Flow
```mermaid
flowchart TD
    A["entry"] --> B{decision}
    B -->|yes| C["action"]
```
One diagram covering list → detail → create → edit sub-flows (per-feature doc, not per route).

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeleton / shimmer | Drift (if cached) → API |
| Empty | CTA empty state | — |
| Error | retry + message | Failure mapper |
| Success | content | — |
| Offline | stale data + banner | Drift |

## 5. API Contract — Request & Response (all cases)

Per endpoint: request body/params, then **every response case** the client must handle.

```http
POST /api/example/
Content-Type: application/json
Authorization: Bearer <access>
{ "field": "value" }
```

**200 — Success** (shape the client parses)
```json
{ "success": true, "data": {} }
```

**Response cases (all endpoints)** — the app maps these uniformly via `FailureMapper`:

| Code | Body shape | Client handling |
|---|---|---|
| 200/201/202/204 | success payload (above) | parse → state success |
| 400 | `{"success": false, "message": "Validation failed", "errors": {"field": "msg", ...}}` (field keys also flattened at top level) | inline field errors + toast `message` |
| 401 | same envelope, `errors.detail` = "Given token not valid for any token type" | single-flight refresh → retry once → sign-out |
| 403 | same envelope, `errors.detail` = permission message | role gate / forbidden screen |
| 404 | same envelope, `errors.detail` = "Not found." | stale-cache fallback or empty state |
| 429 | same envelope (throttled) | cooldown timer, disable submit |
| 500/502/503 | same envelope or HTML | generic error + retry (no auto-retry for writes) |
| network failure | no HTTP response | `OfflineFailure` → offline banner / stale data |

Endpoints that **do not** use the envelope (raw DRF/SimpleJWT/plain views) are called out inline
per doc — e.g. `LoginView` returns `serializer.errors` and OTP endpoints return
`{"success": false, "message": ...}` directly.

```markdown
## 6. Offline & Sync

## 6. Offline & Sync
- Cache TTL, outbox rules, online-only actions, conflict policy.

## 7. Push & Deep Links
- Incoming push types handled, deep link targets.

## 8. Edge Cases & Validation
- Field rules (mirror backend), N+1 guards, money/immutability rules, role gates.
```

## Conventions (global)

1. **API base**: `https://api.barimanage.com/api` — production. Dev uses staging via flavor.
2. **Auth**: JWT access 3 min / refresh 7 days rotating; all `/api/*` except
   `/api/packages/`, `/api/to-let/`, `/api/otp/send/` (register) require `Authorization`.
3. **Error envelope**: `{ success: false, message, errors }` (Django exceptions wrapper);
   DRF validation → `errors.field` arrays.
4. **Pagination**: `?page=N&page_size=20&search=...` → `{ count, next, previous, results }`.
5. **Money**: BDT as string from API; format via `intl` (bn numerals in Bengali locale);
   payments require online status.
6. **Idempotency**: all POST/PATCH/DELETE carry `idempotency_key` (UUID) — outbox replay safe.
7. **State naming**: `loading / empty / error / success / offline` in all State Matrices.
8. **Roles**: owner = `property_owner`; tenant = `tenant`; cross-portal access redirects
   (owner hitting `/tenant` → redirected to `/dashboard` and vice versa).
9. **Media**: upload via `POST /auth/presigned-upload-url/` then direct R2 PUT; display via
   presigned GET (backend returns URLs).
10. **Notifications**: in-app feed + FCM; read state via `POST /api/notifications/<id>/mark-as-read/`.

When in doubt, the Django backend (`rental_management_system/`) is the source of truth for
contracts.