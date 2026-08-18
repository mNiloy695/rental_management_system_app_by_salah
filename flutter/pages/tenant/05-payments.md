# Payments — Tenant Portal

Tenant payment history (payments recorded by the owner on the tenant's invoices).

## 1. Purpose & Role
- Tenant. Read-only history of payments made against their invoices. Tenants do **not** create
  payments — the owner records them (see Owner Payments doc). Payment is via bKash/cash with
  the owner.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant/payments` | History: method, invoice ref, amount, date | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant/payments"] --> B["GET /api/payments (tenant-scoped)"]
    B --> C["List rows: invoice_number, method icon, amount, paid_date"]
    C --> D["Tap row → invoice detail (drill-down)"]
    C --> E["Filter: by method / month"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "No payments recorded yet" + explain owner records them | — |
| Error | retry card | Failure mapper |
| Success | history list | — |
| Offline | cached history + banner | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/payments/?page=1&invoice=&method=

- **200 — Success** (`PaymentSerializer`, tenant-scoped — shape identical to owner doc §5.1:
  `id`, `invoice`, `invoice_number`, `tenant`, `tenant_name`, `amount_paid`, `paid_date`,
  `method`, `transaction_reference`, `notes`, `idempotency_key`, `created_at`, `updated_at`,
  `property_details`).
- **403** → envelope → role redirect. **404/network** → standard; keep stale.

## 6. Offline & Sync
- Cached 5 min; read-only (no tenant writes).

## 7. Push & Deep Links
- Push `payment` type (owner recorded payment) → refresh history + toast.
- `/tenant/payments` deep link.

## 8. Edge Cases & Validation
- Payment deletion (24 h window) is owner-side; a tenant may see a payment disappear if the
  owner deletes it — refresh on foreground handles it.
- `method` icons: cash/bank/bkash/nagad (mirror backend choices).