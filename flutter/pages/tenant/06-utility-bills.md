# Utility Bills — Tenant Portal

Tenant view of bills + submission of payment proof (screenshot + note) for owner review.

## 1. Purpose & Role
- Tenant. Views their bills (tenant-scoped). For unpaid bills, submits payment proof —
  **online-only** (file upload): `POST /api/utility-bills/{id}/submit-payment/` with
  `tenant_payment_screenshot` (file) + `tenant_payment_note`. Rejected submissions can be
  resubmitted (with the rejection note shown).

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant/utility-bills` | List: type/month filters, status chips | tenant |
| `/tenant/utility-bills/:id` | Detail: bill + proof submission form / status | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant/utility-bills"] --> B["GET /api/utility-bills (tenant-scoped)"]
    B --> C["List: bill_type label, amount, status chip"]
    C --> D["Tap → /tenant/utility-bills/:id"]
    D --> E{"submission_status"}
    E -->|"none / rejected"| F["Submit proof: photo (≤5MB) + note ≥1 char"]
    E -->|"submitted"| G["Pending state: submitted_at, review pending"]
    E -->|"approved"| H["Approved: status=paid, reviewed_at"]
    F --> I["POST /api/utility-bills/{id}/submit-payment/ (online)"]
    I -->|"2xx"| J["Status → submitted; wait for owner review"]
    I -->|"400/403"| K["Inline errors (note/photo required, already submitted)"]
    G --> L["Push 'approved/rejected' → refresh detail"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "No utility bills" | — |
| Error | retry card | Failure mapper |
| Success | list/detail + submission form | — |
| Offline | cached list; **proof submission online-only** (photo upload); draft note kept | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/utility-bills/?page=1

- **200 — Success** (`UtilityBillSerializer`, tenant-scoped — full shape in Owner Utility Bills
  doc §5.1 incl. `tenant_details`, `property_details`, `agreement_details`, `images`,
  `tenant_payment_screenshot`, `tenant_payment_note`, `rejection_note`, `submitted_at`,
  `reviewed_at`).
- **403** → envelope → role redirect.

### 5.2 POST /api/utility-bills/{id}/submit-payment/ (tenant, online)

```http
POST /api/utility-bills/5/submit-payment/
Content-Type: multipart/form-data
Authorization: Bearer <access>
{ "tenant_payment_screenshot": <file>, "tenant_payment_note": "Paid via bKash, ref 8XK2F9" }
```
- **200 — Success** → full serializer with `submission_status: "submitted"`, `submitted_at` set.
- **400 — No proof** → `{"error": "Payment note or payment photo is required."}`
- **400 — Bill paid already** → `{"error": "Payment submission is only allowed when the bill is unpaid."}`
- **400 — Already submitted** → `{"error": "A payment submission already exists for this bill."}`
- **403 — Not your bill** → `{"error": "You can only submit payment for your own utility bill."}`
- **400 — Resubmit allowed** when `submission_status == "rejected"` (server re-opens submission).
- **429/500/network** → standard; network → **do not queue** (file upload); keep draft + retry sheet.

## 6. Offline & Sync
- List/detail cached 5 min; proof submission online-only. Draft note/photo kept locally in the
  form so a network failure doesn't lose input.

## 7. Push & Deep Links
- Push `utility_bill` (approved/rejected) → refresh detail + status toast.
- `/tenant/utility-bills/:id` deep link.

## 8. Edge Cases & Validation
- Rejected submission: show `rejection_note` banner + allow resubmit.
- Proof photo: compress client-side to ≤ 800px WebP before upload (matches R2 pipeline).
- Tenant cannot edit bill fields (owner-only) — form is submit-only.