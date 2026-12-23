# Apache NiFi Production Deployment

Production deployment starter kit for Apache NiFi on Linux. It includes deployment documentation, Mermaid diagrams, configuration templates, systemd units, monitoring examples, and operational scripts.

## Scope

- Standalone and three-node cluster reference layouts
- ZooKeeper coordination for a clustered deployment
- TLS, LDAP/AD authentication, authorization and RBAC
- Linux-to-Windows file transfer patterns for CSV, TXT, LOG and ZIP files
- Prometheus/Grafana monitoring examples
- Backup, recovery, patching and security operations

## Important before production

1. Confirm the exact NiFi release and its supported Java version from the Apache NiFi release documentation.
2. Replace every `CHANGE_ME`, example hostname, DN, IP address, path and password.
3. Generate certificates with correct DNS SANs for every node and client endpoint.
4. Review firewall rules with Network/Security teams. Do not open example ports indiscriminately.
5. Decide whether ZooKeeper is external or bundled with the selected NiFi release. This kit shows an external three-member ZooKeeper ensemble as a reference.
6. Test all flows, failover, restart, backup restore and Windows destination permissions in non-production first.
7. Protect sensitive configuration files. Do not commit private keys, passwords, truststores or production credentials to source control.

## Suggested layout

```text
apache-nifi-production-deployment/
├── README.md
├── docs/
├── diagrams/
├── configurations/
├── scripts/
└── security/
```

## Quick start

```bash
# 1. Review docs/02-prerequisites.md and docs/09-firewall-whitelist.md
# 2. Copy and edit configuration templates
cp configurations/standalone/nifi.properties.example /etc/nifi/conf/nifi.properties

# 3. Review scripts before executing
sudo bash scripts/os-prerequisites.sh

# 4. Install from a locally staged Apache NiFi archive
sudo NIFI_VERSION="CHANGE_ME" NIFI_ARCHIVE="/var/tmp/nifi.tar.gz" bash scripts/install-nifi.sh

# 5. Validate after configuring TLS, identity provider and authorizers
sudo bash scripts/validate-nifi.sh
```

The scripts are conservative templates. They do not download software, create certificates, configure AD, or make firewall changes automatically.

## File inventory

See `docs/` for procedures, `configurations/` for examples, `diagrams/` for editable Mermaid diagrams, `scripts/` for shell automation, and `security/` for operational registers.
