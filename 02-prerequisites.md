# 02 - Prerequisites

## Platform

Confirm the operating system release, CPU architecture, kernel, filesystem, storage performance and supported Java version for the selected NiFi release. Do not assume a Java version from an older installation guide.

## Capacity planning

Size CPU, memory, disk throughput and capacity from measured peak throughput and FlowFile characteristics. Keep repository paths on persistent storage. Avoid placing high-I/O repositories on a slow shared filesystem unless the design has been tested and is supported.

Plan separate paths where practical:
- `flowfile_repository`
- `content_repository`
- `provenance_repository`
- NiFi logs and application installation

Reserve space for OS, logs, temporary files and upgrade rollback. Alert on filesystem usage and inode exhaustion.

## Accounts and access

- Dedicated non-login service account (example: `nifi`)
- Root/sudo access for installation and service setup
- Read access to certificates and truststores; private-key access restricted to NiFi
- AD/LDAP bind identity with minimum directory read permissions
- Dedicated Windows destination service account

## Network

Obtain approved DNS records and firewall paths before installation. Include node-to-node, ZooKeeper, user/API, load balancer, LDAP/LDAPS, monitoring and destination transfer paths as applicable.

## Software staging

Stage the signed/checksummed Apache NiFi distribution and any required extensions in an approved repository. Verify checksums/signatures using Apache-published instructions. Do not install arbitrary third-party NARs in production.

## Pre-install checklist

- [ ] Release and Java compatibility confirmed
- [ ] Hostnames resolve consistently forward/reverse where required
- [ ] NTP/time synchronization healthy
- [ ] Storage mounted and permissions tested
- [ ] Certificates and CA chain approved
- [ ] Firewall approvals completed
- [ ] AD groups and service identity confirmed
- [ ] Backup target and restore procedure agreed
