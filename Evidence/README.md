# Master Evidence Register

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*

---

## 1. Purpose

This evidence register provides centralized traceability for the deployment, security hardening, backup integrity, and operational resilience of the Identity Governance and Administration (IGA) platform.

All evidence was collected through hands-on implementation and security control validation within an independent cybersecurity engineering lab.

## 2. Evidence Navigation

| Evidence Category | Screenshots | Documentation |
|---|---:|---|
| Infrastructure Deployment | 2 | [View Evidence](Infrastructure-Deployment/README.md) |
| Security Hardening | 4 | [View Evidence](Security-Hardening/README.md) |
| Backup, Recovery and Resilience | 3 | [View Evidence](Backup-Recovery-Resilience/README.md) |
| **Total** | **9** | **Phase 1** |

## 3. Master Evidence Inventory

| Evidence ID | Description | Supporting Evidence |
|---|---|---|
| MP-01 | Initial midPoint HTTP login | [View Screenshot](Infrastructure-Deployment/MP-01-MidPoint-Initial-HTTP-Login.png) |
| MP-02 | Initial NGINX web server validation | [View Screenshot](Infrastructure-Deployment/MP-02-NGINX-Initial-Web-Server-Validation.png) |
| MP-03 | Session cookie security validation | [View Screenshot](Security-Hardening/MP-03-Session-Cookie-Security-Validation.png) |
| MP-06 | TLS certificate trust troubleshooting | [View Screenshot](Security-Hardening/MP-06-TLS-Certificate-Trust-Troubleshooting.png) |
| MP-07 | PostgreSQL backup catalog validation | [View Screenshot](Backup-Recovery-Resilience/MP-07-PostgreSQL-Backup-Validation.png) |
| MP-08 | Post-reboot automatic service recovery | [View Screenshot](Backup-Recovery-Resilience/MP-08-Post-Reboot-Automatic-Service-Recovery.png) |
| MP-09 | Authenticated administrator dashboard | [View Screenshot](Security-Hardening/MP-09-MidPoint-Authenticated-Administrator-Dashboard.png) |
| MP-10 | Remote backend port isolation validation | [View Screenshot](Security-Hardening/MP-10-Remote-Backend-Port-Isolation-Validation.png) |
| MP-11 | SHA-256 backup integrity verification | [View Screenshot](Backup-Recovery-Resilience/MP-11-Backup-SHA256-Integrity-Verification.png) |

## 4. Security Control Traceability

| Security Control | Supporting Evidence | Validation Status |
|---|---|---|
| Initial application availability | MP-01 | Passed |
| NGINX web server availability | MP-02 | Passed |
| HTTPS application response | MP-03 | Passed |
| HttpOnly session cookie | MP-03 | Passed |
| Secure session cookie | MP-03 | Passed |
| SameSite=Lax session cookie | MP-03 | Passed |
| Certificate trust troubleshooting | MP-06 | Documented |
| PostgreSQL backup catalog readability | MP-07 | Passed |
| Automatic container recovery | MP-08 | Passed |
| Post-reboot application health | MP-08 | Passed |
| Administrator authentication | MP-09 | Passed |
| Backend loopback binding | MP-08 | Passed |
| Remote TCP 8080 restriction | MP-10 | Passed |
| Remote TCP 443 connectivity | MP-10 | Passed |
| Backup SHA-256 integrity | MP-11 | Passed |

## 5. Security Assurance Summary

| Security Domain | Demonstrated Capability |
|---|---|
| Confidentiality | TLS encryption and session protection |
| Integrity | Certificate and backup integrity validation |
| Availability | Automatic application and database recovery |
| Authentication | Successful administrator access |
| Network Security | Backend service isolation |
| PKI | Certificate inspection and trust troubleshooting |
| Operational Resilience | Post-reboot service validation |
| Governance | Evidence management and control traceability |

## 6. Evidence Collection Methods

Evidence was collected using the following tools and technologies:

- Windows PowerShell
- Linux command-line utilities
- OpenSSL
- Browser certificate inspection
- Docker Compose
- PostgreSQL backup utilities
- HTTP response header inspection
- TCP connectivity testing
- SHA-256 checksum verification

## 7. Evidence Handling and Confidentiality

Supporting evidence is reviewed before public publication.

Sensitive information excluded from publication includes:

- Passwords and credentials
- Private cryptographic keys
- Active session identifiers
- Environment secrets
- Database backup archives
- Application encryption keystores
- Publicly routable infrastructure addresses

Evidence identifiers are preserved to maintain traceability. MP-04 and MP-05 are not included as published screenshots; certificate integrity comparisons are retained in the implementation records.

## 8. Validation Limitations

The published evidence demonstrates specific security controls within the lab environment.

It does not constitute:

- Independent security certification
- Comprehensive vulnerability assessment
- Production readiness approval
- Full disaster recovery validation
- Enterprise-scale identity governance validation

Backup integrity has been verified, but full restoration remains outstanding.

Network isolation was validated from the administrative workstation and does not establish isolation across every possible network path.

## 9. Future Evidence Collection

Additional evidence will be incorporated as the following capabilities are implemented:

- Directory integration and identity correlation
- Joiner-Mover-Leaver lifecycle management
- Automated provisioning and deprovisioning
- Role-based access control
- Access certification
- Separation of duties
- Identity automation and governance reporting

## 10. Evidence Collection Status

| Project Phase | Status |
|---|---|
| Phase 1 — Infrastructure and Security Hardening | Complete |
| Phase 2 — Directory Integration | Planned |
| Phase 3 — Identity Lifecycle Management | Planned |
| Phase 4 — Access Governance | Planned |
| Phase 5 — Identity Automation | Planned |

---

[Return to Project Overview](../README.md)

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*
