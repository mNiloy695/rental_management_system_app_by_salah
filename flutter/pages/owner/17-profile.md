# Profile — Owner Portal

Profile view/edit, avatar upload, change password, app settings (language, biometric lock).

## 1. Purpose & Role
- Owner. Reads/updates `UserProfile` (avatar, bio) and password. Also hosts app-level settings
  (locale, biometric lock, logout) shared with tenant portal.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/profile` | Profile form + avatar upload | owner |
| `/dashboard/profile/change-password` | Current/new/confirm password | owner |
| `/dashboard/settings` (app-level) | Language, biometric lock, logout | owner |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/profile"] --> B["GET /api/auth/profile/ (role-aware serializer)"]
    B --> C["Form: full_name (owner), avatar, bio"]
    C --> D["Avatar → POST /api/auth/presigned-upload-url/\n{folder: profile} → R2 PUT"]
    D --> E["PATCH /api/auth/profile/ (multipart)"]
    E -->|"2xx"| F["Toast + update local user cache"]
    E -->|"400"| G["Inline envelope errors"]
    A --> H["Change password"]
    H --> I["POST /api/auth/change-password/"]
    I -->|"2xx"| J["Toast → force re-login?"]
    I -->|"400"| K["Inline errors (current wrong, weak, mismatch)"]
    A --> L["Settings: locale switch (persisted), biometric lock,\nlogout → POST /api/auth/logout/ + unregister-device"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | form skeleton | Drift profile cache → API |
| Error | retry card / inline field errors | Failure mapper |
| Success | form + saved state | — |
| Offline | cached profile; **avatar upload + password change online-only**; name/bio PATCH queued | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/auth/profile/

- **200 — Owner** (`ProfileSerializer` — user fields + profile fields):
```json
{ "id": 7, "full_name": "Sajid Karim", "phone": "+8801612345678", "email": "",
  "avatar": "https://…/media/profile/7.webp", "bio": "…", "is_active": true }
```
- **200 — Tenant variant** (`TenantProfileUpdateSerializer` + `can_update_profile`):
```json
{ "id": 2, "name": "Rahim Uddin", "phone": "+8801612345678", "email": "",
  "nid_number": "…", "address": "…", "photo": "…", "can_update_profile": true }
```
- **404** → `{"detail": "Tenant profile not found."}` (envelope).

### 5.2 PATCH /api/auth/profile/ (multipart)

- **200 — Owner** → `{"message": "Profile updated successfully.", "profile": {…ProfileSerializer…}}`
- **400 — Tenant-managed** → `{"detail": "Your profile is managed by your Property Owner."}`
- **400 — Field errors** → envelope.

### 5.3 POST /api/auth/presigned-upload-url/ (avatar/photo upload)

```http
POST /api/auth/presigned-upload-url/
Authorization: Bearer <access>
{ "folder": "profile", "filename": "avatar.webp", "content_type": "image/webp" }
```
- **200** → `{"upload_url": "https://…signed PUT…", "file_key": "profile/…", "public_url": "https://…"}` (R2 5-min PUT).
- **400 — Bad folder** → `{"error": "Invalid target folder."}`
- **400 — Disallowed content-type** → `{"error": "Content-Type is not allowed for this folder."}`
- **400 — Extension spoof** → `{"error": "File extension does not match allowed content types for this folder."}`
- Folders: `profile`, `tenant_photos`, `property_photos`, `tenant_documents`, `documents` (MIME whitelists).

### 5.4 POST /api/auth/change-password/

```http
POST /api/auth/change-password/
{ "current_password": "OldSecret123", "new_password": "NewSecret456", "confirm_password": "NewSecret456" }
```
- **200** → `{"message": "Password changed successfully."}` (existing tokens remain valid until expiry).
- **400 — Wrong current** → envelope `errors.current_password = "…"`
- **400 — Weak** → envelope `errors.new_password = [validator messages…]`
- **400 — Mismatch** → envelope `errors.confirm_password = "Passwords do not match."`

## 6. Offline & Sync
- Profile cached 5 min; name/bio PATCH queued. Avatar (presigned PUT) + password online-only.
- Language/biometric-lock settings are local-only (never sent to backend).

## 7. Push & Deep Links
- `/dashboard/profile` deep link. No inbound push.

## 8. Edge Cases & Validation
- Owner `full_name`; tenant `name`/`email` — field sets differ by role (use role-aware form).
- Tenant without `can_update_profile` gets read-only form.
- After password change, other sessions stay valid (no global invalidation) — document in support KB.