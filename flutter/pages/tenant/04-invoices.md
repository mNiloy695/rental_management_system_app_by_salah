# Invoices — Tenant Portal

Tenant invoice list/detail: amounts, late fees, payment history, pay via owner (offline).

## 1. Purpose & Role
- Tenant. Views own invoices (tenant-scoped), filters by status, opens detail with
  `remaining_balance` and payment history. **Paying is offline in the BD market** — tenant
  pays the owner via bKash/cash; payment is recorded by the owner. The tenant-facing actions
  are: view, track, and submit utility-bill proof (separate doc).

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant/invoices` | List: status filter (unpaid/partial/paid), URL-param driven | tenant |
| `/tenant/invoices/:id` | Detail: grand_total, paid, remaining, payments, owner contact | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant/invoices"] --> B["GET /api/invoices?status=&month_date= (tenant-scoped)"]
    B --> C["List rows: invoice_number, month, status chip, remaining"]
    C --> D["Tap → /tenant/invoices/:id"]
    D --> E["Detail: amount + late_fee = grand_total,\ntotal_paid, remaining_balance, payments[]"]
    E --> F["CTA: 'Pay via bKash' → shows owner instructions\n(owner number/account; payment recorded by owner)"]
    E --> G["CTA: Utility bill pending → /tenant/utility-bills"]
    D --> H["Overdue banner if is_overdue"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "No invoices yet" | — |
| Error | retry card | Failure mapper |
| Success | list/detail | — |
| Offline | cached list (read-only) | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/invoices/?page=1&status=unpaid

- **200 — Success** (`InvoiceSerializer`, tenant-scoped queryset — same shape as owner doc §5.1:
  `invoice_number`, `month_date`, `amount`, `late_fee`, `due_date`, `status`,
  `grand_total`, `total_paid`, `remaining_balance`, `payment_status`, `is_overdue`,
  `payments: []` on list, `tenant_details`, `property_details`).
- **403** → envelope (owner-role user on tenant-scoped query) → role redirect.
- **404/network** → standard; keep stale.

### 5.2 GET /api/invoices/{id}/ (detail)

- **200** → same shape with `payments` (last 5, `PaymentSerializer` array).
- **404** → envelope → stale fallback.

### 5.3 GET /api/invoices/{id}/payments/

- **200** → paginated `PaymentSerializer` results (full tenant payment history).

## 6. Offline & Sync
- List cached 5 min; no tenant-side writes on invoices (payments are owner-recorded).
- Overdue computation is server-side (`is_overdue`) — never compute locally.

## 7. Push & Deep Links
- Push `invoice` type → `/tenant/invoices/:id`.
- `/tenant/invoices?status=unpaid` deep link from tenant dashboard KPI.

## 8. Edge Cases & Validation
- Never show editable fields — invoice data is server-authoritative (money).
- `due_date` is day-of-month (1–31) — compare against today server-side only.