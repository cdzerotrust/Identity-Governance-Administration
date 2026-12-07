# Identity Governance and Administration (IGA)

### Sentinel Ridge Cybersecurity Labs

*Engineering Security. Governing Risk. Protecting Identity.*

---

## Project Overview

This enterprise-inspired cybersecurity engineering project explores the design, deployment, security hardening, integration, and operation of an Identity Governance and Administration (IGA) platform using Evolveum midPoint.

The project focuses on securing and governing identities throughout their organizational lifecycle while supporting least privilege, operational resilience, regulatory compliance objectives, and automated access management.

## Business Objectives

- Centralize identity governance and administration.
- Automate Joiner-Mover-Leaver processes.
- Reduce excessive and unauthorized access.
- Implement role-based access control (RBAC).
- Support access certification and entitlement reviews.
- Enforce separation of duties (SoD).
- Improve identity auditability and accountability.
- Establish secure and resilient identity infrastructure.

## Technology Stack

| Technology | Purpose |
|---|---|
| Proxmox VE | Virtualization infrastructure |
| Ubuntu Server | Linux operating system |
| Evolveum midPoint 4.11.1 | Identity governance platform |
| PostgreSQL 17 | Identity repository and database |
| Docker | Containerized application deployment |
| Docker Compose | Container orchestration |
| NGINX | HTTPS reverse proxy |
| OpenSSL | Certificate generation and validation |
| PowerShell | Security validation and future automation |
| Active Directory | Planned directory integration |

## Project Roadmap

| Phase | Engineering Focus | Status |
|---|---|---|
| 01 | Infrastructure Deployment and Security Hardening | Completed with limitations |
| 02 | Directory Integration and Identity Correlation | Planned |
| 03 | Identity Lifecycle Management and Provisioning | Planned |
| 04 | RBAC, Access Certification and Separation of Duties | Planned |
| 05 | Identity Automation and Governance Reporting | Planned |

## Phase 1 — Infrastructure Deployment and Security Hardening

The foundational IGA infrastructure has been deployed and hardened within a controlled cybersecurity lab environment.

### Implemented Security Controls

- TLS-encrypted application access.
- RSA 3072-bit self-signed server certificate.
- Certificate integrity and trust validation.
- NGINX reverse proxy implementation.
- HTTPS redirect remediation.
- Backend service isolation through loopback binding.
- HttpOnly, Secure and SameSite session cookie attributes.
- Administrator password hardening.
- Restricted configuration and private key permissions.
- Automatic container restart policies.
- Database and application configuration backups.
- SHA-256 backup integrity verification.

### Security Validation Results

| Validation | Result |
|---|---|
| HTTPS application response | HTTP 200 — Passed |
| Direct backend access from Windows — TCP 8080 | Unavailable — Passed |
| HTTPS connectivity — TCP 443 | Available — Passed |
| Session cookie security | Passed |
| PostgreSQL backup catalog validation | Passed |
| Backup archive inventory validation | Passed |
| SHA-256 backup integrity verification | Passed |
| Automatic container recovery following reboot | Passed |
| Post-reboot HTTPS availability | Passed |
| Administrator authentication | Confirmed |

## Security Engineering Principles

This project incorporates the following cybersecurity principles:

- Defense in Depth
- Principle of Least Privilege
- Identity-Centric Security
- Attack Surface Reduction
- Confidentiality, Integrity and Availability
- Operational Resilience
- Risk-Based Security Governance
- Security Control Validation

## Repository Organization

Technical documentation will be organized into dedicated engineering sections covering architecture, infrastructure deployment, platform configuration, reverse proxy engineering, PKI and TLS security, application security, backup and recovery, identity lifecycle management, access governance, and automation.

Supporting screenshots and validation records will be maintained in a centralized evidence directory.

## Known Limitations and Future Improvements

- Full backup restoration testing remains outstanding.
- Encrypted off-host backup storage is planned.
- IPv6 exposure requires further assessment.
- Application-level reverse proxy configuration requires further review.
- Outstanding operating system updates require assessment.
- Directory integration and governance workflows remain planned.

The current implementation is a controlled lab deployment and does not represent a production-certified IGA environment.

## Security and Confidentiality

This public repository contains sanitized technical documentation and supporting evidence.

Passwords, private keys, environment secrets, session tokens, encryption keystores, and database backup archives are excluded from publication.

## Author

**Chris Davis**

Sentinel Ridge Cybersecurity Labs

*Engineering Security. Governing Risk. Protecting Identity.*
