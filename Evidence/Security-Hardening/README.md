# Security Hardening Evidence

**Sentinel Ridge Cybersecurity Labs**

This directory contains supporting evidence demonstrating security hardening, certificate trust troubleshooting, session protection, administrative authentication, and backend network isolation within the IGA lab environment.

## Evidence Register

| Evidence ID | Description |
|---|---|
| MP-03 | Session cookie security validation |
| MP-06 | TLS certificate trust troubleshooting |
| MP-09 | Authenticated administrator dashboard |
| MP-10 | Remote backend port isolation validation |

---

## MP-03 — Session Cookie Security Validation

Validates the implementation of Secure, HttpOnly, and SameSite=Lax session cookie attributes.

The session identifier has been redacted to protect sensitive authentication information.

![Session Cookie Security Validation](MP-03-Session-Cookie-Security-Validation.png)

---

## MP-06 — TLS Certificate Trust Troubleshooting

Documents the initial certificate authority trust error and inspection of the self-signed TLS certificate.

![TLS Certificate Trust Troubleshooting](MP-06-TLS-Certificate-Trust-Troubleshooting.png)

---

## MP-09 — Authenticated Administrator Dashboard

Demonstrates successful administrative authentication and operational access to the midPoint identity governance platform.

![Authenticated Administrator Dashboard](MP-09-MidPoint-Authenticated-Administrator-Dashboard.png)

---

## MP-10 — Remote Backend Port Isolation Validation

Demonstrates restricted direct access to the backend application from the administrative workstation while maintaining HTTPS connectivity through NGINX.

| Port | Purpose | Test Result |
|---|---|---|
| TCP 8080 | Direct backend access | Restricted |
| TCP 443 | HTTPS reverse proxy access | Successful |

![Remote Backend Port Isolation](MP-10-Remote-Backend-Port-Isolation-Validation.png)

---

## Business Value

These controls support:

- Reduced application attack surface
- Protected administrative communications
- Improved session security
- Controlled application access
- Security control validation and evidence collection

## Validation Scope

These results demonstrate security controls within a simulated enterprise lab. They do not constitute a comprehensive production security assessment.

---

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*
