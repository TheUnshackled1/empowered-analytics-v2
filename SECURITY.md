# 🛡️ Security Policy

> Security policy, data privacy compliance (RA 10173), and vulnerability reporting guidelines for the **EmpowerED API — Institutional OBE & ABET Analytics Middleware (Technological Institute of the Philippines)**.

---

## 📋 Supported Versions

The table below details which versions of the system currently receive security updates, OAuth/session patches, and bug fixes:

| Version | Supported | Minimum Python | Minimum Django | Minimum DRF |
|---|---|---|---|---|
| `2.0.x` | ✅ Yes | `3.12+` | `6.0+` | `3.16+` |
| `1.0.x / < 2.0` | ❌ No (Legacy Manual Excel Workflow) | — | — | — |

---

## 🔒 Reporting a Vulnerability

The security of the **EmpowerED API — Institutional OBE & ABET Analytics Middleware** and the protection of anonymized student competency records under **Republic Act No. 10173 (Data Privacy Act of 2012)** are our highest priorities.

If you discover a security vulnerability or suspect a security flaw within the application or REST API middleware:

1. **Do NOT open a public GitHub issue** or publicly disclose the vulnerability.
2. **Email the Security Team privately**: Send a detailed report to the system administrators at `jtcoronel.chmsu@gmail.com` / `jtcoronel@outlook.com` or contact the **Technological Institute of the Philippines (T.I.P.) — College of Information Technology & Management Information Systems (MIS) / Data Protection Office (DPO)**.
3. **Include Key Details**:
   - Type of issue (e.g., OAuth 2.0 / Session Guard Bypass, RBAC Privilege Escalation, LTI 1.3 Webhook Bearer Spoofing, CSRF, XSS, or RA 10173 PII Disclosure).
   - Step-by-step instructions or proof-of-concept (PoC) to reproduce the issue.
   - Affected REST API v2 endpoints (`/api/v2/...`), views, serializers, or templates.

### ⏱️ Response Timeline

- **Acknowledgment**: Within 24 hours of receipt.
- **Assessment & Triage**: Within 48 hours.
- **Patch & Fix Release**: Critical fixes released within 7 days.

---

## 🛡️ Built-in Security Measures

![Security Architecture Defense Layers](docs/security_architecture.drawio.svg)
> ✏️ **Draw.io Source File:** [`docs/security_architecture.drawio`](docs/security_architecture.drawio) *(Editable in [Draw.io / app.diagrams.net](https://app.diagrams.net/))*

The system enforces multiple defense-in-depth security controls out of the box:

- **RA 10173 SHA-256 Student Anonymization**: Every incoming student identifier in `POST /api/v2/hooks/canvas-sync/` is irreversibly tokenized using `hashlib.sha256(raw_student.encode("utf-8")).hexdigest()` prior to database storage (`StudentCompetencyRecord.student_token`), ensuring zero raw student numbers are stored in `db.sqlite3` or PostgreSQL.
- **Dual-Mode OAuth 2.0 & 15-Minute Sliding Session Security**: Protected views are guarded by `@_empowered_login_required`, supporting both `@tip.edu.ph` institutional credentials and Microsoft Entra ID / Outlook OAuth 2.0 (`/auth/microsoft/login/`). Each login issues a fresh `tip_oauth_...` token (storing only its SHA-256 digest in the audit ledger) and enforces a **900-second (15-minute)** sliding `HttpOnly`, `SameSite=Lax` session cookie (`empowered_sessionid`) with server-side and client-side idle auto-logout.
- **3-Tier Role-Based Access Control (RBAC)**: Strict clearance validation across `Level 1 · Read` (read-only executive monitoring; blocks matrix, checklist, and config edits with `403 Forbidden`), `Level 2 · Write` (Deans & QA curriculum `I/E/R` and ABET Criterion 1–7 modifications), and `Level 3 · Admin` (live API secret key rotation).
- **Constant-Time LTI 1.3 Webhook Bearer Authentication**: Incoming Canvas LMS webhook requests (`Authorization: Bearer tip_live_...` or `X-API-Key`) are validated using `secrets.compare_digest` to prevent timing side-channel attacks, with zero-downtime key rotation (`POST /api/v2/config/rotate-key/`).
- **Tamper-Evident SHA-256 DPA Audit Ledger**: Every create, sync, matrix edit, ABET criterion lock, alert toggle, key rotation, OAuth login, and PDF/print export action writes an immutable SHA-256 payload digest and timestamp to `DPAAuditLog` (`/audit-logs/`).
- **Two-Phase Cryptographic Print Seal & CSRF Protection**: `django.middleware.csrf.CsrfViewMiddleware` protects session routes, and printable ABET Self-Study Reports (`/abet-report/print/?seal=<hash>`) verify the seal against real `EXPORT · Print` ledger rows while keeping `GET` requests pure-read.
- **Environment Isolation**: `DJANGO_SECRET_KEY`, `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `DJANGO_SESSION_COOKIE_AGE`, and `DATABASE_URL` load dynamically via `os.getenv(...)` and `python-dotenv` with safe development fallbacks.

---

## 📜 Disclosure Policy

We follow a **Responsible Disclosure** process. Once a reported vulnerability is patched, verified against the 23-test automated security and integration test suite (`python manage.py test analytics`), and deployed, security advisories will be published alongside updated patch releases.
