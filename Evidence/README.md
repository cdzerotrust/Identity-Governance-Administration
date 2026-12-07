# Master Evidence Register

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*

---

## 1. Purpose

This evidence register provides supporting documentation for the deployment, security hardening, backup integrity, and operational resilience of the Identity Governance and Administration (IGA) platform.

Evidence was collected during hands-on implementation and security control validation within an independent cybersecurity engineering lab.

## 2. Evidence Register

| Evidence ID | Evidence Description | Control Domain |
|---|---|---|
| MP-01 | Initial midPoint HTTP Login | Infrastructure Deployment |
| MP-02 | NGINX Initial Web Server Validation | Infrastructure Deployment |
| MP-03 | Session Cookie Security Validation | Application Security |
| MP-06 | Secure midPoint Login and Certificate Inspection | PKI and TLS Security |
| MP-07 | PostgreSQL Backup Catalog Validation | Backup and Recovery |
| MP-08 | Post-Reboot Automatic Service Recovery | Operational Resilience |
| MP-10 | Backend Port Isolation and HTTPS Connectivity | Network Security |
| MP-11 | SHA-256 Backup Integrity Verification | Data Integrity |

## 3. Security Control Traceability

| Security Control | Supporting Evidence |
|---|---|
| Initial application availability | MP-01 |
| NGINX web server availability | MP-02 |
| HTTPS application response | MP-03 |
| HttpOnly cookie attribute | MP-03 |
| Secure cookie attribute | MP-03 |
| SameSite cookie attribute | MP-03 |
| Certificate trust remediation | MP-06 |
| PostgreSQL backup catalog readability | MP-07 |
| Automatic container recovery | MP-08 |
| Application health following reboot | MP-08 |
| Backend loopback binding | MP-08, MP-10 |
| Remote TCP 8080 restriction | MP-10 |
| Remote TCP 443 availability | MP-10 |
| Backup integrity verification | MP-11 |

## 4. Evidence Collection Methods

Evidence was collected using:

- Windows PowerShell.
- Linux command-line utilities.
- Browser certificate inspection.
- Docker Compose service status.
- PostgreSQL backup utilities.
- HTTP response header inspection.
- TCP connectivity testing.
- SHA-256 checksum verification.

## 5. Evidence Handling and Confidentiality

Supporting evidence is reviewed before public publication to prevent unauthorized disclosure of sensitive information.

Excluded information includes:

- Passwords and credentials.
- Private cryptographic keys.
- Active session identifiers.
- Environment secrets.
- Database backup archives.
- Application encryption keystores.
- Publicly routable infrastructure addresses.

Evidence identifiers are maintained for traceability throughout the project lifecycle.

## 6. Evidence Limitations

The collected evidence demonstrates specific implementation and validation activities within the lab environment.

It does not constitute independent security certification, comprehensive vulnerability assessment, production readiness approval, or full disaster recovery validation.

Additional evidence will be incorporated as directory integration, identity lifecycle management, access governance, and automation capabilities are implemented.

---

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*
