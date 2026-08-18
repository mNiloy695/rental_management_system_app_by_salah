# Dashboard — Tenant Portal

Tenant landing: due amounts, property/agreement summary, recent invoices/announcements/maintenance.

## 1. Purpose & Role
- Tenant. Role-gated landing after login (`/tenant`). Aggregates from Redis-cached
  `/api/tenant-dashboard` (5 min server cache). Entry points to pay invoices, view property,
  submit utility proofs, and file maintenance requests.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant` | KPI cards (due, current-month due), property card, recent lists | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant (tenant gate)"] --> B["GET /api/tenant-dashboard (cached 5 min)"]
    B --> C["Render cached → background refresh"]
    B -->|"404"| D["Tenant profile not found → contact support"]
    C --> E["KPI: due_amount, current_month_due"]
    C --> F["Property + agreement card"]
    C --> G["Recent invoices → /tenant/invoices"]
    C --> H["Recent announcements → /tenant/notifications"]
    C --> I["Recent maintenance → /tenant/maintenance"]
    C --> J["CTA: Pay now → /tenant/invoices/:id"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | KPI skeletons | Drift cached dashboard |
| Error | retry card, keep stale if available | Failure mapper |
| Success | KPIs + cards + recent lists | — |
| Offline | stale data + banner | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/tenant-dashboard

- **200 — Success** (server-cached 5 min; `IsTenantOrOwner` permission):
```json
{
  "tenant": { "id": 2, "name": "Rahim Uddin", "phone": "+8801612345678", "email": "" },
  "landlord": { "name": "Sajid Karim", "phone": "+8801712345678", "email": "" },
  "property": { "id": 1, "name": "House 12, Flat 3A", "property_code": "P-001",
    "property_type": "flat", "floor": 3, "address": "" },
  "agreement": { "id": 9, "monthly_rent": "25000.00", "security_deposit": "50000.00",
    "due_date": 5, "start_date": "2026-01-01", "end_date": "2026-12-31" },
  "due_amount": "5000.00",
  "current_month_due": "5000.00",
  "recent_invoices": [ { "id": 41, "invoice_number": "INV-000041", "amount": "25000.00",
    "late_fee": "0.00", "status": "unpaid", "due_date": 5, "month_date": "2026-08-01" } ],
  "recent_announcements": [ { "id": 6, "title": "…", "message": "…", "created_at": "..." } ],
  "recent_maintenance_requests": [ { "id": 4, "title": "…", "description": "…", "status": "pending", "created_at": "..." } ]
}
```
- `property`/`agreement` are `null` when the tenant has **no active agreement** — UI shows onboarding/empty state.
- **404** → `{"detail": "Tenant profile not found."}` → support flow (no account linkage).
- **403** → envelope (owner role on tenant endpoint).
- **401** → refresh → retry → sign-out. **429/500/network** → standard; keep stale cache + banner.

## 6. Offline & Sync
- Drift dashboard cache 5 min TTL, invalidated by backend signals on invoice/payment/utility
  mutations; client prefetch worker refreshes every 15 min on Wi-Fi.

## 7. Push & Deep Links
- Pushes (invoice, announcement, utility_bill, maintenance) refresh cache on foreground.
- Deep links `/tenant/…` land here for role-mismatch redirects.

## 8. Edge Cases & Validation
- No active agreement → show "no property" state; invoice/utility actions disabled with hint.
- Amounts are decimal strings — format via BDT helper (bn numerals in Bengali locale).