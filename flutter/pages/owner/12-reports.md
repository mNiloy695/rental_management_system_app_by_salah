# Reports — Owner Portal

Financial reporting: collections, dues, occupancy, and chart buckets.

## 1. Purpose & Role
- Owner (and tenant per `IsTenantOrOwner` — but UI is owner-oriented). Filterable by
  `date_range` (`all` | `this-month` | `last-month` | `this-year`) and optional
  `property_id` / `tenant_id`. Computed server-side.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/reports` | Filters + KPI cards + charts (weekly/monthly buckets) | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/reports"] --> B["Default: date_range=this-month"]
    B --> C["GET /api/reports?date_range=&property_id=&tenant_id="]
    C -->|"2xx"| D["Render KPIs + collection trend chart"]
    C -->|"400 invalid range"| E["Inline filter error → reset to valid"]
    C -->|"fail"| F["Retry card (no cache — request-scoped)"]
    D --> G["Change filter → refetch (debounced 300ms)"]
    D --> H["Tap chart bucket → drill into invoice list\n(month filter)"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeleton charts | — |
| Empty | "No data for this range" | — |
| Error | retry card | Failure mapper |
| Success | KPIs + charts | API (request-scoped) |
| Offline | offline state; **no stale fallback** (reports are time-boxed) | — |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/reports?date_range=this-month&property_id=&tenant_id=

- **200 — Success** (server-computed aggregates; exact keys per backend — render defensively):
```json
{
  "date_range": "this-month",
  "summary": {
    "total_collection": "125000.00",
    "due_money": "15000.00",
    "occupancy_rate": 66.67,
    "collection_rate": 89.3
  },
  "collections": [ { "bucket": "2026-08-03", "amount": "25000.00" } ],
  "dues": [ { "bucket": "2026-08-10", "amount": "5000.00" } ],
  "overdue_invoices": [ { "id": 41, "invoice_number": "INV-000041", "amount": "25000.00",
    "tenant_name": "Rahim Uddin", "property_name": "House 12, Flat 3A", "due_date": 5,
    "remaining_balance": "25000.00" } ]
}
```
- **400 — Invalid range** →
```json
{ "success": false, "message": "Validation failed",
  "errors": { "date_range": "Invalid date_range. Must be one of all, this-month, last-month, this-year." } }
```
- **401** → envelope → refresh flow. **403** → envelope.
- **429/500/network** → standard; no auto-retry storm (user-triggered refetch only).

## 6. Offline & Sync
- No caching (time-boxed server computation). Requests never auto-retried on background.
- Chart data never stored in Drift.

## 7. Push & Deep Links
- `/dashboard/reports` deep link. No inbound push.

## 8. Edge Cases & Validation
- Month boundary rollover: `date_range=this-month` recomputed on each fetch (never cache).
- Large result sets: server returns bounded aggregates; client renders lazily with `fl_chart`.