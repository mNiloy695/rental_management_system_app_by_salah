# Wallet — Owner Portal

Prepaid coin wallet (100 coins = 1 TK, 40 coins/SMS) for sending SMS to tenants.

## 1. Purpose & Role
- Owner. Views coin balance, requests recharge (bKash/WhatsApp — staff-approved), views
  transaction ledger + SMS logs, and triggers SMS sends (used by Invoices SMS reminder).
  Money-critical: **balance/send online-only; recharge is an async approval flow.**

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/wallet` | Balance card, recharge CTA, transactions, SMS logs | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/wallet"] --> B["GET /api/wallet/balance (30s TTL)"]
    B --> C["Balance card + coins ↔ TK conversion"]
    A --> D["GET /api/wallet/transactions (ledger)"]
    A --> E["GET /api/wallet/sms-logs"]
    A --> F["+ Recharge"]
    F --> G["Choose method: bKash / WhatsApp / Manual"]
    F --> H["Amount TK (1–50000) → coins preview (×100)"]
    H --> I["Method-specific proof (bKash: msisdn+ref;\nWhatsApp/Manual: screenshot)"]
    I --> J["POST /api/wallet/recharge/ (online, idempotency)"]
    J --> K["Pending state; staff approves later"]
    K --> L["Status change via push → refresh balance + list"]
    A --> M["Send SMS (from invoice reminder)"]
    M --> N["POST /api/wallet/send-sms/ (online)"]
    N -->|"insufficient coins"| O["Blocked: top-up sheet"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | balance skeleton | Drift balance cache |
| Empty | no transactions yet | — |
| Error | retry card | Failure mapper |
| Success | balance + ledger + logs | — |
| Offline | stale balance + banner; recharge & SMS blocked | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/wallet/ (balance)

- **200** →
```json
{ "id": 4, "balance": 1500, "balance_taka": "15.00", "updated_at": "..." }
```
(`balance` = coins; `balance_taka` = TK string).

### 5.2 GET /api/wallet/transactions/ & /api/wallet/sms-logs/

- **200 — Transactions** (`WalletTransactionSerializer`):
```json
{ "count": 10, "next": null, "previous": null,
  "results": [{ "id": 1, "wallet": 4, "amount": 1000, "type": "credit",
                "balance_after": 1000, "description": "Recharge", "created_at": "..." }] }
```
- **200 — SMS logs** (`SMSLogSerializer`):
```json
{ "count": 3, "next": null, "previous": null,
  "results": [{ "id": 9, "sms_type": "invoice", "recipient_phone": "+8801612345678",
                "recipient_name": "Rahim Uddin", "message": "…invoice INV-000041…",
                "coins_charged": 40, "status": "sent", "error_detail": null,
                "invoice_id": 41, "utility_bill_id": null, "tenant_id": 2, "created_at": "..." }] }
```

### 5.3 POST /api/wallet/recharge/ (online — money op)

```http
POST /api/wallet/recharge/
Content-Type: application/json
Authorization: Bearer <access>
{ "method": "bkash", "amount_taka": "100.00",
  "bkash_msisdn": "01712345678", "transaction_reference": "9XK2FQ",
  "idempotency_key": "<uuid v4>" }
```
- **201** → `WalletRechargeRequestSerializer` (`coins_to_credit: 10000` computed, `status: "waiting"`).
- **400 — bKash missing fields** → `{"bkash_msisdn": "bKash MSISDN is required."}` / `{"transaction_reference": "Transaction reference is required for bKash."}`
- **400 — No proof** (whatsapp/manual) → `{"screenshot": "Please upload a payment screenshot/proof."}`
- **400 — Amount out of range** → `{"amount_taka": "Ensure this value is greater than or equal to 1.00."}` / max 50000.
- **Network failure** → **do not queue**; keep draft + retry sheet.

### 5.4 POST /api/wallet/send-sms/ (online — money op)

```http
POST /api/wallet/send-sms/
{ "sms_type": "invoice", "tenant_id": 2, "invoice_id": 41 }
```
- `sms_type` choices: `invoice` | `payment` | `utility_bill` | `due_reminder`; context field
  required per type: `invoice`/`payment`/`due_reminder` → `invoice_id`; `utility_bill` → `utility_bill_id`.
- **201/200** → `{"message": "SMS sent successfully.", "sms_log": {…SMSLogSerializer…}}` (atomic coin deduction; refund on provider failure).
- **400 — Missing context** → `{"invoice_id": "invoice_id is required for sms_type='invoice'."}`
- **400 — Insufficient coins** → `{"detail": "Insufficient wallet balance…"}` → top-up sheet.
- **400 — Invalid tenant** → `{"tenant_id": "…"}`.

### 5.5 GET /api/wallet/recharges/ (own request history)

- **200** → paginated `WalletRechargeRequestSerializer` (`status`: `waiting` | `approved` | `rejected`, `rejection_reason`).

## 6. Offline & Sync
- Balance cached 30 s; all writes online-only (money).
- Recharge approval status arrives via push + background refresh of recharge list.

## 7. Push & Deep Links
- Push `wallet` type (recharge approved) → refresh balance + success toast.
- `/dashboard/wallet` deep link.

## 8. Edge Cases & Validation
- Insufficient coins → send blocked with top-up sheet (exact cost shown: 40 coins/SMS).
- Duplicate recharge reference → server dedup (`idempotency_key`); user sees "pending", not a second request.
- Screenshot required for WhatsApp/Manual recharge (mirrors backend validation).
- Transaction ledger is immutable — no client-side editing; only server audit trail.