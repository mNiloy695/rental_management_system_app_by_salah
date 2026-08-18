# Expenses — Owner Portal

Owner expense tracking with categories and monthly summary analytics.

## 1. Purpose & Role
- Owner. Records expenses (repair/salary/utility/tax/other) with optional receipt image.
  List + category/monthly summaries via `/api/expenses/summary/`.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/expenses` | List: category/month filters, analytics header | owner |
| `/dashboard/expenses/new` | Create: amount, category, date, note, receipt image | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/expenses"] --> B["GET /api/expenses (filters)"]
    B --> C["Analytics header: GET /api/expenses/summary/\n(category + monthly buckets)"]
    B --> D["List rows: amount, category chip, date"]
    C --> E["Tap category → filtered list"]
    A --> F["+ New expense"]
    F --> G["Form: amount > 0, category, date, note"]
    G --> H["Receipt image → presigned PUT"]
    H --> I["POST /api/expenses (outbox)"]
    I --> J["Back to list; summary invalidated locally"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "Record your first expense" CTA | — |
| Error | retry card | Failure mapper |
| Success | list + summary | — |
| Offline | cached list + summary; create queued | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/expenses/?page=1&category=&month=

- **200 — Success** (`ExpenseSerializer`):
```json
{
  "count": 3, "next": null, "previous": null,
  "results": [{
    "id": 7, "owner": 7, "property": null,
    "category": "repair", "amount": "3500.00",
    "date": "2026-08-14", "note": "Bathroom pipe leak",
    "receipt_image": "https://…/media/expenses/r.webp",
    "created_at": "...", "updated_at": "..."
  }]
}
```
- `category` choices: `repair` | `salary` | `utility` | `tax` | `other`.

### 5.2 POST /api/expenses/ (create)

```http
POST /api/expenses/
Content-Type: multipart/form-data
Authorization: Bearer <access>
{ "category": "repair", "amount": "3500.00", "date": "2026-08-14",
  "note": "Bathroom pipe leak", "receipt_image": <file>, "property": 1 }
```
- **201** → created serializer object.
- **400** → envelope field errors (`category` required/choice, `amount` > 0, `date` not future if enforced server-side).
- **429/500/network** → standard; network → outbox queue.

### 5.3 GET /api/expenses/summary/

- **200** → aggregate analytics:
```json
{ "by_category": { "repair": "3500.00", "utility": "1200.00" },
  "by_month": { "2026-08": "4700.00" }, "total": "4700.00" }
```
(exact keys per backend impl — render as category/month buckets).

### 5.4 DELETE /api/expenses/{id}/

- **204** → empty (no window); **400/403/404** → envelope → stale fallback.

## 6. Offline & Sync
- Create/delete queued; summary recomputed from local data + API merge after sync.
- Receipt upload online-only; local placeholder until uploaded.

## 7. Push & Deep Links
- `/dashboard/expenses` deep link only; no inbound push.

## 8. Edge Cases & Validation
- Amount > 0 (BDT string from API); category enum validated against backend choices.
- Deleting an expense with receipt → cascades image deletion server-side; local cache purged.