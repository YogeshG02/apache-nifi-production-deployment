# 10 - Security Hardening

## Host

- Apply the approved OS baseline and security updates.
- Run NiFi as a dedicated unprivileged account.
- Restrict SSH and sudo access.
- Enforce filesystem permissions and mount options per OS policy.
- Enable host firewall and endpoint protection according to enterprise standards.

## NiFi

- Use HTTPS only for UI/API.
- Configure authentication and authorization before production exposure.
- Restrict sensitive properties and parameter contexts.
- Review installed NARs/extensions and remove unused components.
- Protect configuration, flow, state and repository directories.
- Configure provenance retention and repository sizing.
- Disable or restrict unnecessary interfaces and ports.
- Use secure protocol settings supported by the selected release.

## Operations

- Centralize logs and monitor security events.
- Review users, groups and policies periodically.
- Maintain an approved vulnerability and patch process.
- Test restore and incident response.
- Keep secrets out of scripts, shell history and source control.
