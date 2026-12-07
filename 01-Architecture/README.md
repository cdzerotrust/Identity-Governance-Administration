# 01 — IGA Platform Architecture

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*

---

## 1. Architecture Overview

The Identity Governance and Administration (IGA) platform is deployed within a virtualized cybersecurity lab environment using a layered architecture that separates application delivery, identity governance processing, and database services.

The architecture incorporates defense in depth, least privilege, network exposure reduction, secure communications, and operational resilience.

## 2. Architecture Objectives

- Establish a centralized identity governance platform.
- Protect administrative access through TLS encryption.
- Restrict direct access to backend application services.
- Maintain persistent identity and governance data.
- Support automatic service recovery.
- Establish a foundation for future identity lifecycle automation and access governance.

## 3. Logical Architecture

<img width="1774" height="887" alt="IGA Platform Logical Architecture Diagram" src="https://github.com/user-attachments/assets/f0304247-6637-442e-98cf-3f6ff226227c" />


## 4. Infrastructure Specifications

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE |
| Virtual machine | ubuntu-midpoint |
| Operating system | Ubuntu Server 24.04 LTS |
| Virtual CPUs | 4 |
| Memory | 8 GB |
| Virtual disk | 50 GB |
| Container runtime | Docker |
| Container management | Docker Compose |
| IGA platform | Evolveum midPoint 4.11.1 |
| Database | PostgreSQL 17.12 |
| Reverse proxy | NGINX |
| TLS certificate | RSA 3072-bit self-signed certificate |

## 5. Component Responsibilities

| Component | Architectural Responsibility |
|---|---|
| Proxmox VE | Virtualized infrastructure hosting |
| Ubuntu Server | Operating system and application hosting |
| Docker | Application and database containerization |
| Docker Compose | Service configuration and lifecycle management |
| NGINX | HTTPS termination and reverse proxy services |
| midPoint | Identity governance and administration |
| PostgreSQL | Persistent identity repository and audit data |
| OpenSSL | Certificate generation and cryptographic validation |
| PowerShell | Client-side network and certificate validation |

## 6. Network Communication

| Source | Destination | Port | Purpose |
|---|---|---|---|
| Administrative workstation | NGINX | TCP 443 | Secure application access |
| Administrative workstation | NGINX | TCP 80 | HTTP-to-HTTPS redirection |
| NGINX | midPoint | TCP 8080 | Local reverse proxy communication |
| midPoint | PostgreSQL | TCP 5432 | Database communication |
| Administrative workstation | Ubuntu Server | TCP 22 | SSH administration |

Direct access to the midPoint backend on TCP port 8080 is restricted through loopback binding. Remote isolation was successfully validated from a Windows administrative workstation.

PostgreSQL communicates through the Docker network without a published host port.

TLS terminates at NGINX. Communication between NGINX and the locally hosted midPoint backend uses HTTP.

## 7. Security Architecture

| Security Control | Implementation |
|---|---|
| Transport security | TLS 1.2 and TLS 1.3 |
| Certificate trust | Verified self-signed certificate |
| Backend isolation | Loopback-only application port binding |
| Session protection | HttpOnly, Secure and SameSite=Lax |
| Privileged access | Administrator password hardening |
| Secrets protection | Restricted filesystem permissions |
| Service resilience | Automatic container restart policies |
| Data protection | Restricted local backup archives |
| Backup integrity | SHA-256 checksum verification |

## 8. Future Identity Governance Architecture

The platform is intended to support future integration with enterprise-inspired identity sources and target systems.

Planned capabilities include:

- Active Directory integration and identity correlation.
- Joiner-Mover-Leaver lifecycle management.
- Automated account provisioning and deprovisioning.
- Role-based access control.
- Access certification and entitlement reviews.
- Separation of duties.
- Identity automation and governance reporting.

These capabilities are planned and are not represented as currently implemented.

## 9. Architectural Limitations

- Single-host deployment without high availability.
- Self-signed certificates rather than enterprise-managed PKI.
- TLS termination at the reverse proxy rather than end-to-end TLS.
- Application-level reverse proxy configuration requires further review.
- IPv6 exposure assessment remains outstanding.
- Local backups without encrypted off-host storage.
- Full disaster recovery restoration remains untested.

## 10. Business Value

This architecture establishes a security-hardened foundation for identity governance engineering while supporting future automation, access accountability, operational resilience, and centralized identity administration.

---

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*
