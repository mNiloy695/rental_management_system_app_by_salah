# Payments — Owner Portal

Records payments against invoices (cash/bank/bKash/Nagad), with overpayment locks and a
24-hour delete window.

## 1. Purpose & Role
- Owner. Records tenant payments on invoices; backend locks the invoice row
  (`select_for_update`), rejects overpayment, auto-flips invoice status unpaid→partial→paid,
  and enforces delete only within 24 h of creation. Money-critical: **online-only writes.**

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/payments` | List: filters (invoice, method, date), pagination | owner |
| `/dashboard/payments/new` | Create: invoice (auto-prefill), amount, method, ref, date | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/payments"] --> B["GET /api/payments (filters)"]
    B --> C["List rows: invoice no, tenant, method, amount"]
    C --> D["Delete payment (24h window)"]
    D --> E{"Within 24h?"}
    E -->|"yes"| F["Confirm → DELETE /api/payments/{id}\n(invoice status re-syncs server-side)"]
    E -->|"no"| G["Blocked: 'delete window expired'"]
    A --> H["+ New payment"]
    H --> I["Select invoice → prefills remaining balance"]
    I --> J["Amount must be ≤ remaining"]
    J --> K["POST /api/payments (online only, idempotency)"]
    K -->|"2xx"| L["Toast + invoice status updated in cache"]
    K -->|"overpayment"| M["Backend message: amount exceeds balance"]
    C --> N["Open invoice detail → payments history"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "Record your first payment" CTA | — |
| Error | retry / inline overpayment errors | Failure mapper |
| Success | list + create | — |
| Offline | **read-only** cached list; create blocked (money op) with online-required sheet | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/payments?page=1&invoice=&method=&paid_date=

- **200 — Success** (`PaymentSerializer`):
```json
{
  "count": 4, "next": null, "previous": null,
  "results": [{
    "id": 12, "invoice": 41, "invoice_number": "INV-000041",
    "tenant": 2, "tenant_name": "Rahim Uddin",
    "amount_paid": "10000.00", "paid_date": "2026-08-10",
    "method": "bkash", "transaction_reference": "8XK2F9", "notes": "",
    "idempotency_key": "uuid…", "created_at": "...", "updated_at": "...",
    "property_details": { "id": 1, "name": "House 12, Flat 3A", "property_code": "P-001",
      "property_type": "flat", "property_status": "rented", "floor": 3 }
  }]
}
```
- `method` choices: `cash` | `bank` | `bkash` | `nagad` (mirror backend `Payment` model).

### 5.2 POST /api/payments (record — online only, idempotent)

```http
POST /api/payments
Content-Type: application/json
Authorization: Bearer <access>
{
  "invoice": 41, "amount_paid": "10000.00", "paid_date": "2026-08-10",
  "method": "bkash", "transaction_reference": "8XK2F9", "notes": "",
  "idempotency_key": "<uuid v4>"
}
```
- **201** → created `PaymentSerializer` object; invoice status re-synced server-side (row-lock).
- **400 — Overpayment** → `errors.amount_paid = "Payment is too high. Remaining balance is 25000.00."`
- **400 — Already paid invoice** → `errors.invoice = "This invoice has already been paid."`
- **400 — Inactive invoice** → `errors.invoice = "This invoice is inactive."`
- **400 — Future date** → `errors.paid_date = "Payment date cannot be in the future."`
- **400 — Duplicate idempotency** → `errors.idempotency_key = "This payment was already submitted."` → adopt existing payment (no double-entry).
- **400 — Not owner** → `errors.invoice = "You can only make payments for your own property invoices."`
- **429/500/network** → standard handling; **network does NOT queue to outbox** (money op) — draft preserved, retry sheet.

### 5.3 DELETE /api/payments/{id}/ (24 h window, server-enforced)

- **204** → deleted; invoice status recomputed.
- **400/403** → `errors.detail` = window-expired / permission → block UI with message.
- **404** → envelope.

### 5.4 GET /api/invoices/{id}/payments/

- **200** → paginated `PaymentSerializer` results (see Invoices doc §5.4).

## 6. Offline & Sync
- **Never queued offline** — payment writes require network (money integrity).
- Draft is preserved locally (invoice, amount, method) so the user can retry.
- After successful create: local invoice cache invalidated (`remaining_balance` changed).

## 7. Push & Deep Links
- Payment-recorded push → notification feed; no direct payment deep link.
- `/dashboard/invoices/:id/pay` shortcut opens prefilled create.

## 8. Edge Cases & Validation
- Amount > remaining → blocked client-side **and** server-side (double protection).
- Transaction reference required for bKash/Nagad (mirrors backend validation).
- Delete after 24 h → server 403-style message; no client bypass.
- Duplicate idempotency key (retry) → server returns the original record (no double-entry).