# Maintenance — Owner Portal

Owner view/tracking of tenant maintenance requests.

## 1. Purpose & Role
- Owner. Tenants create requests (`status=pending` only); owner tracks status
  (`pending | in_progress | resolved | cancelled`), optional property/tenant filter.
  Backend: tenants may only update title/description; owners may update status.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/maintenance` | List: status filter, search | owner |
| `/dashboard/maintenance/:id` | Detail: request info + status actions | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/maintenance"] --> B["GET /api/tenant/maintenance-requests (filters)"]
    B --> C["List: title, tenant, property, status chip"]
    C --> D["Detail: /api/tenant/maintenance-requests/{id}/"]
    D --> E{"Status transition"}
    E -->|"owner"| F["PATCH → {status: in_progress | resolved | cancelled}"]
    E -->|"read-only"| G["View timeline (created/updated)"]
    F -->|"2xx"| H["List updates; tenant notified (FCM)"]
    F -->|"4xx"| I["Envelope errors inline"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "No maintenance requests" | — |
| Error | retry card | Failure mapper |
| Success | list/detail | — |
| Offline | cached list; status changes queued to outbox | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/tenant/maintenance-requests/?page=1&status=&search=

- **200 — Success** (`MaintenanceRequestSerializer`):
```json
{
  "count": 2, "next": null, "previous": null,
  "results": [{
    "id": 4, "tenant": 2, "tenant_name": "Rahim Uddin",
    "property": 1, "property_name": "House 12, Flat 3A",
    "title": "Leaking bathroom tap", "description": "…",
    "status": "pending", "created_at": "...", "updated_at": "..."
  }]
}
```
- `status` choices: `pending` | `in_progress` | `resolved` | `cancelled`.

### 5.2 POST /api/tenant/maintenance-requests/ (owner-created, optional)

```http
POST /api/tenant/maintenance-requests/
{ "tenant": 2, "property": 1, "title": "…", "description": "…" }
```
- **201** → created object (`status: "pending"`).
- **400 — Missing tenant/property (owner)** → `{"non_field_errors": ["Both tenant and property must be specified."]}` (envelope).
- **400 — Not your property** → `{"non_field_errors": ["You do not own this property."]}`
- **400 — Tenant not yours** → `{"non_field_errors": ["This tenant is not registered under your account."]}`

### 5.3 PATCH /api/tenant/maintenance-requests/{id}/ (owner: status transition)

- **200** → updated object.
- **400** → envelope (tenant-role updates silently strip `status`; owner updates validated).
- **404** → envelope → stale fallback.

### 5.4 DELETE /api/tenant/maintenance-requests/{id}/

- **204** → empty (owner or request's tenant).

## 6. Offline & Sync
- List cached 5 min; status PATCH queued in outbox (non-money). Conflict → adopt server state.

## 7. Push & Deep Links
- Push `maintenance` (tenant created request) → refresh list + badge.
- `/dashboard/maintenance/:id` deep link.

## 8. Edge Cases & Validation
- Tenant role cannot change status (server strips it) — owner UI only shows status actions.
- Requests without property show `property_name: ""` — render "—" gracefully.