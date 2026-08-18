# Register — Public

OTP-verified account creation. Owners and tenants register the same way; tenants normally
get accounts created by owners, but the app supports direct registration for owners.

## 1. Purpose & Role
- Public. Two-step flow: `POST /api/otp/send/` (type `register`) → user enters OTP → verify
  with `POST /api/otp/verify/` → `POST /api/auth/register/` with the OTP-bound request → auto-login.
- On success the user is signed in (auto `signIn`) and routed as `property_owner` (registration
  is owner-oriented; tenants are provisioned by owners).

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/register` | Step 1: name + phone + password; Step 2: OTP entry; Step 3: success→auto-login | public |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/register"] --> B["Step 1: name, phone, password"]
    B --> C["Validate (name ≥2 chars, E.164 phone,\npassword ≥8 with letter+number)"]
    C --> D["POST /api/otp/send/ (type=register)"]
    D -->|"2xx"| E["Step 2: OTP entry (6 digits)"]
    D -->|"429 / throttle"| F["Show cooldown timer, disable resend"]
    E --> G["POST /api/otp/verify/ (type=register)"]
    G -->|"2xx → otp verified"| H["POST /api/auth/register/\n{name, phone, password}"]
    G -->|"wrong OTP"| I["Inline error, allow retry (attempts left)"]
    H -->|"2xx"| J["Auto-login: store tokens + FCM register"]
    H -->|"4xx (duplicate phone)"| K["Backend message: phone already registered"]
    J --> L["Route → /dashboard"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | step transition spinners | — |
| Error | inline field + banner errors; OTP resend cooldown countdown | API envelope |
| Success | auto-login toast → dashboard | tokens from register response |
| Offline | offline screen with retry (registration online-only) | — |

## 5. API Contract — Request & Response (all cases)

### 5.1 POST /api/otp/send/ (public)

```http
POST /api/otp/send/
Content-Type: application/json
{ "phone": "01612345678", "otp_type": "register" }
```
- `otp_type`: `register` | `reset_password`.
- Phone normalized server-side: local `01XXXXXXXXX` → E.164 `+880…`; accepts `+880…`/`880…` prefixes; **invalid BD mobile → 400**.
- **202 — Accepted** (SMS queued async) → `{"success": true, "message": "OTP has been queued."}`
- **400 — Phone already registered** (register type only)
```json
{ "success": false, "errors": { "phone": ["An account with this phone number already exists."] } }
```
- **400 — No account** (reset type only) → `{"success": false, "errors": {"phone": ["No account exists with this phone number."]}}`
- **400 — Invalid phone** → envelope `{"success": false, "message": "Validation failed", "errors": {"phone": "Enter a valid Bangladeshi mobile number."}}`
- **429 — Throttled** (5/hour per phone `PhoneOTPSendThrottle`, 30/hour per IP `IPOTPSendThrottle`; resend-cooldown variant)
```json
{ "success": false, "message": "Request was throttled. Expected available in 300 seconds." }
```
- **429 — Resend too soon** → `{"detail": "Please wait before requesting another OTP."}`
- Network failure → `OfflineFailure` → offline screen.

### 5.2 POST /api/otp/verify/ (public)

```http
POST /api/otp/verify/
{ "phone": "01612345678", "otp": "123456", "otp_type": "register" }
```
- **200** → `{"success": true, "message": "OTP verified successfully."}`
  (for `reset_password` type an extra `reset_token` is returned — see reset doc)
- **400 — Wrong/expired OTP** → `{"success": false, "message": "Invalid or expired OTP."}`
- **400 — Non-digit OTP** → envelope `{"success": false, "message": "Validation failed", "errors": {"otp": "OTP must contain only digits."}}`
- **429 — Throttled** (10/hour `otp_verify` scope) → envelope.

### 5.3 POST /api/auth/register/

```http
POST /api/auth/register/
Content-Type: application/json
{
  "full_name": "Sajid Karim", "phone": "01612345678",
  "password": "Secret123", "confirm_password": "Secret123",
  "otp": "123456", "country_code": "BD"
}
```
- **201 — Created** (auto-login tokens included — no separate login call needed)
```json
{
  "message": "Account created successfully.",
  "user": { "id": 8, "full_name": "Sajid Karim", "phone": "+8801612345678", "role": "property_owner", "is_active": true },
  "tokens": { "refresh": "eyJ...", "access": "eyJ..." }
}
```
- **400 — Passwords mismatch** → envelope `{"success": false, "message": "Validation failed", "errors": {"confirm_password": "Passwords do not match."}}`
- **400 — Weak password** → envelope `errors.password` = list of Django password-validator messages.
- **400 — Invalid/expired OTP** → envelope `errors.otp = "This verification code is invalid or has expired."`
- **400 — Duplicate phone** → envelope `errors.phone = "A user with this phone number already exists."`
- **400 — Invalid phone** → `errors.phone = "This phone number is not valid for the selected country."` / `"Please enter a valid phone number."`

### 5.4 POST /api/auth/login/ (auto-login after register — same as Login doc §5.1)

## 6. Offline & Sync
- Online-only. Phone + password never persisted locally at any step.

## 7. Push & Deep Links
- `/register` is deep-linkable; no push handling in flow.
- FCM token registered right after auto-login (onboarding pushes, e.g., welcome + trial subscription).

## 8. Edge Cases & Validation
- Duplicate phone → backend rejects with "already registered" (redirect to login with phone prefilled).
- OTP expiry (10 min) → session reset to Step 1 with message.
- Bengali digits in phone input normalized before send.
- Backend auto-assigns 60-day free-trial subscription and creates a wallet — the success screen
  mentions both (subscription banner appears on dashboard).