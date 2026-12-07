# Threat Model & Risk Analysis

**The Roommies 🔶 [theroommies.gr](https://www.theroommies.gr)**

| | |
|---|---|
| Version | draft-v1 |
| Date | November 2026 |
| Framework | STRIDE + Qualitative Risk Matrix |
| Static Analysis | SonarQube ⟶ Security Rating: **A** |

---

## 01 ➡️ Scope & System Overview

The Roommies is a production PWA for shared-housing management. This threat model covers the full stack: frontend SPA, backend API, authentication provider, database, external integrations, and infrastructure.

### Architecture Components

- **Frontend** ⟶ React 19 / TypeScript / Vite, hosted on Azure Static Web Apps
- **Backend API** ⟶ Spring Boot 4 / Java 21, hosted on Railway
- **Auth Provider** ⟶ Keycloak on Hetzner VPS (Docker + Caddy + MySQL)
- **Database** ⟶ MySQL 8.4 on Railway
- **External Services** ⟶ Gemini API (AI reports), Web Push (notifications), Resend (email via Keycloak), Sentry (monitoring), Azure Blob (house photos)

---

## 02 ➡️ Data Flow Diagram

![Data Flow Diagram](docs/screenshots/threat-model.png)

### Trust Boundaries

| # | Boundary | Protocol |
|---|----------|----------|
| 1 | Client ↔ Server | HTTPS / WSS (TLS) |
| 2 | Server ↔ External Services | HTTPS (API keys, outbound only) |
| 3 | API ↔ Database | JDBC (private network) |
| 4 | Keycloak VPS | Internet-exposed SSH + HTTPS |

---

## 03 ➡️ STRIDE Framework

| Letter | Category | Question |
|--------|----------|----------|
| **S** | Spoofing | Can someone impersonate a user or system? |
| **T** | Tampering | Can someone modify data in transit or at rest? |
| **R** | Repudiation | Can someone deny an action took place? |
| **I** | Info Disclosure | Can someone access data they shouldn't? |
| **D** | Denial of Service | Can someone disrupt availability? |
| **E** | Elevation of Privilege | Can someone gain unauthorized access levels? |

---

## 04 ➡️ Risk Assessment Matrix

Each threat is assessed on **Likelihood** (how probable) × **Impact** (damage if successful). The combination determines the risk level:

|  | Low Impact | Med Impact | High Impact |
|---|---|---|---|
| **High Likelihood** | MEDIUM | HIGH | CRITICAL |
| **Med Likelihood** | LOW | MEDIUM | HIGH |
| **Low Likelihood** | LOW | LOW | MEDIUM |

---

## 05 ➡️ STRIDE Analysis by Component

### 5.1 Authentication (Keycloak OIDC)

> Trust boundary: Client ↔ Keycloak ↔ Backend. OIDC authorization code flow with PKCE.

| STRIDE | Threat | Inherent Risk | Existing Controls | Residual Risk |
|--------|--------|--------------|-------------------|---------------|
| S | Stolen JWT used to impersonate user | **HIGH** | Short-lived access tokens, refresh token rotation, HTTPS-only, HttpOnly cookies | **LOW** |
| S | Brute-force login credentials | **HIGH** | Keycloak brute-force detection (account lockout), fail2ban on VPS (2,300+ bans blocked), strong password policy | **LOW** |
| T | JWT algorithm confusion attack | **CRITICAL** | Keycloak patched (3 HIGH CVEs addressed), RS256 enforced | **LOW** |
| I | Token leakage via logs or error messages | **MEDIUM** | Sentry sanitization, no token logging in backend | **LOW** |
| E | Role escalation via tampered JWT claims | **CRITICAL** | JWT signature verification, roles from Keycloak realm (not client-editable) | **LOW** |

### 5.2 Backend API (Spring Boot)

> Trust boundary: Client → API. All endpoints require JWT except `/health`.

| STRIDE | Threat | Inherent Risk | Existing Controls | Residual Risk |
|--------|--------|--------------|-------------------|---------------|
| I | IDOR ⟶ access other house's expenses/tasks/messages | **CRITICAL** | Ownership checks on every endpoint (verified in security audit), house membership validation | **LOW** |
| T | Modify expense amounts or task assignments via API manipulation | **HIGH** | `@Valid` + Zod validation (client+server), ownership checks, `@NotBlank`/`@NotNull` constraints | **LOW** |
| D | API flood / resource exhaustion | **HIGH** | Bucket4j rate limiting (50 requests/min per IP), JVM heap capped | **MEDIUM** |
| T | Prompt injection via expense descriptions → AI report manipulation | **MEDIUM** | `sanitizeForPrompt()` strips HTML/newlines/injection phrases, 200-char cap, structural delimiters, role reinforcement | **LOW** |
| R | User denies creating/deleting expense | **MEDIUM** | Audit trail via Sentry + platform logs (no dedicated audit table) | **MEDIUM** |
| E | Regular user accesses SUPER_ADMIN endpoints | **CRITICAL** | Spring Security `@PreAuthorize("hasRole('SUPER_ADMIN')")`, method-level security | **LOW** |

### 5.3 Data at Rest (MySQL + Azure Blob)

> PII: names, emails. Sensitive: messages (encrypted), house photos, expense data.

| STRIDE | Threat | Inherent Risk | Existing Controls | Residual Risk |
|--------|--------|--------------|-------------------|---------------|
| I | Database breach exposes PII + messages | **CRITICAL** | Messages encrypted (AES/GCM), Railway network isolation, all credentials rotated after platform security incident | **MEDIUM** |
| T | Direct DB manipulation (bypassing API) | **HIGH** | Railway private networking, no public DB endpoint, credential management | **LOW** |
| I | Azure Blob photos accessed without authorization | **MEDIUM** | SAS tokens with expiry, API-level access control, keys rotated | **LOW** |
| D | Database corruption or accidental deletion | **HIGH** | Automated daily backups (cron + GitHub Actions), 7-day retention, documented restore procedures | **LOW** |

### 5.4 Frontend (React SPA)

> Trust boundary: served from Azure CDN, executes in user's browser.

| STRIDE | Threat | Inherent Risk | Existing Controls | Residual Risk |
|--------|--------|--------------|-------------------|---------------|
| T | XSS ⟶ inject malicious scripts | **HIGH** | React auto-escaping, CSP headers (script-src, connect-src configured), no `dangerouslySetInnerHTML` | **LOW** |
| S | CSRF ⟶ forged requests from malicious site | **MEDIUM** | HttpOnly cookies with SameSite attribute, CORS restricted to production domain | **LOW** |
| I | Sensitive data in localStorage/sessionStorage | **MEDIUM** | No tokens in localStorage (Keycloak handles via cookies), only UI state (unread indicators) | **LOW** |

### 5.5 Infrastructure (Hetzner VPS)

> Keycloak host. Internet-exposed SSH + HTTPS. Docker containers.

| STRIDE | Threat | Inherent Risk | Existing Controls | Residual Risk |
|--------|--------|--------------|-------------------|---------------|
| S | SSH brute-force → server compromise | **CRITICAL** | fail2ban (2,300+ bans), UFW, Hetzner Cloud Firewall, PermitRootLogin disabled | **LOW** |
| S | SSH credential compromise | **MEDIUM** | Password rotated, fail2ban active ⟶ SSH key auth planned | **LOW** |
| D | Docker container resource exhaustion | **MEDIUM** | Docker memory limits, swap configured | **LOW** |
| E | Container escape → host compromise | **HIGH** | Official Docker images, regular updates, patched CVEs | **MEDIUM** |

### 5.6 Real-time Messaging (STOMP/SockJS)

> WebSocket connection for house chat. Messages encrypted at rest.

| STRIDE | Threat | Inherent Risk | Existing Controls | Residual Risk |
|--------|--------|--------------|-------------------|---------------|
| S | Unauthorized subscription to other house's channel | **HIGH** | WebSocket auth via JWT, subscription topic validation (house membership check) | **LOW** |
| I | Message interception in transit | **HIGH** | WSS (TLS), messages encrypted at rest (AES/GCM) | **LOW** |
| D | WebSocket connection flood | **MEDIUM** | Connection requires valid JWT, Spring WebSocket defaults | **MEDIUM** |

---

## 06 ➡️ Risk Summary

After existing controls, the residual risk profile:

| Risk Level | Count |
|-----------|-------|
| 🔴 Critical | 0 |
| 🟠 High | 0 |
| 🟡 Medium | 4 |
| 🟢 Low | 20 |

### Residual Medium Risks

| # | Threat | Component | Why still Medium | Recommended Mitigation |
|---|--------|-----------|-----------------|----------------------|
| 1 | API flood / DoS | Backend API | Bucket4j is single-instance (in-memory); no WAF/CDN in front of Railway | Cloudflare proxy or Railway DDoS protection; Redis-backed Bucket4j when scaling to multiple instances |
| 2 | Repudiation ⟶ user denies actions | Backend API | No dedicated audit log table; relies on Sentry + platform logs | Add `audit_log` table with (who, what, when, entity_id) for critical actions (expense CRUD, member changes) |
| 3 | Database breach exposes PII | Data at Rest | Messages encrypted, but names/emails are plaintext; platform breach demonstrated real risk | Monitor platform security advisories; consider column-level encryption for emails; ensure backup encryption |
| 4 | Container escape | Infrastructure | Running official images, but no container runtime security (gVisor/Kata) — standard Docker risk | Keep images updated; monitor CVE feeds; consider rootless Docker |

**Assessment:** The application has a strong security posture for its scale. SonarQube rates the codebase Security **A**. All Critical and High inherent risks are mitigated to Low by existing controls. The 4 residual Medium risks are acceptable for the current stage, with clear paths to further reduction.

---

## 07 ➡️ Recommendations (Priority Order)

| Priority | Action | Effort | Addresses |
|----------|--------|--------|-----------|
| **P1** | Audit log table for critical business actions | ~4h | Repudiation risk |
| **P2** | SSH key-based auth (disable password auth) | ~30m | Infra spoofing |
| **P2** | WebSocket connection rate limiting | ~2h | WebSocket DoS |
| **P3** | Redis-backed Bucket4j (multi-instance ready) | ~3h | API DoS at scale |
| **P3** | GDPR data export endpoint (user right to portability) | ~4h | Compliance |

---

*Prepared using STRIDE threat modeling framework with qualitative risk assessment. This is a living document. Review after significant architecture changes or security incidents.*
