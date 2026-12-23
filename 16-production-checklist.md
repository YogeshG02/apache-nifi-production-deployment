# 16 - Production Readiness Checklist

## Platform
- [ ] Supported OS, NiFi release and Java runtime confirmed
- [ ] CPU/RAM/storage capacity tested
- [ ] Dedicated service account and filesystem permissions validated
- [ ] NTP, DNS and backup paths validated

## Cluster (if applicable)
- [ ] All nodes have unique FQDNs/certificates
- [ ] ZooKeeper quorum healthy
- [ ] Cluster ports approved and tested
- [ ] Node loss/rejoin tested
- [ ] Load balancer health checks tested

## Security
- [ ] HTTPS and trusted CA chain validated
- [ ] AD/LDAP authentication tested
- [ ] RBAC and least privilege tested
- [ ] Secrets protected
- [ ] Vulnerability scan reviewed
- [ ] Firewall matrix approved

## Operations
- [ ] Monitoring and alert routing tested
- [ ] Backup and restore tested
- [ ] Patch/upgrade procedure approved
- [ ] Runbooks and escalation contacts documented
- [ ] End-to-end transfer and duplicate/retry behavior tested
- [ ] Application owner sign-off recorded
