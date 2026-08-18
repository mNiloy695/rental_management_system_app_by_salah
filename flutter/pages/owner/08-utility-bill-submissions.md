# Utility Bill Submissions — Owner Portal

Review queue: tenant-uploaded payment proofs (screenshot + note) awaiting approve/reject.

## 1. Purpose & Role
- Owner. Dedicated review queue for tenant submissions (`submission_status=submitted`).
  Approve → `status=paid`, `submission_status=approved`; reject with note → `rejected`
  (proof deleted server-side, tenant sees rejection note). Server enforces a **5-hour review
  window** after approval.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/utility-bills/submissions` | Review queue with badge counts | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/utility-bills/submissions"] --> B["GET /api/utility-bills?submission_status=submitted"]
    B --> C["Queue: bill, tenant, amount, submitted time,\nproof thumbnail"]
    C --> D["Open submission"]
    D --> E["Full proof: screenshot (presigned GET) + note"]
    E --> F{"Submission already approved?"}
    F -->|"yes"| G["Window check: >5h since review → read-only,\n'contact support'; else allow change"]
    F -->|"no"| H["POST review-payment → {decision:'approve'}"]
    F -->|"no"| I["POST review-payment →\n{decision:'reject', rejection_note}"]
    H -->|"2xx"| J["Queue updates; tenant notified (FCM)"]
    I -->|"2xx"| K["Rejected + note → tenant notified"]
    H -->|"conflict"| L["Adopt server state (already reviewed elsewhere)"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | queue skeletons | Drift → API |
| Empty | "No pending submissions" celebration state | — |
| Error | retry card | Failure mapper |
| Success | queue + detail | — |
| Offline | stale queue + banner; **approve/reject online-only** | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/utility-bills/?submission_status=submitted

- **200** → paginated `UtilityBillSerializer` list + `summary` (shape in Utility Bills doc §5.1;
  `submission_status_label: "Submitted"`, `tenant_payment_screenshot` populated).

### 5.2 POST /api/utility-bills/{id}/review-payment/ (owner only, online)

```http
POST /api/utility-bills/5/review-payment/
Content-Type: application/json
Authorization: Bearer <access>
{ "decision": "approve" }
```
- **200 — Approved** → full serializer (`status: "paid"`, `submission_status: "approved"`,
  `reviewed_at`/`reviewed_by` set, `rejection_note: null`).
- **200 — Rejected** → full serializer (`status: "unpaid"`, `submission_status: "rejected"`,
  proof fields cleared server-side, `rejection_note` set).

```json
{ "decision": "reject", "rejection_note": "Payment amount does not match bill." }
```
- **400 — Bad decision** → `{"error": "Decision must be approve or reject."}`
- **400 — No submission** → `{"error": "There is no submitted payment to review."}`
- **400 — Missing rejection note** → `{"error": "Rejection note is required when rejecting a payment submission."}`
- **400 — Window expired (>5 h after approval)** → `{"error": "Approved payment submissions cannot be updated after 5 hours."}`
- **403 — Not owner** → `{"error": "You can only review your own utility bill."}`
- **401** → refresh → retry → sign-out.
- Network failure → **do not queue** (window is server-authority); keep decision draft + retry sheet.

## 6. Offline & Sync
- Queue cached 5 min (refresh on `utility_bill` push). Review actions online-only — rejected
  queue mutations are never queued (server window is the authority).

## 7. Push & Deep Links
- Push `utility_bill` (submission) → this page directly.
- Notification tap routes here when payload type is `utility_bill_submission`.

## 8. Edge Cases & Validation
- Double-review race: two devices → second gets conflict → adopt server state, show toast.
- Rejection requires a note (server validates non-empty).
- Approving fires dashboard cache invalidation server-side.