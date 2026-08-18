# Utility Bills — Owner Portal

Owner-side creation and lifecycle of electricity/water/gas/internet/service-charge bills,
with tenant proof-submission workflow.

## 1. Purpose & Role
- Owner. Creates bills per agreement (unique `(agreement, month, type)`), auto-numbered
  `UB-XXXXXX`. Tenants submit payment proof (screenshot + note); owner reviews (5-hour edit
  window per submission). Owner sees statuses: none / submitted / approved / rejected.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/utility-bills` | List: type/month filters, status chips, summary counts | owner |
| `/dashboard/utility-bills/new` | Create: agreement, month, type, amount, screenshot | owner |
| `/dashboard/utility-bills/:id` | Detail: bill + submission status + tenant proof (read) | owner |
| `/dashboard/utility-bills/:id/edit` | Edit within window | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/utility-bills"] --> B["GET /api/utility-bills (filters)"]
    B --> C["List: status chips + summary counts\n(total, unpaid, paid, cancelled, rejected)"]
    C --> D["+ New bill"]
    D --> E["Form: agreement, month, type, amount, screenshot"]
    E --> F["Upload screenshot (presigned PUT, WebP)"]
    F --> G["POST /api/utility-bills (outbox)"]
    C --> H["Bill detail: /api/utility-bills/{id}/"]
    H --> I["Submission present? → view proof\n(navigate to Submissions review)"]
    H --> J["Edit bill → PATCH /api/utility-bills/{id}/"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "Create your first utility bill" CTA | — |
| Error | retry card | Failure mapper |
| Success | list/detail with summary | — |
| Offline | cached list; create queued (owner-side bill is not money movement) | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/utility-bills/?page=1&bill_type=&month_date=&submission_status=

- **200 — Success** (`UtilityBillSerializer`; paginated + `summary` object attached):
```json
{
  "count": 2, "next": null, "previous": null,
  "summary": { "total_bills": 2, "total_unpaid": 1, "total_paid": 1,
               "total_cancelled": 0, "total_rejected": 0 },
  "results": [{
    "id": 5, "created_by": 7, "agreement": 9,
    "utility_bill_number": "UB-000005", "month_date": "2026-08-01",
    "bill_type": "electricity", "utility_bill_label": "Electricity",
    "amount": "1800.00", "screenshot": "https://…/media/utility/x.webp",
    "images": [{ "id": "UB-000005-primary", "image": "https://…", "sort_order": 0, "is_primary": true }],
    "notes": "", "tenant_payment_screenshot": null, "tenant_payment_note": null,
    "status": "unpaid", "submission_status": "none", "submission_status_label": "None",
    "submitted_at": null, "reviewed_at": null, "reviewed_by": null,
    "rejection_note": null, "is_active": true, "created_at": "...", "updated_at": "...",
    "tenant_details": { "id": 2, "name": "Rahim Uddin", "phone": "+8801612345678", "email": "" },
    "property_details": { "id": 1, "name": "House 12, Flat 3A", "property_type": "flat",
      "property_code": "P-001", "floor": 3 },
    "agreement_details": { "id": 9, "status": "active", "start_date": "2026-01-01",
      "end_date": null, "due_date": 5, "monthly_rent": "25000.00", "security_deposit": "50000.00" }
  }]
}
```
- `bill_type` choices: `electricity` | `water` | `gas` | `internet` | `service_charge` (model choices).
- `submission_status`: `none` | `submitted` | `approved` | `rejected`; `status`: `unpaid` | `paid` | `cancelled`.

### 5.2 POST /api/utility-bills/ (create)

```http
POST /api/utility-bills/
Content-Type: multipart/form-data
Authorization: Bearer <access>
{ "agreement": 9, "month_date": "2026-08-01", "bill_type": "electricity",
  "amount": "1800.00", "screenshot": <file>, "notes": "" }
```
- **201** → full serializer object.
- **400 — Duplicate** → `errors.month_date = "A utility bill for this agreement, month, and type already exists."`
- **400 — Inactive agreement** → `errors.agreement = "Only active agreements can receive utility bills."`
- **400 — Not owner** → `errors.agreement = "You can only create utility bills for your own agreements."`
- **400 — Amount ≤ 0** → `errors.amount = "Amount must be greater than 0."`
- **400 — Future month** → `errors.month_date = "You cannot create a utility bill for a future month."`
- **400 — Range** → `"This month is before the agreement start date."` / `"This agreement has already ended."`
- **429/500/network** → standard; network → outbox queue.

### 5.3 GET /api/utility-bills/{id}/ + PATCH + DELETE

- **GET 200** → same shape as 5.1 result; **404** → envelope.
- **PATCH 200** → updated (supports `remove_screenshot: true`, `remove_image_ids: "1,2"` write-only fields); **400** → envelope field errors; **403** → owner-only.
- **DELETE 204** → empty; **400/403** → envelope (window/ownership).

## 6. Offline & Sync
- Create/update queued in outbox; dedup conflicts resolved server-side (conflict banner).
- Screenshot upload online-only; offline creates reference a pending local image that syncs
  after connectivity (attachment queued after bill create).

## 7. Push & Deep Links
- Push `utility_bill` type (tenant submitted proof) → `/dashboard/utility-bills/submissions`.
- `/dashboard/utility-bills/:id` deep link.

## 8. Edge Cases & Validation
- Duplicate bill (agreement, month, type) → backend dedup error; offer to open existing.
- Bill amount > 0 required; negative/zero blocked.
- Editing a bill with an approved submission → warn that review stands (server may lock).