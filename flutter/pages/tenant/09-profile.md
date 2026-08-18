# Profile — Tenant Portal

Tenant profile view/edit (owner-managed fields), change password, app settings.

## 1. Purpose & Role
- Tenant. Profile is **owner-managed** (name/phone/NID come from the owner-created record);
  tenant may edit only if `can_update_profile` is true (server-enforced). Tenant can always
  change their login password. App-level settings (language, biometric lock, logout) shared.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/tenant/profile` | Profile form (read-only unless `can_update_profile`) | tenant |
| `/tenant/profile/change-password` | Current/new/confirm password | tenant |
| `/tenant/settings` (app-level) | Language, biometric lock, logout | tenant |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/tenant/profile"] --> B["GET /api/auth/profile/ (tenant variant)"]
    B --> C{"can_update_profile?"}
    C -->|"false"| D["Read-only view + 'managed by owner' note"]
    C -->|"true"| E["Editable: name, email, address, photo"]
    E --> F["Photo → presigned PUT (folder: tenant_photos)"]
    E --> G["PATCH /api/auth/profile/"]
    G -->|"200"| H["Toast; cache update"]
    G -->|"400"| I["Envelope errors inline"]
    A --> J["Change password → POST /api/auth/change-password/"]
    A --> K["Settings: locale, biometric, logout\n(logout: unregister-device + POST /auth/logout/)"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | form skeleton | Drift → API |
| Error | retry card / inline errors | Failure mapper |
| Success | form (editable or locked) | — |
| Offline | cached profile; photo upload + password online-only | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/auth/profile/ (tenant variant)

- **200 — Success** →
```json
{ "id": 2, "name": "Rahim Uddin", "phone": "+8801612345678", "email": "",
  "nid_number": "1234567890123", "address": "Dhaka, Banani 12",
  "photo": "https://…/media/tenant_photos/2.webp", "can_update_profile": true }
```
- **404** → `{"detail": "Tenant profile not found."}` → support flow.

### 5.2 PATCH /api/auth/profile/ (only when `can_update_profile`)

- **200** → `{"message": "Profile updated successfully.", "profile": {…}}`
- **400 — Managed by owner** → `{"detail": "Your profile is managed by your Property Owner."}` → read-only UI.

### 5.3 POST /api/auth/presigned-upload-url/ (photo)

- Same contract as Owner Profile doc §5.3; use `folder: "tenant_photos"` (MIME: jpeg/png/webp).

### 5.4 POST /api/auth/change-password/

- Same contract as Owner Profile doc §5.4: **200** `{"message": "Password changed successfully."}`;
  **400** envelope (`current_password` wrong, weak `new_password`, `confirm_password` mismatch).

## 6. Offline & Sync
- Profile cached 5 min; editable-field PATCH queued when `can_update_profile`.
- Photo (presigned PUT) + password online-only.

## 7. Push & Deep Links
- `/tenant/profile` deep link. No inbound push.

## 8. Edge Cases & Validation
- Tenant phone/NID are owner-managed and never editable from the tenant form.
- Login credentials for tenants are owner-generated — "change password" is the tenant's own
  escape hatch.
- Settings (language/biometric) are local-only.