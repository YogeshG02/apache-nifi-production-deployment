# 15 - Troubleshooting

## First checks

```bash
sudo systemctl status nifi --no-pager
sudo journalctl -u nifi -n 200 --no-pager
df -h
df -i
free -h
ps -ef | grep '[n]ifi'
```

Review NiFi application logs under the configured log directory.

## Common symptoms

| Symptom | Checks |
|---|---|
| UI unavailable | Service state, HTTPS port, DNS, firewall, certificate SAN/chain |
| Login failure | LDAP connectivity, bind/search config, truststore, identity mapping |
| Authorization denied | User identity and resource policy/group mapping |
| Node not joining | Cluster ports, node identity, ZooKeeper quorum, time, version consistency |
| FlowFiles queued | Downstream availability, back pressure, processor errors, destination capacity |
| SFTP transfer failure | DNS, route/firewall, host key, account permissions, remote path |
| Disk full | Repository usage, retention, logs, filesystem/inodes |

## Evidence collection

Capture timestamps with timezone, node name, exact error, relevant log excerpt, recent changes, affected flow/process group and business impact. Redact secrets and personal data before sharing logs.
