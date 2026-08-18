# Announcements — Owner Portal

Owner broadcasts to tenants, targeted by agreement status.

## 1. Purpose & Role
- Owner. Creates announcements with `target_audience`: `all` | `active` | `upcoming` | `expired`
  (based on tenant agreement status). Tenants receive in-app + FCM push.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/announcements` | List: audience filter | owner |
| `/dashboard/announcements/new` | Create: title, message, target audience | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/announcements"] --> B["GET /api/property/announcements (filters)"]
    B --> C["List: title, audience chip, created date"]
    A --> D["+ New announcement"]
    D --> E["Form: title, message, target_audience"]
    E --> F["POST /api/property/announcements (outbox)"]
    F -->|"2xx"| G["List refresh; FCM fan-out server-side"]
    F -->|"4xx"| H["Inline envelope errors"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "Create your first announcement" CTA | — |
| Error | retry card | Failure mapper |
| Success | list + create | — |
| Offline | cached list; create queued to outbox | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/property/announcements/?page=1&target_audience=

- **200 — Success** (`AnnouncementSerializer`):
```json
{
  "count": 1, "next": null, "previous": null,
  "results": [{
    "id": 6, "owner": 7, "owner_name": "Sajid Karim",
    "title": "Building maintenance this Sunday",
    "message": "Water supply will be off 10am–2pm.",
    "target_audience": "all", "created_at": "...", "updated_at": "..."
  }]
}
```
- `target_audience` choices: `all` | `active` | `upcoming` | `expired`.

### 5.2 POST /api/property/announcements/ (create)

```http
POST /api/property/announcements/
Authorization: Bearer <access>
{ "title": "Building maintenance this Sunday",
  "message": "Water supply will be off 10am–2pm.", "target_audience": "all" }
```
- **201** → created object.
- **400** → envelope (`title`, `message` required; `target_audience` must be a valid choice).
- **401/403** → envelope (owner-only).
- Network → outbox queue (idempotency key; non-money).

### 5.3 GET /api/property/announcements/{id}/

- **200** → single object; **404** → envelope → stale fallback.

## 6. Offline & Sync
- List cached 5 min. Create queued; push fan-out happens server-side on sync (tenants still get
  notified even if creator was offline).

## 7. Push & Deep Links
- Push `announcement` type → opens announcement detail / list.
- `/dashboard/announcements` deep link.

## 8. Edge Cases & Validation
- Audience targeting is server-side (agreement status at send time) — client shows only the chosen label.
- No edit/delete endpoints exposed for announcements — treat as create-once records.