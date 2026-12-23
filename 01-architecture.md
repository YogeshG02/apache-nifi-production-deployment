# 01 - Architecture

   https://nifi.apache.org/docs/nifi-docs/html/administration-guide.html#why-cluster
   
## Purpose

Define the deployment architecture before installing Apache NiFi. Choose standalone for a small/simple workload or a cluster when availability and horizontal capacity are required.

## Reference topologies

### Standalone
- One NiFi node.
- Suitable for development, pilot, or workloads where a single-node outage is acceptable.
- No cluster coordination is required.
- Back up configuration, flow definition, repositories and security material.

### Three-node cluster
- Three NiFi nodes on separate failure domains where possible.
- External three-member ZooKeeper ensemble for cluster coordination.
- A load balancer or DNS strategy provides a stable user/API endpoint.
- Each node has local FlowFile, Content and Provenance repositories on appropriately sized persistent storage.
- All nodes use compatible NiFi versions and consistent security/identity configuration.

## Linux-to-Windows file transfer

A typical flow is:

`ListFile/FetchFile` (or `GetFile`) -> validation/routing -> optional compression/checksum -> `PutSFTP` or another approved transfer processor -> success/failure handling.

Prefer SFTP or a managed file-transfer endpoint over an unauthenticated network share. If SMB is mandated, validate the selected processor/extension and credential handling for the exact NiFi release. Use a dedicated Windows service account with least privilege.

## Design decisions

Record:
- NiFi version and supported Java runtime
- Node names, IPs, FQDNs and failure domains
- ZooKeeper placement and quorum
- Repository sizing, filesystem and retention
- TLS CA, certificate lifecycle and identity mapping
- AD/LDAP group-to-role mapping
- Ingress/egress firewall paths
- Monitoring, backup, RPO and RTO
- File naming, duplicate handling, retry and archive policy

See `diagrams/` for editable reference diagrams.
