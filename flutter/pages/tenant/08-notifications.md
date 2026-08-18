# Notifications — Tenant Portal

Tenant in-app notification feed (shared endpoints, role-scoped recipients), unread badge.

## 1. Purpose & Role
- Tenant. Same shared notification API as owner (recipients keyed by user+role). Receives
  announcements, invoice generation, payment records, utility-bill review outcomes,
  maintenance status changes. Read state + soft delete per recipient.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant/notifications` | Feed + badge; same interactions as owner feed | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant/notifications"] --> B["GET /api/notifications (tenant role)"]
    B --> C["Feed: title, message, type icon, read chip"]
    C --> D["Badge: GET /api/notifications/unread-count/"]
    C --> E["Tap → mark read + deep-link payload"]
    E -->|"invoice"| F["/tenant/invoices/:id"]
    E -->|"utility_bill"| G["/tenant/utility-bills/:id"]
    E -->|"maintenance"| H["/tenant/maintenance/:id"]
    E -->|"announcement / payment / other"| I["Open detail / list"]
    C --> J["Mark all read / swipe delete (soft)"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeleton feed | Drift read-state → API |
| Empty | "You're all caught up" | — |
| Error | retry card | Failure mapper |
| Success | feed + badge | — |
| Offline | cached feed; read-state queued (batch 60 s) | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/notifications/?page=1

- **200 — Success** — identical shape to Owner Notifications doc §5.1
  (`id`, `title`, `message`, `notification_type`, `is_read`, `payload`, `created_at`,
  `updated_at`), scoped to the tenant's recipient/role.

### 5.2 GET /api/notifications/unread-count/ — **200** → `{"count": 2}`

### 5.3 POST /api/notifications/mark-all-as-read/ & mark-all-as-unread/

- **200** → `{"message": "…", "count": n}`; **404** → `{"message": "Recipient profile not found."}` (non-fatal).

### 5.4 PATCH /api/notifications/{id}/ (mark read) & mark-one-as-unread/ & DELETE {id}/

- **PATCH 200** → notification with `is_read: true`; **DELETE 204** → soft deleted.
- **404** → envelope → adopt server state.

### 5.5 POST /api/notifications/register-device/ & DELETE unregister-device/

- Same as owner doc §5.6 (`DeviceTokenSerializer`; 204 on unregister; 400 non-blocking).

## 6. Offline & Sync
- Feed cached 5 min; read-state writes batched (60 s) in outbox; badge reconciled on foreground.

## 7. Push & Deep Links
- Transactional pushes (invoice/utility_bill/maintenance/announcement) → targeted routes above.
- Foreground pushes only refresh badge — no intrusive toast.

## 8. Edge Cases & Validation
- Role switch (owner↔tenant) shows different recipient sets — feed is per-session role.
- Payload `null` → open feed, never crash.