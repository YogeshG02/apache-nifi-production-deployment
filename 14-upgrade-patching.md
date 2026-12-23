# 14 - Upgrade and Patching

## Before change

- Read release notes, upgrade guidance and security advisories.
- Verify supported upgrade path and Java compatibility.
- Inventory extensions/NARs and compatibility.
- Export/version-control flows and back up configuration.
- Confirm backup restore is viable.
- Review schema/configuration changes.
- Obtain application and security approvals.

## Execution

Use a non-production environment first. Follow the official upgrade guide for the exact source and target releases. In a cluster, follow the documented rolling/upgrade sequence; do not improvise node order.

## After change

- Verify service, cluster membership and UI/API access.
- Verify all processors/controller services and external connections.
- Run end-to-end file transfer tests.
- Review logs, bulletins, metrics and security scan results.
- Record installed versions and evidence.

Never use an OS package upgrade as a substitute for the Apache NiFi upgrade procedure.
