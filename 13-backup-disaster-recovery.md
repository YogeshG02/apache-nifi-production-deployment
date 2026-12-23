# 13 - Backup and Disaster Recovery

## Define RPO/RTO

Document acceptable data loss (RPO) and recovery time (RTO) with application owners. A cluster is not a backup.

## Backup scope

- Flow definitions and version-controlled flow exports
- NiFi configuration files (excluding or securely handling secrets)
- Identity-provider and authorizer configuration
- Certificates/truststores and protected secret recovery process
- Parameter contexts and required external state
- Custom NARs and deployment artifacts
- ZooKeeper data where required by the chosen recovery strategy
- Repository data only where the recovery design explicitly requires it

## Controls

- Encrypt backups in transit and at rest.
- Restrict access and record restore activity.
- Keep an off-host/off-site copy according to policy.
- Test restores periodically.
- Document order of recovery and DNS/load balancer changes.

## Restore test

Restore to an isolated environment, verify flow integrity, credentials, controller services, external endpoints and end-to-end file transfer before declaring service recovered.
