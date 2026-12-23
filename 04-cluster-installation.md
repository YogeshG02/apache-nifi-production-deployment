# 04 - Cluster Installation (Three Nodes)

## Reference nodes

Replace the examples with approved FQDNs:

| Role | Example FQDN |
|---|---|
| NiFi node 1 | nifi01.example.com |
| NiFi node 2 | nifi02.example.com |
| NiFi node 3 | nifi03.example.com |
| ZooKeeper 1 | zk01.example.com |
| ZooKeeper 2 | zk02.example.com |
| ZooKeeper 3 | zk03.example.com |
| User endpoint | nifi.example.com |

## Deployment sequence

1. Confirm DNS, NTP, storage, firewall and certificate prerequisites.
2. Deploy and validate the ZooKeeper ensemble.
3. Install the same NiFi release on all three nodes.
4. Configure unique `nifi.web.https.host` values and node-specific certificates.
5. Configure common cluster settings and the same ZooKeeper connect string.
6. Configure identical authentication/authorization policy and compatible identity mapping.
7. Start nodes in a controlled sequence and confirm each joins the cluster.
8. Test node disconnect/reconnect and load-balanced UI/API access.

## Cluster configuration

Use `configurations/cluster/nifi.properties.example` as a starting point. Confirm property names and semantics against the exact release's generated configuration and official documentation.

Each node must have a unique node address and certificate identity. Cluster protocol and load-balanced communication ports must be approved and reachable between all NiFi nodes.

## Production tests

- All expected nodes connected
- No unexplained disconnection or heartbeat warnings
- Flow deployment consistent across nodes
- Primary-node-only processors behave as expected
- Node loss and recovery tested
- Load balancer health checks use the correct HTTPS endpoint
- Backups and restore tested

Do not assume that a cluster is a backup. Back up flow/configuration and any required state/repository data according to the recovery design.
