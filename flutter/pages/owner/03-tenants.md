# Tenants — Owner Portal

Tenant records with auto-generated login credentials, documents, emergency contacts.

## 1. Purpose & Role
- Owner. Creates tenant records; backend auto-generates tenant login phone + password
  (Fernet-encrypted at rest) and creates the linked User. Documents + emergency contacts attach
  to the tenant. Unique `(owner, phone)`.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/tenants` | List: search, status chips, stats | owner |
| `/dashboard/tenants/new` | Create: name, phone, NID, photo, documents, emergency contacts | owner |
| `/dashboard/tenants/:id` | Detail: profile, agreements, invoices, docs, login-phone reveal | owner |
| `/dashboard/tenants/:id/edit` | Edit form | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/tenants"] --> B["GET /api/tenant/ (paginated, search)"]
    B --> C["List: chips by agreement status"]
    C --> D["Tap tenant"]
    D --> E["/dashboard/tenants/:id\n(agreements + invoices drill-downs)"]
    C --> F["+ New tenant"]
    F --> G["Form: name, phone (E.164), NID, photo,\ndocuments[], emergency contacts[]"]
    G --> H["Upload photo via presigned URL (WebP)"]
    G --> I["POST /api/tenant/ (outbox)"]
    I -->|"2xx"| J["Success: backend returns auto-generated\nlogin phone + password → show once modal"]
    E --> K["Edit → PATCH /api/tenant/{id}/"]
    E --> L["Reveal login credentials (owner privilege)"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | skeletons | Drift → API |
| Empty | "Add your first tenant" CTA | — |
| Error | retry card / inline form errors | Failure mapper |
| Success | list/detail content | — |
| Offline | cached list; create queued; login-credentials reveal blocked (needs server-generated values) | Drift |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/tenant/?page=1&search=

- **200 — Success** (paginated; `TenantListSerializer`):
```json
{
  "count": 2, "next": null, "previous": null,
  "results": [{
    "id": 2, "name": "Rahim Uddin", "phone": "+8801612345678", "email": "",
    "nid_number": "1234567890123", "notes": "", "photo": "https://…/media/tenants/x.webp",
    "is_active": true, "login_phone": "0165550001", "login_password": "T@k0C!8v",
    "can_update_profile": true, "address": "",
    "documents": [], "emergency_contacts": [{"id": 1, "relation": "brother", "phone": "017…"}]
  }]
}
```
- `login_password` is **plaintext** in responses (backend decrypts Fernet) — owner-only; guard the screen with `FLAG_SECURE` + do not log.

### 5.2 POST /api/tenant/ (create — multipart/form-data)

- Body: `name`, `phone`, `email?`, `nid_number?`, `notes?`, `photo?` (file), `uploaded_documents[]` (files), `emergency_contacts` (JSON string or list), `address?`.
- **201** → created tenant (with auto-generated `login_phone` + `login_password` — show once modal).
- **400 — Duplicate phone for owner** → envelope `errors.phone = "A tenant with this phone number already exists."`
- **400 — Invalid BD phone** → envelope `errors.phone = "Enter a valid Bangladeshi mobile number."`
- **400 — Photo/doc upload error** → envelope `errors.photo`/`errors.uploaded_documents`.
- **401/403** → standard envelope (owner-only endpoint).
- Network failure → outbox queue; credentials reveal deferred until sync 201.

### 5.3 GET /api/tenant/{id}/ + PATCH + DELETE

- **GET 200** → `TenantDetailSerializer` (same fields + agreement/invoice summaries).
- **PATCH 200** → updated tenant; **400** → envelope field errors.
- **DELETE 204** → empty; **400/409** → PROTECT (active agreements exist) → guide to cancel agreements first.

### 5.4 GET /api/tenant/{id}/agreements/ & /api/tenant/{id}/invoices/

- **200** → paginated `{count, next, previous, results}` of `AgreementSerializer` / `InvoiceSerializer` shapes (see their docs).

## 6. Offline & Sync
- Create/update queued in outbox; **credentials modal only on server response** (offline create
  shows "pending sync" and reveals credentials when the sync completes).
- Documents upload online-only (presigned PUT).

## 7. Push & Deep Links
- `/dashboard/tenants/:id` deep link.
- No inbound push for tenant pages.

## 8. Edge Cases & Validation
- Duplicate phone under same owner → backend rejects; surface inline.
- NID format validated client-side (BD NID 10/13/17 digits) mirroring backend.
- Photo upload: pick → compress to ≤ 800px → presigned PUT; never base64 in JSON.
- Deleting a tenant with agreements → PROTECT error with guidance.