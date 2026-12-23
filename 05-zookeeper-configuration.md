# 05 - ZooKeeper Configuration

## Purpose

ZooKeeper provides cluster coordination for a NiFi cluster. Use an odd-sized ensemble, commonly three or five members, across suitable failure domains.

## Example ensemble

```text
zk01.example.com:2888:3888
zk02.example.com:2888:3888
zk03.example.com:2888:3888
```

The ports above are examples only. Validate the selected ZooKeeper release, TLS settings and NiFi integration requirements.

## Configuration guidance

- Set a unique `myid` on each ZooKeeper server.
- Configure the same server list on every ensemble member.
- Use persistent data and transaction-log directories.
- Restrict client access to NiFi nodes only.
- Enable authentication/TLS where supported and required by policy.
- Monitor quorum, latency, disk usage and session expiration.
- Keep time synchronized.

## Validation

Use the ZooKeeper distribution's supported health/CLI commands and inspect logs. Confirm quorum before starting NiFi nodes. Test loss of one member and confirm quorum remains.

Never expose the ZooKeeper client port to user networks or the internet.
