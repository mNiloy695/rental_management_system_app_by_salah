# Reset Password — Public

Completes the reset chain: verify the SMS OTP, then set a new password.

## 1. Purpose & Role
- Public. Reached from Forgot Password with phone in memory. Two actions:
  1. `POST /api/otp/verify/` (type `reset_password`) → `reset_token` returned (held **in memory only**).
  2. `POST /api/otp/reset-password/` with `{phone, reset_token, new_password}` → new password active.
- After success → auto-login with the new password.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/reset-password` | Step 1: OTP entry; Step 2: new password + confirm; Step 3: auto-login | public |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/reset-password (phone from memory)"] --> B["Step 1: OTP entry (6 digits)"]
    B --> C["POST /api/otp/verify/ (type=reset_password)"]
    C -->|"2xx"| D["Hold reset_token in memory"]
    C -->|"wrong OTP"| E["Retry inline (attempts left); resend via forgot-password step"]
    D --> F["Step 2: new password + confirm"]
    F --> G["Validate: ≥8 chars, letter+number, match confirm"]
    G --> H["POST /api/otp/reset-password/\n{phone, reset_token, new_password}"]
    H -->|"2xx"| I["Auto-login (POST /api/auth/login/)"]
    H -->|"4xx"| J["Error: token expired/invalid → restart flow"]
    I --> K["Route by role → dashboard / tenant portal"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | step spinners | — |
| Error | inline errors; token-expiry → restart from forgot-password | API envelope |
| Success | auto-login toast → role home | JWT |
| Offline | offline retry | — |

## 5. API Contract — Request & Response (all cases)

### 5.1 POST /api/otp/verify/ (public)

```http
POST /api/otp/verify/
Content-Type: application/json
{ "phone": "01612345678", "otp": "123456", "otp_type": "reset_password" }
```
- **200 — Verified** → includes `reset_token` (hold in memory, **never persisted**):
```json
{ "success": true, "message": "OTP verified successfully.", "reset_token": "eyJ...reset..." }
```
- **400 — Invalid/expired OTP** → `{"success": false, "message": "Invalid or expired OTP."}` → retry with attempts remaining.
- **400 — Non-digit OTP** → envelope `errors.otp = "OTP must contain only digits."`
- **429 — Throttled** (10/hour `otp_verify`) → envelope.

### 5.2 POST /api/otp/reset-password/

```http
POST /api/otp/reset-password/
Content-Type: application/json
{
  "phone": "01612345678",
  "reset_token": "eyJ...",
  "new_password": "NewSecret123",
  "confirm_password": "NewSecret123"
}
```
- **200 — Success** → `{"success": true, "message": "Password reset successfully."}` → auto-login.
- **400 — Mismatch** → envelope `errors.confirm_password = "Passwords do not match."`
- **400 — Weak password** → envelope `errors.new_password = [validator messages…]`
- **400 — Invalid/expired token** → `{"success": false, "message": "Invalid or expired reset token."}` → restart from `/forgot-password`.
- **400 — Invalid phone** → envelope `errors.phone = "Enter a valid Bangladeshi mobile number."`
- **429 — Throttled** (`otp_reset` scope) → envelope.

### 5.3 POST /api/auth/login/ (auto-login with new password — see Login doc §5.1)

## 6. Offline & Sync
- Online-only. `reset_token` and phone live in memory only — app restart requires restarting the
  flow (safe default; token is short-lived server-side).

## 7. Push & Deep Links
- `/reset-password` deep-linkable without phone → redirect to `/forgot-password` first.
- No push involvement.

## 8. Edge Cases & Validation
- OTP expiry (10 min) → message + restart flow from forgot-password (phone preserved in UI).
- Max verify attempts → server message + restart.
- New password rules mirrored from backend: ≥8 chars, contains letter + number.
- After success all other devices' sessions remain valid (no global invalidation) — acceptable;
  document in support KB.