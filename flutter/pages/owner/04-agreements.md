# Agreements — Owner Portal

Rental lease agreements with overlap validation and auto status transitions.

## 1. Purpose & Role
- Owner. Binds a property + tenant with monthly rent, security deposit, due-date (1–31),
  start/end dates. Backend enforces: start on 1st of month, no overlapping agreements
  (SQL-based), auto `property_status → rented`, auto transitions upcoming→active→expired
  (Celery beat).

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/agreements` | List: status filter, search | owner |
| `/dashboard/agreements/new` | Create: property, tenant, rent, deposit, due date, dates | owner |
| `/dashboard/agreements/:id` | Detail: info + invoice list | owner |
| `/dashboard/agreements/:id/edit` | Edit (status transitions) | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/agreements"] --> B["GET /api/agreements (paginated)"]
    B --> C["List with status chips (active/upcoming/expired/cancelled)"]
    C --> D["+ New agreement"]
    D --> E["Select property + tenant\n(eligible pairs only — no active agreement)"]
    E --> F["Dates: start (must be 1st), end, due_date 1-31"]
    F --> G["Client overlap pre-check → POST /api/agreements (outbox)"]
    G -->|"422"| H["Backend overlap error → inline, suggest dates"]
    G -->|"2xx"| I["Property flips to 'rented' (server)"]
    C --> J["Detail: /api/agreements/{id}/ + invoices"]
    J --> K["Cancel / edit"]
    K --> L["PATCH /api/agreements/{id}/"]
    C --> M["'Generate invoice' shortcut →\nGET /api/agreements/{id}/without-invoice?month_date="]
    M --> N["/dashboard/invoices/new prefilled"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "Create your first agreement" CTA | — |
| Error | retry / inline overlap errors | Failure mapper |
| Success | list/detail | — |
| Offline | cached list; create queued but **overlap validation requires server** → deferred with warning | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/agreements?page=1&status=active&search=

- **200 — Success** (`AgreementSerializer`, fields = model `__all__` + nested `property_details`, `tenant_details`):
```json
{
  "count": 3, "next": null, "previous": null,
  "results": [{
    "id": 9, "rent_property": 1, "tenant": 2, "monthly_rent": "25000.00",
    "security_deposit": "50000.00", "due_date": 5,
    "start_date": "2026-01-01", "end_date": "2026-12-31",
    "signed_date": "2026-01-01", "status": "active",
    "created_at": "...", "updated_at": "...",
    "property_details": { "id": 1, "name": "House 12, Flat 3A", "property_code": "P-001",
      "property_type": "flat", "property_status": "rented", "floor": 3 },
    "tenant_details": { "id": 2, "name": "Rahim Uddin", "phone": "+8801612345678", "photo": null }
  }]
}
```
- `status` choices: `active` | `upcoming` | `expired` | `cancelled` (server-owned transitions via Celery beat).

### 5.2 POST /api/agreements

```http
POST /api/agreements
Content-Type: application/json
Authorization: Bearer <access>
{
  "rent_property": 1, "tenant": 2, "monthly_rent": "25000.00",
  "security_deposit": "50000.00", "due_date": 5,
  "start_date": "2026-01-01", "end_date": "2026-12-31", "signed_date": "2026-01-01"
}
```
- **201** → created agreement; **status auto-derived** from dates (`upcoming`/`active`/`expired`) unless explicitly provided; property auto-flips to `rented`.
- **400 — Property already booked** → envelope `errors.rent_property = "Property is already booked in this range."` / `"Existing active/upcoming agreement has no end date. Close it before creating a new one."`
- **400 — Tenant overlap** → envelope `errors.tenant = "Tenant already has overlapping agreement."` / `"Tenant has an active agreement without end date…"`
- **400 — Start not 1st of month** → `errors.start_date = "Start date must be first day of month."`
- **400 — Due date invalid** → `errors.due_date = "Due date must be between 1 and 31."`
- **400 — Rent ≤ 0 / deposit < 0** → field errors.
- **400 — Ownership** → `errors.rent_property = "You do not own this property."` | `errors.tenant = "You do not own this tenant."`
- **401/403** → standard envelope. Network → outbox (server conflict on sync → banner).

### 5.3 GET /api/agreements/{id}/ + PATCH + DELETE

- **GET 200** → same shape as 5.1 result; **404** → envelope.
- **PATCH 200** → updated; **400** → field errors (overlap re-validated against other agreements).
- **DELETE 204** → empty (property status reset server-side via signal); **400/409** → PROTECT errors (invoices exist).

### 5.4 GET /api/agreements/{id}/without-invoice?month_date=2026-08-01

- **200** → `{"exists": false}` or `{"exists": true, "invoice": {id, invoice_number…}}` (shape per implementation — treat as `exists` boolean contract for the UI).
- **400** → envelope (month before start / after end).

## 6. Offline & Sync
- Create/update queued; overlap is server-authoritative — offline creates show "pending"
  chip and may be rejected by sync (conflict banner).
- Status transitions are **server-owned** (beat jobs) — client never sets status locally.

## 7. Push & Deep Links
- `/dashboard/agreements/:id` deep link.
- Invoice-generation pushes link to this agreement.

## 8. Edge Cases & Validation
- Overlap → clear inline message with the conflicting agreement reference.
- Due date 1–31 validated both sides; month with < 31 days handled server-side.
- Cancel of an active agreement does NOT delete invoices (PROTECT) — show confirmation.