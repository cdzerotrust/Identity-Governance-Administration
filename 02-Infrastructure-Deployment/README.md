# 02 — Infrastructure Deployment

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*

---

## 1. Project Overview

This phase documents the deployment of the foundational infrastructure supporting the Identity Governance and Administration (IGA) platform using Evolveum midPoint.

The deployment establishes a dedicated, containerized identity governance environment designed to support future directory integration, identity lifecycle automation, access governance, and security operations.

## 2. Deployment Objectives

- Establish dedicated virtualized infrastructure.
- Deploy a Linux-based application environment.
- Implement containerized application and database services.
- Establish persistent application and database storage.
- Protect database credentials.
- Validate application availability and service health.
- Prepare the environment for subsequent security hardening.

## 3. Virtual Machine Configuration

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE |
| Virtual machine ID | 102 |
| Hostname | ubuntu-midpoint |
| Operating system | Ubuntu Server 24.04.3 LTS |
| Processor | 4 vCPUs |
| Memory | 8 GB |
| Storage | 50 GB |
| Network | Bridged virtual network |
| IP assignment | Static IPv4 |
| Remote administration | OpenSSH |
| Guest integration | QEMU Guest Agent |

## 4. Operating System Preparation

The Ubuntu Server environment was prepared through the following activities:

- Operating system package updates.
- Hostname configuration and validation.
- Static network configuration.
- SSH connectivity validation.
- QEMU Guest Agent installation and service validation.
- Docker and Docker Compose availability verification.

Outstanding package updates remain subject to further assessment.

## 5. Containerized Deployment

Docker Compose was used to define and manage the application infrastructure.

| Service | Container Image | Responsibility |
|---|---|---|
| midpoint_server | evolveum/midpoint:4.11.1 | Identity governance application |
| midpoint_data | postgres:17 | Persistent identity database |
| data_init | evolveum/midpoint:4.11.1 | Database repository initialization |

The midPoint application version was explicitly selected rather than relying on the latest image tag.

PostgreSQL was deployed using a major-version image tag. The observed database version was PostgreSQL 17.12.

## 6. Persistent Storage

Dedicated Docker volumes were established to preserve application configuration and database information independently of container replacement.

| Volume | Purpose |
|---|---|
| midpoint_home | Application configuration, keystore and supporting data |
| midpoint_data | PostgreSQL database storage |

Persistent storage supports application maintenance and container lifecycle management but does not replace independent backups.

## 7. Credential Protection

Database credentials were generated using OpenSSL and stored in a restricted environment file.

Implemented safeguards included:

- Randomly generated database password.
- Environment variable substitution.
- Restricted environment file permissions.
- Removal of the vendor template's predefined database password.
- Exclusion of sensitive configuration files from public documentation.

The environment file was configured with Linux permission mode 600.

This restricts ordinary filesystem access to the file owner but does not prevent privileged administrators or Docker administrators from accessing runtime secrets.

## 8. Deployment Validation

| Validation Activity | Result |
|---|---|
| SSH connectivity | Passed |
| QEMU Guest Agent service | Active |
| Docker service | Active |
| Docker Compose configuration validation | Passed |
| Container image retrieval | Passed |
| PostgreSQL service startup | Passed |
| Repository initialization container | Exited successfully |
| midPoint container health | Healthy |
| Initial application login page | Accessible |

## 9. Initial Security Baseline

During initial deployment, midPoint was accessible through HTTP on TCP port 8080.

This configuration was used to establish application availability before implementing additional security controls.

The initial configuration exposed the following security concerns:

- Unencrypted client-to-application communication.
- Direct network access to the application backend.
- Absence of trusted HTTPS access.
- Need for privileged account hardening.
- Need for backup and recovery controls.

These concerns were addressed through subsequent security hardening activities.

## 10. Engineering Skills Demonstrated

- Virtual machine provisioning.
- Linux system administration.
- Network configuration.
- Container deployment and management.
- YAML configuration management.
- PostgreSQL deployment.
- Credential protection.
- Persistent storage management.
- Application health validation.
- Infrastructure troubleshooting.

## 11. Business Value

The deployment establishes a centralized identity governance foundation capable of supporting future identity lifecycle management, access accountability, automated provisioning, and governance reporting.

Containerization improves deployment consistency and simplifies application lifecycle management.

## 12. Deployment Limitations

- Single-host infrastructure without high availability.
- No enterprise secrets management platform.
- PostgreSQL image not pinned to an immutable digest.
- No production-scale performance testing.
- Directory integrations and identity governance workflows remain planned.

## 13. Deployment Status

**Infrastructure deployment: Completed**

**Application health: Validated**

**Environment classification: Independent cybersecurity engineering lab**

---

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*
