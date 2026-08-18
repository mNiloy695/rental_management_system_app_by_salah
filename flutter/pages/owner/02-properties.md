# Properties — Owner Portal

Registry of the owner's rental units (flat/room/land/office/shop) with status and floor views.

## 1. Purpose & Role
- Owner. CRUD of properties; statuses `active / maintenance / rented`; unique
  `property_code` per owner; auto-synced to `rented` when an agreement activates.
- Three views: grid, table, and **building floor view**.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/properties` | List: grid/table/floor toggle, filters (status, floor), search, stats | owner |
| `/dashboard/properties/new` | Create form | owner |
| `/dashboard/properties/:id` | Detail: info + agreements/invoices summary + actions | owner |
| `/dashboard/properties/:id/edit` | Edit form | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/properties"] --> B{DB cached?}
    B -->|"yes"| C["Render list instantly (grid/table/floor)"]
    B -->|"no"| D["Loading skeleton → GET /api/property/"]
    C --> E["Filters: status, floor | search | sort"]
    E --> F["Paginated fetch ?page=&search=&status=&floor="]
    C --> G["Tap property"]
    G --> H["/dashboard/properties/:id\n(detail + invoices summary)"]
    H --> I["Edit / deactivate"]
    A --> J["+ New property"]
    J --> K["POST /api/property/ (outbox)"]
    K --> L["Back to list, optimistic insert"]
    C --> M["Building floor view: floors grouped, units colored by status"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | card skeletons | Drift → API |
| Empty | "Add your first property" CTA | — |
| Error | retry card | Failure mapper |
| Success | view switcher + data | — |
| Offline | cached list + banner; create queued to outbox | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/property/?page=1&page_size=20&search=&status=&floor=

- **200 — Success** (DRF pagination; role-scoped queryset):
```json
{
  "count": 3, "next": null, "previous": null,
  "results": [
    {
      "id": 1, "name": "House 12, Flat 3A", "property_code": "P-001",
      "property_type": "flat", "property_status": "rented", "floor": 3,
      "is_active": true, "owner": "Sajid Karim",
      "total_tenants": 1, "total_active_tenants": 1,
      "total_upcoming_tenants": 0, "total_expired_tenants": 0,
      "active_tenants": [{ "tenant_id": 2, "name": "Rahim", "phone": "+88016...",
        "agreement_id": 9, "start_date": "2026-01-01", "end_date": null,
        "monthly_rent": "25000.00", "invoice_status": "unpaid" }],
      "upcoming_tenants": [], "recent_tenants": [], "recent_invoices": [],
      "created_at": "...", "updated_at": "..."
    }
  ]
}
```
- `property_type` choices: `flat` | `room` | `land` | `office` | `shop`; `property_status`: `active` | `maintainance` | `rented`.
- `invoice_status` per active tenant: `none` | `paid` | `overdue` | `unpaid` (drives badges).

### 5.2 POST /api/property/ (create)

```http
POST /api/property/
Content-Type: application/json
Authorization: Bearer <access>
{ "name": "House 12, Flat 3A", "property_code": "P-001", "property_type": "flat", "floor": 3 }
```
- **201** → full `PropertyReadSerializer` object (same shape as 5.1 result).
- **400 — Duplicate code** → envelope `errors.property_code = "A property with this code already exists."`
- **400 — Missing/invalid fields** → envelope per-field.
- **401** → refresh → retry → sign-out. **Network failure** → queued in outbox (`idempotency_key`).

### 5.3 GET/PATCH/DELETE /api/property/{id}/

- **GET 200** → same serializer shape (heavier: tenants/invoices summaries included).
- **PATCH 200** → updated object; **400** → envelope field errors.
- **DELETE 204** — empty body; **400/409** → envelope `errors.detail = "..."` (e.g. PROTECT from `Agreements` FK → "delete agreements first" flow).

### 5.4 GET /api/property/{id}/invoices/?month_date=...

- **200** → `{ count, next, previous, results: [InvoiceSerializer…] }` (invoice shape in Invoices doc).
- **404** → envelope → stale fallback.

## 6. Offline & Sync
- Cache TTL 5 min; mutations queued in outbox (create/update/delete). Deletes with active
  agreements fail server-side → conflict banner surfaces backend message.
- Floor view uses local data only (no extra endpoint).

## 7. Push & Deep Links
- `barimanage.com/app/properties/:id` deep link.
- Announcement pushes link to `/dashboard/properties`.

## 8. Edge Cases & Validation
- `property_code` unique per owner — duplicate → backend error inline.
- Deleting a rented property → PROTECT error: inform user to cancel agreement first.
- Status changes are server-owned (agreement save flips `rented`); local optimistic flip is
  reverted when server state arrives.