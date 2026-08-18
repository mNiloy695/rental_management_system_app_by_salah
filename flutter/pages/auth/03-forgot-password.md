# Forgot Password — Public

Sends an SMS OTP (`reset_password`) to the user's phone to begin password recovery.

## 1. Purpose & Role
- Public. Entry point of the reset chain: send OTP → (verify handled by Reset Password page) →
  `POST /api/otp/reset-password/`.
- Server throttles per phone (5/hour) and per IP (30/hour); the app reflects cooldown state.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/forgot-password` | Phone entry + "send code" | public |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/login → 'Forgot password?'"] --> B["/forgot-password"]
    B --> C["Enter phone (E.164)"]
    C --> D["POST /api/otp/send/ (otp_type=reset_password)"]
    D -->|"2xx"| E["Navigate → /reset-password (phone carried in memory)"]
    D -->|"404 (unregistered phone)"| F["Error: no account found"]
    D -->|"429 / cooldown"| G["Cooldown countdown, disable resend"]
    D -->|"network fail"| H["Offline retry"]
    E --> I["Continue in Reset Password doc"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | spinner on submit | — |
| Error | inline error (unregistered phone, throttle) | API envelope |
| Success | transition to reset-password with phone prefilled | — |
| Offline | offline retry state | — |

## 5. API Contract — Request & Response (all cases)

### 5.1 POST /api/otp/send/ (public)

```http
POST /api/otp/send/
Content-Type: application/json
{ "phone": "01612345678", "otp_type": "reset_password" }
```
- **202 — Accepted** → `{"success": true, "message": "OTP has been queued."}` → navigate to `/reset-password`.
- **400 — No account** → `{"success": false, "errors": {"phone": ["No account exists with this phone number."]}}` — client shows "No account found" (wording deliberately generic, no enumeration).
- **400 — Invalid phone** → envelope `errors.phone = "Enter a valid Bangladeshi mobile number."`
- **429 — Throttled** (5/hour phone, 30/hour IP; resend cooldown) — countdown timer.
- Network failure → `OfflineFailure` → offline retry.

## 6. Offline & Sync
- Online-only. Phone held in memory only for the next step (never persisted).

## 7. Push & Deep Links
- `/forgot-password` deep-linkable. No push involvement.

## 8. Edge Cases & Validation
- Unregistered phone returns 404-style message — shown as generic "no account found" (no
  enumeration: message wording kept identical to OTP-failure cases).
- Cooldown: resend disabled with mm:ss countdown (server-driven message if drift).
- Bengali digit input normalized to ASCII before send.