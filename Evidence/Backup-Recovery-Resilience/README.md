# Backup, Recovery and Resilience Evidence

**Sentinel Ridge Cybersecurity Labs**

This directory contains supporting evidence demonstrating database backup validation, automated service recovery, and cryptographic backup integrity verification within the IGA lab environment.

## Evidence Register

| Evidence ID | Description |
|---|---|
| MP-07 | PostgreSQL backup catalog validation |
| MP-08 | Post-reboot automatic service recovery |
| MP-11 | SHA-256 backup integrity verification |

---

## MP-07 — PostgreSQL Backup Validation

Demonstrates successful inspection of the PostgreSQL database backup archive.

| Attribute | Result |
|---|---|
| Database | midpoint |
| PostgreSQL version | 17.12 |
| Backup format | CUSTOM |
| Compression | gzip |
| Table of contents entries | 1,193 |
| Catalog validation | Successful |

![PostgreSQL Backup Validation](MP-07-PostgreSQL-Backup-Validation.png)

---

## MP-08 — Post-Reboot Automatic Service Recovery

Demonstrates automatic recovery of the application and database containers following a server reboot.

| Component | Status |
|---|---|
| PostgreSQL | Running |
| midPoint | Running and healthy |
| Database initialization container | Exited successfully |
| Backend port binding | Loopback only |

![Automatic Service Recovery](MP-08-Post-Reboot-Automatic-Service-Recovery.png)

---

## MP-11 — Backup SHA-256 Integrity Verification

Demonstrates successful cryptographic checksum verification of all three baseline backup archives.

| Backup Archive | Integrity Result |
|---|---|
| midpoint-baseline.dump | PASS |
| midpoint-config-tls.tar.gz | PASS |
| midpoint-home.tar.gz | PASS |

![Backup Integrity Verification](MP-11-Backup-SHA256-Integrity-Verification.png)

---

## Business Value

These controls support:

- Operational resilience
- Disaster recovery preparedness
- Identity repository protection
- Configuration preservation
- Backup integrity assurance
- Reduced manual service recovery effort
- Security audit readiness

## Validation Limitations

- A complete database restoration has not been tested.
- Backups are currently stored locally.
- Off-host backup storage remains a future enhancement.
- Recovery Time Objective (RTO) and Recovery Point Objective (RPO) have not been formally established.
- Checksum verification confirms consistency with the recorded hashes, not independent proof of authenticity.

---

**Sentinel Ridge Cybersecurity Labs**

*Engineering Security. Governing Risk. Protecting Identity.*
