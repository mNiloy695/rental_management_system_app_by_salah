# Notifications — Owner Portal

In-app notification feed with per-recipient read state, FCM device binding, unread badge.

## 1. Purpose & Role
- Owner + tenant (shared endpoints; `Recipient` scoped by user + role). In-app feed mirrors
  push payloads; per-recipient soft-delete and read state; unread-count badge on topbar.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/notifications` | Feed: unread-first, mark read/unread, mark-all | owner (+ tenant variant) |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/notifications"] --> B["GET /api/notifications (paginated)"]
    B --> C["Feed list: title, message, type icon, read chip"]
    C --> D["Badge: GET /api/notifications/unread-count/"]
    D --> E["Tap item → mark read (PATCH) + deep-link payload"]
    E --> F{"payload.type"}
    F -->|"invoice / payment / announcement / utility_bill / maintenance / wallet / subscription"| G["Navigate to feature page"]
    A --> H["Mark all read → POST /api/notifications/mark-all-as-read/"]
    A --> I["Swipe delete → DELETE /api/notifications/{id}/ (soft)"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeleton feed | Drift read-state → API |
| Empty | "You're all caught up" | — |
| Error | retry card | Failure mapper |
| Success | feed + badge | — |
| Offline | cached feed; read-state PATCH queued (batch 60 s) | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/notifications/?page=1

- **200 — Success** (`NotificationSerializer`):
```json
{
  "count": 8, "next": null, "previous": null,
  "results": [{
    "id": 22, "title": "Invoice INV-000041 generated",
    "message": "Rahim Uddin — August rent invoice created.",
    "notification_type": "invoice", "is_read": false,
    "payload": { "type": "invoice", "invoice_id": 41 },
    "created_at": "...", "updated_at": "..."
  }]
}
```
- `notification_type` values seen in practice: `invoice` | `payment` | `utility_bill` |
  `announcement` | `maintenance` | `wallet` | `subscription` (render icon per type).

### 5.2 GET /api/notifications/unread-count/

- **200** → `{"count": 3}` (0 if no recipient profile).

### 5.3 POST /api/notifications/mark-all-as-read/ & mark-all-as-unread/

- **200** → `{"message": "All notifications marked as read.", "count": 3}`
- **404** → `{"message": "Recipient profile not found."}` (non-fatal).

### 5.4 PATCH /api/notifications/{id}/ (mark read) & mark-one-as-unread/

- **200** → updated notification (`is_read: true`).
- **404** → envelope → adopt server state.

### 5.5 DELETE /api/notifications/{id}/ (soft delete)

- **204** → empty (per-recipient `is_deleted=true`).

### 5.6 POST /api/notifications/register-device/ & DELETE unregister-device/

- **201** → `DeviceTokenSerializer` (`{id, token, device_type, created_at, updated_at}`).
- **204** on unregister. **400** → envelope `errors.token` (non-blocking).

## 6. Offline & Sync
- Feed cached 5 min; read-state PATCH/DELETE batched to outbox every 60 s (battery-friendly).
- Unread badge derived locally from cached read-state; corrected on sync.

## 7. Push & Deep Links
- Every push type deep-links here or to the payload target; foreground pushes only update badge.
- Token registration on login / unregister on logout (mirrors web `useSignOut`).

## 8. Edge Cases & Validation
- Badge desync: reconcile `unread-count` on app foreground + after push receipt.
- Deleted items excluded from feed (server filters `is_deleted=false`).
- Payload may be null → fall back to feed, not crash.