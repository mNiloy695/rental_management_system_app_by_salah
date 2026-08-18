# Agreement — Tenant Portal

Read-only lease agreement details for the tenant's active lease.

## 1. Purpose & Role
- Tenant. Views monthly rent, security deposit, due date, and date range. Backend exposes the
  agreement only via tenant-scoped querysets (`IsTenantOwner`-style permission).

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant/agreement` | Agreement card: rent, deposit, due date, start/end, status | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant/agreement"] --> B["GET /api/agreements/{id}/ (tenant-scoped)"]
    B -->|"2xx"| C["Render agreement summary"]
    B -->|"404"| D["No agreement → empty state"]
    B -->|"fail"| E["Stale cache + retry"]
    C --> F["CTA: View invoices → /tenant/invoices"]
    C --> G["Due date countdown chip"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeleton card | Drift → API |
| Empty | "No agreement found" | — |
| Error | retry card | Failure mapper |
| Success | agreement details | — |
| Offline | cached agreement + banner | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/agreements/{id}/

- **200 — Success** (`AgreementSerializer`, tenant-scoped):
```json
{
  "id": 9, "rent_property": 1, "tenant": 2,
  "monthly_rent": "25000.00", "security_deposit": "50000.00", "due_date": 5,
  "start_date": "2026-01-01", "end_date": "2026-12-31", "signed_date": "2026-01-01",
  "status": "active", "created_at": "...", "updated_at": "...",
  "property_details": { "id": 1, "name": "House 12, Flat 3A", "property_code": "P-001",
    "property_type": "flat", "property_status": "rented", "floor": 3 },
  "tenant_details": { "id": 2, "name": "Rahim Uddin", "phone": "+8801612345678", "photo": null }
}
```
- **403** → envelope (another tenant's agreement) → redirect.
- **404** → envelope → empty state.

## 6. Offline & Sync
- Agreement cached 5 min (via dashboard payload); read-only — no writes.

## 7. Push & Deep Links
- `/tenant/agreement` deep link. No inbound push.

## 8. Edge Cases & Validation
- `status` may be `expired`/`upcoming` — chip + "contact owner" hint.
- `end_date` null = open-ended (render "Ongoing" in bn/en).