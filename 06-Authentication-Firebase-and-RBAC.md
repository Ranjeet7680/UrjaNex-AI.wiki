# 06. Authentication, Firebase & 7-Role RBAC

UrjaNex secures access using server-side JWT authorization (`backend/app/core/security.py`), salted password hashing, Firebase Google Authentication (`elaborate-scope-312004`), Phone OTP verification, and TOTP Multi-Factor Authentication.

---

## Authentication Methods (`backend/app/api/auth.py` & `AuthPage.tsx`)

| Flow | Endpoint | Details |
|---|---|---|
| **Email Registration** | `POST /api/auth/register` | Validates role, hashes password via `PBKDF2-HMAC-SHA256` (200,000 iterations, per-user random salt) |
| **Email Sign-In** | `POST /api/auth/login` | Supports optional TOTP MFA code verification when MFA is enabled on the account |
| **Firebase Google OAuth** | `POST /api/auth/google` | Connects with Firebase Web SDK (`frontend/src/lib/firebase.ts`, project `elaborate-scope-312004`) |
| **Phone OTP** | `POST /api/auth/otp/send`, `POST /api/auth/otp/verify` | Issues and verifies 6-digit phone verification codes |
| **Password Recovery** | `POST /api/auth/password-reset/request`, `POST /api/auth/password-reset/confirm` | Time-bounded recovery token workflow |
| **Quick Demo Access** | `POST /api/auth/demo-login` | Dedicated instant evaluation entry point without cluttering primary sign-in inputs |

---

## 7 Server-Side RBAC Roles (`USER_ROLES`)

Every protected endpoint verifies the bearer JWT (`HS256`) and enforces role boundaries + meter tenant ownership server-side:

1. `Residential Consumer` — Consumer meters, billing, optimization, Urja AI
2. `Commercial Consumer` — Commercial tariff plans, multi-meter portfolio
3. `Industrial Consumer` — High-load ToD demand tracking & S2 insights
4. `DISCOM Operator` — Grid monitoring, outage logging, approval queue execution
5. `DISCOM Administrator` — Utility-wide analytics, feeder/transformer governance
6. `Platform Administrator` — Full system & Data Intelligence management
7. `Energy Analyst` — Forecasting evaluation, EDA, anomaly investigation

---

## Account Security, Sessions & Privacy (`SettingsPanel.tsx`)

- **TOTP MFA (`pyotp`):** `POST /api/auth/mfa/setup`, `enable`, and `disable` generate authenticator secrets and QR provisioning URIs.
- **Device & Session Control:** `GET /api/auth/sessions` lists active device tokens; `POST /api/auth/sessions/{session_id}/revoke` immediately invalidates stolen or idle sessions.
- **Consent & Deletion:** `PATCH /api/auth/consent` lets users toggle analytics/AI personalization consents; `DELETE /api/auth/account` permanently removes the user account upon confirmation.
