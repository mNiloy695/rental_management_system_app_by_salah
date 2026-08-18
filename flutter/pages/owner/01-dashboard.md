# Dashboard — Owner Portal

Financial overview: collection, dues, occupancy, alerts, and workspace insights.

## 1. Purpose & Role
- Owner (`property_owner`). Landing screen after login. Aggregates KPIs from the Redis-cached
  `/api/owner-dashboard` endpoint (server caches 5 min — client caches too).
- Drives alerts: pending maintenance, pending utility-bill submissions, subscription status.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard` | KPI cards, alert cards, recent invoices/notifications, hero banner | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard (owner gate)"] --> B{"Subscription active?"}
    B -->|"no"| C["Redirect → /dashboard/subscription\n(forced onboarding)"]
    B -->|"yes"| D["Load cached dashboard → render instantly"]
    D --> E["Background refresh GET /api/owner-dashboard"]
    E -->|"2xx"| F["Update KPIs (collection, due, occupancy,\nvacant, rates)"]
    E -->|"fail"| G["Stale data + 'last synced' banner"]
    D --> H["Alert cards (maintenance, utility submissions)"]
    D --> I["Tap KPI → filtered list page"]
    I --> J["/dashboard/invoices?status=unpaid | /dashboard/tenants | ..."]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeleton KPI cards | Drift cached dashboard |
| Empty | empty-state CTA (create first property) | — |
| Error | retry card, keep stale if available | Failure mapper |
| Success | KPI grid + insights | API / cache |
| Offline | stale KPIs + offline banner; taps still navigate to cached lists | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/owner-dashboard?year=2026&month=8

```http
GET /api/owner-dashboard
Authorization: Bearer <access>
```
- **200 — Success** (Redis-cached 5 min server-side; shape from `PropertyOwnerDashboardSerializer`):
```json
{
  "user": { "id": 7, "full_name": "Sajid Karim", "phone": "+8801612345678", "role": "property_owner" },
  "total_flat": 3,
  "total_collection": "125000.00",
  "due_money": "15000.00",
  "current_month_due": "5000.00",
  "fully_paid_count": 2,
  "unpaid_count": 1,
  "utility_bills_waiting_approval": 3,
  "active_agreement_tenants": 2,
  "total_rented": 2,
  "total_maintenance": 1,
  "recent_invoices": [ { "id": 41, "invoice_number": "INV-000041", "amount": "25000.00", "status": "unpaid", "month_date": "2026-08-01" } ]
}
```
- **401** → envelope `errors.detail = "Given token not valid for any token type"` → refresh flow.
- **403** (tenant role hitting owner endpoint) → envelope `errors.detail = "You do not have permission to perform this action."` → redirect to tenant portal.
- **429/500/network** → standard envelope / `OfflineFailure` → keep stale cache + "last synced" banner.

## 6. Offline & Sync
- Drift dashboard table with 5 min TTL, invalidated by signals on the backend (invoice/payment/
  property changes); client also invalidates locally after mutations.
- Prefetch worker refreshes dashboard every 15 min on Wi-Fi.

## 7. Push & Deep Links
- Incoming pushes (invoice generated, payment received, utility submission, announcement)
  refresh the dashboard cache on app foreground.
- Deep links `/dashboard/...` land here for role-mismatch redirects.

## 8. Edge Cases & Validation
- Month-start invoice spike: dashboard refresh jittered ±10% to avoid stampede.
- Subscription expiry mid-session → alert card + soft gate (non-blocking banner, unlike forced gate).