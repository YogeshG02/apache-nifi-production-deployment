# 09 - Firewall Whitelist

## Rule design

Build the final matrix from the selected NiFi release, enabled processors, security design and monitoring integrations. The table below is a planning template, not blanket approval to open every port.

| Source | Destination | Port/protocol | Purpose |
|---|---|---|---|
| Admin workstation | NiFi endpoint/LB | Configured HTTPS/TCP | UI and API |
| NiFi nodes | NiFi nodes | Configured cluster ports/TCP | Cluster communication |
| NiFi nodes | ZooKeeper ensemble | Configured client port/TCP | Coordination |
| ZooKeeper members | ZooKeeper members | Configured quorum/election/TCP | Ensemble |
| NiFi nodes | AD/LDAP | 636/TCP or approved StartTLS | Authentication |
| Monitoring server | NiFi nodes/LB | Approved metrics/API path | Monitoring |
| NiFi nodes | Windows destination | 22/TCP for SFTP, if selected | File transfer |
| NiFi nodes | DNS/NTP | Enterprise-approved | Name/time services |

## Required fields for the change

Source subnet/host, destination FQDN/IP, destination port, protocol, direction, business purpose, environment, owner, expiry/review date and validation evidence.

Do not assume default NiFi ports are enabled or suitable. Record actual configured ports from each node.
