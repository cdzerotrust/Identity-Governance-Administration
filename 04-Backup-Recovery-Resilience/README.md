# 04 — Backup, Recovery and Operational Resilience

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*

---

## 1. Executive Summary

Backup, recovery, and operational resilience controls were implemented to protect the Identity Governance and Administration (IGA) platform against data loss, configuration loss, and service interruptions.

The implementation focused on database protection, application configuration preservation, cryptographic material protection, backup integrity verification, and automatic service recovery following a server reboot.

## 2. Business Objectives

- Protect identity and governance information.
- Reduce the impact of infrastructure failures.
- Preserve application configurations and cryptographic material.
- Support future disaster recovery operations.
- Reduce manual intervention following system restarts.
- Establish evidence of backup integrity.
- Support business continuity and operational availability.

## 3. Backup Architecture

Three complementary backup archives were created to preserve critical components of the IGA environment.

| Backup Artifact | Protected Resources |
|---|---|
| midpoint-baseline.dump | PostgreSQL identity repository and audit data |
| midpoint-config-tls.tar.gz | Deployment configuration, environment variables, NGINX configuration and TLS material |
| midpoint-home.tar.gz | Application configuration, keystore and supporting application data |
| SHA256SUMS | Backup integrity verification manifest |

Together, these artifacts establish a baseline recovery package for the deployed environment.

## 4. PostgreSQL Database Backup

A logical database backup was created using the PostgreSQL pg_dump utility.

| Backup Property | Configuration |
|---|---|
| Database | midpoint |
| Database version | PostgreSQL 17.12 |
| Backup utility | pg_dump |
| Archive format | CUSTOM |
| Compression | gzip |
| Backup size | 851 KB |
| Catalog entries | 1,193 |
| Backup date | December 6, 2026 |
| File permissions | 600 |

The PostgreSQL custom archive format supports flexible restoration operations through the pg_restore utility.

## 5. Database Backup Validation

The database backup catalog was inspected using pg_restore.

### Validation Command

```bash
sudo docker compose exec -T midpoint_data pg_restore -l < ~/midpoint/backups/midpoint-baseline.dump | head -20
```

### Observed Results

```text
dbname: midpoint
TOC Entries: 1193
Compression: gzip
Dump Version: 1.16-0
Format: CUSTOM
Dumped from database version: 17.12
Dumped by pg_dump version: 17.12
```

The archive catalog was successfully accessed and inspected.

This validation confirmed catalog readability but did not constitute a complete database restoration test.

## 6. Configuration and TLS Backup

A compressed archive was created to preserve critical deployment and security configurations.

Protected resources included:

- Docker Compose configuration.
- Database environment variables.
- NGINX reverse proxy configuration.
- TLS server certificate.
- TLS private key.

The archive inventory was inspected to confirm the presence of the expected files.

Because this archive contains credentials and private cryptographic material, it is classified as sensitive and excluded from public repository publication.

## 7. Application Home Backup

The midPoint application home directory was archived to preserve application-specific configuration and supporting data.

Protected resources included:

- Application configuration.
- Encryption keystore.
- Keystore password file.
- Connector directories.
- Custom schema directories.
- Application libraries.
- Supporting application data.

The archive was successfully created and its contents inspected.

Preserving the encryption keystore is particularly important because restoring encrypted application data may require the original cryptographic keys.

## 8. Backup Access Protection

Linux discretionary access controls were applied to restrict access to backup resources.

| Resource | Permission Mode | Security Purpose |
|---|---|---|
| Backup directory | 700 | Restrict directory access to its owner |
| Database backup | 600 | Restrict backup file access |
| Configuration and TLS archive | 600 | Protect sensitive configuration and private keys |
| Application home archive | 600 | Protect application configuration and keystore |
| Integrity manifest | 600 | Restrict access to checksum records |

These controls reduce unauthorized filesystem access but do not provide encryption at rest.

## 9. Backup Integrity Verification

SHA-256 checksums were generated for all three backup archives.

### Validation Command

