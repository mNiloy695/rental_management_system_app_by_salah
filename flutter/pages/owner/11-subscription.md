# Subscription — Owner Portal

Package selection, checkout (offline bKash/manual or RupantorPay gateway), and status.

## 1. Purpose & Role
- Owner. 60-day free trial auto-assigned at registration; paid upgrades via manual approval
  (`/auth/subscription/request/`) or the RupantorPay gateway (`/auth/subscription/gateway/initiate/`).
- **Forced gate**: dashboard redirects here when `is_subscription_active` is false.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/subscription` | Current subscription + package cards (free_trial/monthly/yearly) | owner |
| `/dashboard/subscription/checkout` | Payment method: bKash/offline → WhatsApp/manual instructions | owner |
| `/dashboard/subscription/success` | Post-payment confirmation, pending approval state | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/subscription"] --> B["GET /api/auth/subscription/"]
    B --> C{"has_active_subscription?"}
    C -->|"yes"| D["Status card: package, start, end, renew"]
    C -->|"no"| E["Upgrade prompt → package grid"]
    E --> F["GET /api/auth/packages/ (active packages)"]
    E --> G["Pick package → checkout"]
    G --> H{"Payment path"}
    H -->|"offline / bKash manual"| I["POST /api/auth/subscription/request/\n{package, method, phone_number, transaction_id}"]
    I --> J["201 → waiting; success screen;\nstaff approves (push arrives later)"]
    H -->|"gateway (online)"| K["POST /api/auth/subscription/gateway/initiate/\n{package, idempotency_key}"]
    K --> L["Open payment_url (webview / browser)"]
    L --> M["Callback handled server-side;\nclient POST gateway/verify → success"]
    K -->|"duplicate idempotency"| N["200 → reuse existing payment_url"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | package skeletons | Drift → API |
| Error | retry card / inline checkout errors | Failure mapper |
| Success | status card + packages | — |
| Offline | cached package list; **checkout online-only** | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/auth/packages/

- **200** →
```json
[{ "id": 1, "name": "Free Trial", "package_type": "free_trial",
   "display_name": "Free Trial", "duration_label": "60 days",
   "price": "0.00", "currency": "BDT", "descriptions": "…", "is_active": true },
 { "id": 2, "name": "Monthly", "package_type": "monthly", "display_name": "Monthly Plan",
   "duration_label": "30 days", "price": "299.00", "currency": "BDT", "descriptions": "…", "is_active": true }]
```

### 5.2 GET /api/auth/subscription/

- **200 — Has subscription** →
```json
{ "subscription": { "id": 3, "package": {…PackageSerializer…}, "status": "active",
    "start_date": "2026-06-01", "end_date": "2026-07-31", "is_active": true,
    "started_at": "...", "expired_at": null, "renew_at": null, "created_at": "...", "updated_at": "..." },
  "has_active_subscription": true }
```
- **200 — No subscription** → `{"subscription": null, "has_active_subscription": false, "detail": "No active subscription was found for this account."}`
- Note: server runs `sync_expired_statuses` on this call — status may flip to expired.

### 5.3 POST /api/auth/subscription/request/ (manual/offline payment)

```http
POST /api/auth/subscription/request/
Authorization: Bearer <access>
{ "package": 2, "method": "bkash", "phone_number": "01712345678", "transaction_id": "8XK2F9", "notes": "" }
```
- `method`: `bkash` | `offline`. bKash requires `phone_number` + `transaction_id`.
- **201** → `{"message": "Subscription request submitted.", "request_id": 9, "idempotency_key": "manual-7-2-…", "status": "waiting"}`
- **400 — Missing package** → `{"error": "package is required."}`
- **400 — Bad method** → `{"error": "method must be either bkash or offline."}`
- **400 — Invalid package** → `{"error": "Invalid package."}`
- **400 — Missing bKash fields** → `{"error": "phone_number and transaction_id are required for online payment."}`
- **429/500/network** → standard; network → **no queue** (money); keep draft.

### 5.4 POST /api/auth/subscription/gateway/initiate/ (RupantorPay)

```http
POST /api/auth/subscription/gateway/initiate/
{ "package": 2, "idempotency_key": "<uuid>", "success_url": "…", "cancel_url": "…" }
```
- **201** → `{"payment_url": "https://checkout.rupantor…", "transaction": {"id": 5, "idempotency_key": "…"}}` → open in browser/webview.
- **200 — Duplicate key** → `{"message": "Duplicate request.", "payment_url": "<existing>", "transaction": {…}}` → reuse URL (idempotent — no double charge).
- **400** → `{"error": "package is required."}` / `{"error": "Invalid package."}` / `{"error": "A paid package is required."}`
- **502** → gateway unreachable → retry sheet.

### 5.5 POST /api/auth/subscription/gateway/verify/

```http
POST /api/auth/subscription/gateway/verify/
{ "transaction_id": "rp_…" }
```
(or `{ "idempotency_key": "…" }` — at least one required)
- **200** → `{"message": "Payment verified.", "subscription": {…SubscriptionSerializer…}}` (money settled server-side; double verify safe).
- **400** → `{"error": "transaction_id or idempotency_key is required for verification."}`
- **404/400** → payment not found/verification failed → poll again (up to 3) then "try again" with same idempotency key.

## 6. Offline & Sync
- Package list cached (TTL 1 h). Checkout/verify online-only; drafts kept locally.
- Manual request approval arrives via push `subscription` type → refresh status card.

## 7. Push & Deep Links
- Push `subscription` (approved/rejected) → refresh `/dashboard/subscription`.
- `success_url`/`cancel_url` map to `/dashboard/subscription/success` with status query param.

## 8. Edge Cases & Validation
- Price is server-authoritative — never send amount from client.
- Retry after gateway failure must reuse the same `idempotency_key`.
- Trial users hitting the gate mid-session: soft banner + redirect when expired server-side.