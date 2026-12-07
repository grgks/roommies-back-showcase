# Security Overview
 
**The Roommies** | [theroommies.gr](https://www.theroommies.gr)
 
| | |
|---|---|
| Static Analysis | SonarQube Security Rating: **A** |
| OWASP ZAP Baseline (Frontend) | **61 PASS, 0 FAIL, 0 WARN** |
| OWASP ZAP API Scan (Backend) | **118 PASS, 0 FAIL, 3 WARN** (false positives) |
| Threat Model | [STRIDE Analysis](docs/screenshots/THREAT_MODEL.md) 🟢 0 Critical, 0 High residual risk |
 
---
 
## Security Architecture
 
### Authentication: BFF (Backend-for-Frontend) Pattern
 
The frontend never handles or stores tokens. Authentication uses the **Authorization Code Flow + PKCE** via Keycloak:
 
1. User authenticates with Keycloak (PKCE code challenge)
2. Frontend receives authorization code, sends it to the backend
3. Backend exchanges code with Keycloak, sets **httpOnly, SameSite=Strict cookies**
4. All subsequent requests use cookies automatically
5. `CookieBearerTokenResolver` reads JWT from the cookie  not from the `Authorization` header
 
**Why BFF over Bearer tokens?** httpOnly cookies cannot be read by JavaScript, eliminating XSS token-theft. Combined with SameSite=Strict, this also mitigates CSRF without requiring anti-CSRF tokens.
 
![Authentication Flow](docs/screenshots/Flow-Security.png)
 
### Defense in Depth
 
| Layer | Mechanism | Details |
|-------|-----------|---------|
| **Rate Limiting** | Bucket4j filter | Runs *before* JWT validation; 1000 req/min per IP (production) |
| **CSRF Protection** | `CsrfHeaderFilter` | Requires `X-Requested-With: XMLHttpRequest` on state-changing requests |
| **RBAC** | JWT claims + `@PreAuthorize` | Roles (`ROOMMATE`, `LIGHT_ADMIN`, `SUPER_ADMIN`) checked at config and method level |
| **Active User Check** | `ActiveUserFilter` | Blocks soft-deleted users with valid but stale tokens |
| **Brute Force** | Keycloak built-in + fail2ban | 5 failed attempts → temporary lockout; 2,300+ SSH bans blocked |
| **Message Encryption** | AES/GCM via JPA `@Convert` | Chat content encrypted at rest; transparent encrypt/decrypt |
| **Security Headers** | Spring Security + Caddy | HSTS, CSP (`script-src 'self'`), X-Content-Type-Options, X-Frame-Options |
 
### GDPR Considerations
 
- Messages encrypted at rest (AES/GCM)
- AI data anonymized before leaving the backend
- No PII in production logs (Sentry sanitization)
- EU data residency (Amsterdam + Helsinki)
- Cookieless frontend analytics (Umami Cloud. No cookies, no PII)
- Soft delete preserves audit trail; hard delete removes from both DB and Keycloak
 
---
 
## Security Testing
 
### OWASP ZAP → Frontend Baseline Scan
 
Target: `https://www.theroommies.gr` (production)
 
| Result | Count |
|--------|-------|
| PASS | 61 |
| FAIL | 0 |
| WARN | 0 |
 
Full production scan of the frontend SPA ✅ all OWASP baseline checks pass.
 
### OWASP ZAP → Backend API Scan (Authenticated)
 
Target: `localhost:8080` via OpenAPI spec (`/v3/api-docs`) 🟢 140 endpoints imported
 
| Result | Count |
|--------|-------|
| PASS | 118 |
| FAIL | 0 |
| WARN | 3 |
 
**Authentication method:** Keycloak token → BFF cookie exchange → ZAP replacer injecting `access_token` cookie + `X-Requested-With: XMLHttpRequest` header on every request.
 
**3 Warnings (all false positives / informational):**
 
| Alert | Why it's a false positive |
|-------|--------------------------|
| Server Error (500) on `/api/auth/callback` | ZAP sends random data as authorization code — Keycloak correctly rejects it |
| Application Error Disclosure on `/api/auth/callback` | Same endpoint, 500 response body from invalid code exchange |
| Missing Cross-Origin-Resource-Policy header | Informational. CORP is optional; CORS is properly configured with credential support |
 
### Static Analysis → SonarQube
 
| Metric | Result |
|--------|--------|
| Security Rating | **A** |
| Vulnerabilities | **0** |
| Security Hotspots | 1 reviewed (CSRF — accepted, mitigated by CsrfHeaderFilter) |
 
---
 
## Threat Model
 
A full **STRIDE** threat analysis is maintained covering 6 components and 24 threats:
 
➡️ **[View Full Threat Model](docs/THREAT-MODEL.md)**
 
### Residual Risk Summary
 
| Risk Level | Count |
|-----------|-------|
| Critical | 0 |
| High | 0 |
| Medium | 4 |
| Low | 20 |
 
### Data Flow Diagram
 
![Data Flow Diagram](docs/threat-model.png)
 
---
 
## Infrastructure Security
 
| Measure | Implementation |
|---------|---------------|
| **SSH Hardening** | Key-only auth, root login disabled, fail2ban (5 attempts / 10 min ban) |
| **Firewall** | UFW + Hetzner Cloud Firewall. Only specific ports open |
| **TLS** | Caddy auto-renewal (Let's Encrypt, 90-day rotation) |
| **OS Updates** | Ubuntu 24.04 LTS, unattended-upgrades with auto-reboot at 03:00 UTC |
| **Docker** | Memory-limited containers, log rotation, private bridge network |
| **CI Security** | Trivy container scanning on every push |
| **Credentials** | All rotated after Railway platform security incident |
 
---
 
## Responsible Disclosure
 
If you discover a security vulnerability, please report it responsibly:
 
**Email:** [](mailto:)
 
Please include:
- Description of the vulnerability
- Steps to reproduce
- Impact assessment
 
I will acknowledge receipt within 48 hours and work to resolve confirmed vulnerabilities promptly.
 
> **Please do not** open public issues for security vulnerabilities.
 
---
 
*Last updated: December 2026*
 