```bash
cd ~/midpoint/backups && sudo sha256sum -c SHA256SUMS
```

### Observed Results

```text
midpoint-baseline.dump: OK
midpoint-config-tls.tar.gz: OK
midpoint-home.tar.gz: OK
```

All three backup archives successfully matched their recorded SHA-256 checksums.

Integrity verification was also performed following the infrastructure reboot.

Checksum validation confirms that the files match the recorded baseline. It does not independently establish recoverability or protect against an attacker who can modify both the archives and checksum manifest.

## 10. Automatic Service Recovery

Docker restart policies were configured to support automatic recovery of persistent application services.

| Container Service | Restart Policy |
|---|---|
| midpoint_server | unless-stopped |
| midpoint_data | unless-stopped |
| data_init | no |

The application and database services were configured to restart automatically unless explicitly stopped.

The repository initialization container retained its non-restarting policy because it performs a one-time initialization function.

## 11. Post-Reboot Validation

A controlled Ubuntu Server reboot was performed to assess infrastructure recovery.

| Validation Activity | Observed Result |
|---|---|
| SSH administrative connectivity | Restored |
| PostgreSQL container | Running |
| midPoint application container | Running and healthy |
| Repository initialization container | Exited with code 0 |
| Backend loopback binding | Preserved |
| HTTPS application availability | HTTP 200 |
| Backup integrity verification | All three archives passed |

The application and database containers recovered without requiring manual container startup.

This demonstrates automatic service recovery following a controlled reboot, rather than recovery from complete infrastructure loss.

## 12. Security and Governance Control Mapping

| Implemented Control | Security Principle | Business Value |
|---|---|---|
| Database backup | Availability | Supports identity data recovery |
| Configuration backup | Recoverability | Preserves deployment settings |
| Keystore preservation | Data protection | Supports recovery of encrypted application data |
| Restricted file permissions | Confidentiality | Reduces unauthorized backup access |
| SHA-256 verification | Integrity | Detects changes relative to the recorded baseline |
| Automatic restart policies | Availability | Reduces manual recovery effort |
| Post-reboot validation | Operational assurance | Demonstrates service recovery capability |

## 13. Recovery Readiness Assessment

| Recovery Capability | Status |
|---|---|
| Database backup creation | Completed |
| Database archive catalog inspection | Completed |
| Configuration backup | Completed |
| Application home backup | Completed |
| Backup integrity verification | Passed |
| Automatic service recovery | Validated |
| Full database restoration | Planned |
| Full application restoration | Planned |
| Encrypted off-host backups | Planned |
| Disaster recovery exercise | Planned |
| Recovery Time Objective (RTO) | Not established |
| Recovery Point Objective (RPO) | Not established |

## 14. Residual Risks and Future Improvements

- Backup archives remain on the same virtual machine as the application.
- Backup archives are not encrypted at rest.
- Full restoration testing remains outstanding.
- Automated backup scheduling and retention policies have not been implemented.
- Backup consistency across the database and application archives has not been established through restoration testing.
- Immutable or offline backup storage has not been implemented.
- Recovery time and recovery point objectives have not been formally established.
- High availability and infrastructure failover remain outside the current implementation scope.

## 15. Engineering Skills Demonstrated

- PostgreSQL database backup administration.
- Linux archive creation and inspection.
- Cryptographic integrity verification.
- Sensitive configuration protection.
- Application keystore preservation.
- Docker restart policy management.
- Infrastructure recovery validation.
- Business continuity and disaster recovery fundamentals.
- Evidence-based security assurance.

## 16. Business Value

The implemented controls establish a foundational backup and operational resilience capability for the identity governance platform.

Protecting identity repositories, application configurations, and cryptographic material supports future recovery operations while automatic service recovery reduces dependence on manual intervention following routine infrastructure restarts.

## 17. Implementation Status

**Baseline backup creation:** Completed

**Backup integrity validation:** Passed

**Automatic service recovery:** Validated

**Full disaster recovery readiness:** Not yet established

---

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*
