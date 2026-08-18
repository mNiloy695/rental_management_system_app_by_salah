# Invoices — Owner Portal

Monthly rent invoices (auto-numbered), statuses unpaid/partial/paid, late fees, SMS reminders.

## 1. Purpose & Role
- Owner. Invoices auto-generate monthly via Celery beat (`INV-XXXXXX`), unique per
  `(agreement, month_date)`. Owner views, filters, sends SMS reminders (wallet coins), and
  drills into payments. Money-critical: **read-only for editing, online for creation.**

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/invoices` | List: status legend, filters, search, pagination | owner |
| `/dashboard/invoices/:id` | Detail: amounts, late fee, payments history, actions | owner |
| `/dashboard/invoices/new` | Manual generation (prefilled from agreement shortcut) | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/invoices"] --> B["GET /api/invoices (status, month filters)"]
    B --> C["List: status chips + remaining balance"]
    C --> D["Tap invoice"]
    D --> E["/dashboard/invoices/:id\n(invoice + payments via /api/invoices/{id}/payments/)"]
    C --> F["+ New invoice (online check)"]
    F --> G["Pick agreement + month (GET without-invoice?month_date=)"]
    G --> H["POST /api/invoices (idempotency, online only)"]
    C --> I["SMS reminder on unpaid invoice"]
    I --> J["Confirm coin cost (40 coins = 0.40 TK)"]
    J --> K["POST /api/wallet/send-sms (online only)"]
    K --> L["Success toast; invoice marked 'reminder sent'"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "No invoices yet — generate" CTA | — |
| Error | retry card | Failure mapper |
| Success | list/detail with balances | — |
| Offline | cached list (read-only); create & SMS blocked with online-required sheet | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/invoices?page=1&status=&month_date=&search=

- **200 — Success** (`InvoiceSerializer`; `payments: []` on list):
```json
{
  "count": 2, "next": null, "previous": null,
  "results": [{
    "id": 41, "agreement": 9, "invoice_number": "INV-000041",
    "month_date": "2026-08-01", "amount": "25000.00", "late_fee": "0.00",
    "due_date": 5, "status": "unpaid", "is_active": true,
    "created_at": "...", "updated_at": "...",
    "grand_total": "25000.00", "total_paid": "0.00", "remaining_balance": "25000.00",
    "payment_status": "unpaid", "is_overdue": false, "payments": [],
    "tenant_details": { "id": 2, "name": "Rahim Uddin", "phone": "+8801612345678", "email": "" },
    "property_details": { "id": 1, "name": "House 12, Flat 3A", "property_type": "flat",
      "property_code": "P-001", "floor": 3 }
  }]
}
```
- `status` (model): `unpaid` | `partial` | `paid`; `payment_status` = same values computed from sums; `is_overdue` = today > due_date && remaining > 0.
- Amounts are **strings** (decimal) — never parse as double; format via BDT helper.

### 5.2 GET /api/invoices/{id}/ (detail)

- **200** → same shape + `payments` array (last 5, `PaymentSerializer`): `[{id, invoice, invoice_number, tenant, tenant_name, amount_paid, paid_date, method, transaction_reference, notes, idempotency_key, created_at, updated_at, property_details}]`
- **404** → envelope → stale fallback.

### 5.3 POST /api/invoices (manual generate — online only)

```http
POST /api/invoices
{ "agreement": 9, "month_date": "2026-08-01" }
```
- **201** → created invoice (`amount` = agreement rent, `late_fee` auto).
- **400 — Future month** → `errors.month_date = "You cannot create an invoice for a future month."`
- **400 — Before agreement start** → `"This month is before the agreement start date."`
- **400 — Agreement ended** → `"This agreement has already ended."`
- **400 — Duplicate month** → `"An invoice for this month already exists."`
- **400 — Not owner / not active** → `"You can only use your own agreement."` / `"This agreement is not active."`
- **429/500/network** → standard handling; idempotency key prevents double-create on retry.

### 5.4 GET /api/invoices/{id}/payments/

- **200** → `{count, next, previous, results: [PaymentSerializer…]}`.
- **404** → envelope.

## 6. Offline & Sync
- Invoices are **server-generated** (beat) → client never creates drafts offline.
- List cached 5 min TTL, invalidated on payment/utility mutations.
- No outbox writes for invoices (online-only creates).

## 7. Push & Deep Links
- Push `invoice` type → `/dashboard/invoices/:id` (month-start generation).
- `/dashboard/invoices?status=unpaid` from dashboard KPI tap.

## 8. Edge Cases & Validation
- Partial payment updates `remaining_balance` — never recompute locally; always read server
  property (N+1 guarded server-side).
- Overpayment rejected by backend (row-lock) — show error verbatim.
- Invoice for month already generated → backend dedup error; offer "view existing".