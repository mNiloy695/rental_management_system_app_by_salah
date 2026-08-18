# Property — Tenant Portal

Read-only view of the tenant's rented property (from the active agreement).

## 1. Purpose & Role
- Tenant. Shows property details scoped to the tenant's active agreement. Backend scopes the
  property payload to the tenant's own units (role-aware serializer).

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant/property` | Property card: name, code, type, floor, address, status | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant/property"] --> B["GET /api/property/{id}/ (tenant-scoped)"]
    B -->|"2xx"| C["Render property info + status chip"]
    B -->|"404 / empty"| D["'No property' empty state"]
    B -->|"fail"| E["Stale cache + retry card"]
    C --> F["Tap agreement link → /tenant/agreement"]
    C --> G["Tap invoices → /tenant/invoices"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeleton card | Drift → API |
| Empty | "No active property" state | — |
| Error | retry card | Failure mapper |
| Success | property info | — |
| Offline | cached property + banner | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/property/{id}/

- **200 — Success** (`PropertyReadSerializer`, tenant-scoped `active_tenants`):
```json
{
  "id": 1, "name": "House 12, Flat 3A", "property_code": "P-001",
  "property_type": "flat", "property_status": "rented", "floor": 3,
  "is_active": true, "owner": "Sajid Karim",
  "active_tenants": [{ "tenant_id": 2, "name": "Rahim Uddin", "phone": "+8801612345678",
    "agreement_id": 9, "start_date": "2026-01-01", "end_date": null,
    "monthly_rent": "25000.00", "invoice_status": "unpaid" }],
  "total_tenants": 1, "total_active_tenants": 1, "total_upcoming_tenants": 0,
  "total_expired_tenants": 0, "upcoming_tenants": [], "recent_tenants": [],
  "recent_invoices": [], "created_at": "...", "updated_at": "..."
}
```
- Tenant role sees **only their own unit(s)** in `active_tenants` (server scopes by `request.user`).
- **403 — Cross-tenant access** → envelope `errors.detail` → redirect to `/tenant`.
- **404** → envelope → stale fallback / empty state.

## 6. Offline & Sync
- Property cached 5 min (part of dashboard payload too); no writes on tenant side.

## 7. Push & Deep Links
- `/tenant/property` deep link. No inbound push.

## 8. Edge Cases & Validation
- Tenant with multiple units sees only units tied to their account.
- `invoice_status` per unit: `none` | `paid` | `overdue` | `unpaid` — badge styling.