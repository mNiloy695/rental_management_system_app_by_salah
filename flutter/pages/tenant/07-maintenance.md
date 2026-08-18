# Maintenance — Tenant Portal

Tenant-created maintenance requests with status tracking.

## 1. Purpose & Role
- Tenant. Creates requests (`status=pending` — enforced), edits title/description, tracks
  status (`pending | in_progress | resolved | cancelled`). Requires an **active agreement**
  (server-enforced). Owner updates status (see Owner Maintenance doc).

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant/maintenance` | List: status filter, own requests | tenant |
| `/tenant/maintenance/:id` | Detail: request + status timeline | tenant |
| `/tenant/maintenance/new` | Create: title, description | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant/maintenance"] --> B["GET /api/tenant/maintenance-requests (tenant-scoped)"]
    B --> C["List: title, property_name, status chip"]
    C --> D["+ New request"]
    D --> E{"Active agreement?"}
    E -->|"no"| F["Blocked: 'requires active lease' (server also enforces)"]
    E -->|"yes"| G["Form: title, description"]
    G --> H["POST /api/tenant/maintenance-requests (outbox)"]
    H -->|"201"| I["List refresh; owner notified (FCM)"]
    H -->|"400"| J["Envelope errors inline"]
    C --> K["Detail: edit title/description (PATCH)"]
    K --> L["Status read-only for tenant (server strips status)"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "No maintenance requests" | — |
| Error | retry card | Failure mapper |
| Success | list/detail + create | — |
| Offline | cached list; create/update queued to outbox | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/tenant/maintenance-requests/?page=1&status=

- **200 — Success** (`MaintenanceRequestSerializer` — shape in Owner Maintenance doc §5.1:
  `id`, `tenant`, `tenant_name`, `property`, `property_name`, `title`, `description`,
  `status`, `created_at`, `updated_at`).

### 5.2 POST /api/tenant/maintenance-requests/ (tenant)

```http
POST /api/tenant/maintenance-requests/
Content-Type: application/json
Authorization: Bearer <access>
{ "title": "Leaking bathroom tap", "description": "…" }
```
- **201** → created object (`status: "pending"`, `tenant`/`property` auto-attached from active agreement).
- **400 — No active agreement** → envelope `non_field_errors = "You must have an active lease/agreement to file a maintenance request."`
- **400 — No tenant profile** → envelope `non_field_errors = "Tenant profile not found."`
- **400 — Missing fields** → envelope (`title`/`description` required).
- Network → outbox queue (non-money).

### 5.3 PATCH /api/tenant/maintenance-requests/{id}/ (title/description only)

- **200** → updated object; tenant-provided `status` is **silently stripped** server-side.
- **404** → envelope → stale fallback.

### 5.4 DELETE /api/tenant/maintenance-requests/{id}/

- **204** → empty (request owner).

## 6. Offline & Sync
- List cached 5 min; create/edit queued; owner status changes arrive via sync + push.

## 7. Push & Deep Links
- Push `maintenance` (status changed) → refresh list + badge.
- `/tenant/maintenance/:id` deep link.

## 8. Edge Cases & Validation
- No active agreement → create blocked with explanation.
- Status chip colors: pending (amber), in_progress (blue), resolved (green), cancelled (gray).