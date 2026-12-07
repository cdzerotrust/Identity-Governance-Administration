# 03 — Security Hardening

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*

---

## 1. Executive Summary

Following the successful deployment of Evolveum midPoint, security hardening activities were performed to protect administrative access, reduce network exposure, secure application sessions, protect cryptographic material, and strengthen the underlying identity governance infrastructure.

Security controls were validated through Linux command-line utilities, Windows PowerShell, browser-based testing, and application response analysis.

## 2. Security Objectives

- Protect identity information and administrative credentials.
- Reduce the application attack surface.
- Establish trusted encrypted communications.
- Prevent direct remote access to backend application services.
- Strengthen application session security.
- Protect sensitive configuration and cryptographic material.
- Establish evidence-based security control validation.

## 3. Initial Security Assessment

| Initial Condition | Security Concern |
|---|---|
| HTTP application access | Unencrypted communications |
| Remotely accessible TCP 8080 | Direct backend exposure |
| No trusted TLS certificate | Server identity verification unavailable |
| Default administrator credentials | Privileged account compromise |
| Missing Secure cookie attribute | Potential session exposure over HTTP |
| Missing explicit SameSite attribute | Reduced cross-site request protection |

## 4. Reverse Proxy Engineering

NGINX was deployed as a reverse proxy between the administrative workstation and the midPoint application.

### Implemented Controls

- HTTPS listener on TCP port 443.
- HTTP-to-HTTPS redirection.
- TLS termination.
- Local backend communication.
- HTTPS application redirect remediation.
- Session cookie security enforcement.

The reverse proxy provides a centralized point for enforcing client-facing transport and session security controls.

## 5. PKI and TLS Security

A self-signed X.509 server certificate was generated using OpenSSL.

| Certificate Property | Configuration |
|---|---|
| Cryptographic algorithm | RSA |
| Key length | 3072 bits |
| Signature hash algorithm | SHA-256 |
| Validity period | 365 days |
| Common name | ubuntu-midpoint |
| Organization | Sentinel Ridge Cybersecurity Labs |
| Subject Alternative Name | DNS hostname and IPv4 address |
| Extended key usage | Server Authentication |
| Supported TLS versions | TLS 1.2 and TLS 1.3 |

Certificate and private key correspondence was validated by comparing public key hashes.

The private key was protected using restricted filesystem permissions.

## 6. Certificate Trust Remediation

The initial HTTPS connection generated the following browser certificate trust error:

`NET::ERR_CERT_AUTHORITY_INVALID`

The certificate was self-signed and was not initially trusted by the Windows administrative workstation.

### Remediation Procedure

1. Validate certificate properties on the Linux server.
2. Transfer the public certificate using SCP.
3. Calculate SHA-256 file hashes on Linux and Windows.
4. Confirm that both file hashes match.
5. Verify the certificate thumbprint.
6. Import the verified certificate into the Windows current-user trusted root certificate store.
7. Validate browser access to the HTTPS application.

### Security Outcome

Trusted HTTPS application access was established within the lab environment without requiring a permanent browser security exception.

The private key was not transferred to the Windows workstation.

This implementation represents manually established lab certificate trust rather than enterprise-managed PKI.

## 7. HTTPS Redirect Remediation

During reverse proxy validation, midPoint returned application redirects using HTTP despite the initial client connection using HTTPS.

NGINX redirect rewriting was configured to correct the client-facing redirect destination.

Subsequent application testing confirmed:

- HTTPS redirect destinations.
- Successful navigation to the application login page.
- Final HTTP response status of 200.
- Certificate verification without disabling TLS validation.

An initial redirect-following test exceeded the maximum redirect limit because the test did not maintain application session cookies. A subsequent cookie-enabled request successfully reached the login page.

Application-native reverse proxy awareness remains an area for further improvement.

## 8. Application Session Security

NGINX was configured to enforce additional session cookie security attributes.

The following session cookie attributes were successfully validated:

| Attribute | Security Purpose |
|---|---|
| HttpOnly | Restricts JavaScript access to the session cookie |
| Secure | Restricts cookie transmission to secure connections |
| SameSite=Lax | Reduces exposure to certain cross-site request attacks |
| Path=/midpoint | Limits the cookie's applicable URL path |

### Sanitized Validation Output

```text
Set-Cookie: JSESSIONID=REDACTED; Path=/midpoint; HttpOnly; Secure; SameSite=Lax
```

Session identifiers were redacted from supporting evidence.

These controls reduce session-related risks but do not eliminate all session hijacking, cross-site scripting, or cross-site request forgery risks.

## 9. Backend Network Isolation

The midPoint container port publication was changed from unrestricted host binding to loopback-only binding.

```text
127.0.0.1:8080 -> 8080/tcp
```

This configuration allows the locally hosted NGINX reverse proxy to communicate with midPoint while restricting direct remote access through the host's published application port.

### Network Validation Results

| Test | Expected Result | Observed Result |
|---|---|---|
| Remote TCP 8080 | Unavailable | Passed |
| Remote TCP 443 | Available | Passed |
| HTTPS application request | HTTP 200 | Passed |

Testing was performed from a Windows administrative workstation using PowerShell and from the Ubuntu server using curl.

## 10. Filesystem and Credential Protection

| Protected Resource | Permission Mode |
|---|---|
| Database environment file | 600 |
| NGINX TLS private key | 600 |
| NGINX TLS directory | 700 |
| Local backup directory | 700 |
| Backup archives | 600 |

Database credentials were randomly generated, and administrator password hardening was performed.

Sensitive files were excluded from public repository documentation.

## 11. Security Control Mapping

| Security Control | Security Principle | Business Value |
|---|---|---|
| TLS encryption | Confidentiality | Protects identity information in transit |
| Certificate validation | Authenticity and integrity | Reduces server impersonation risk |
| Backend isolation | Attack surface reduction | Restricts direct application exposure |
| Session cookie hardening | Defense in depth | Reduces session-related risks |
| Restricted file permissions | Least privilege | Protects sensitive information |
| Administrator password hardening | Privileged access security | Reduces unauthorized administrative access |
| Security validation | Assurance | Provides evidence of control effectiveness |

## 12. Tools and Technologies

- NGINX
- OpenSSL
- Docker Compose
- Linux filesystem permissions
- Windows PowerShell
- Secure Copy Protocol
- Windows Certificate Store
- curl
- SHA-256 hashing
- Browser certificate inspection

## 13. Residual Risks and Future Improvements

- Replace manually trusted self-signed certificates with managed PKI.
- Review application-native reverse proxy configuration and trusted forwarded headers.
- Assess IPv6 network exposure.
- Implement SSH key-based authentication.
- Evaluate centralized secrets management.
- Assess outstanding operating system updates.
- Perform comprehensive vulnerability assessments.
- Establish periodic certificate renewal procedures.

## 14. Security Hardening Status

**Baseline security hardening:** Completed

**Client-facing HTTPS:** Validated

**Backend network isolation:** Validated from the administrative workstation

**Session cookie security:** Validated

**Production security readiness:** Not assessed

---

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*
