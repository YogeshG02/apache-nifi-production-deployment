# 08 - Authorization and RBAC

## Principles

Apply least privilege and separation of duties. Avoid shared administrator accounts. Use AD groups where possible and document group owners.

## Suggested role model

| Role | Typical access |
|---|---|
| NiFi Platform Admin | Platform configuration and user/policy administration |
| Flow Developer | Create and modify assigned process groups |
| Flow Operator | Start/stop and monitor approved flows |
| Read Only Auditor | View status/configuration permitted by policy |

These are conceptual roles. Implement permissions using the configured NiFi authorizer and resource policies.

## Controls

- Separate administration from flow development.
- Restrict parameter contexts and sensitive parameter values.
- Restrict controller services and reporting tasks.
- Review access after team/role changes.
- Audit policy changes and administrative activity.
- Test denied access, not only successful access.

Keep a mapping of AD group, NiFi policy, owner, approval and review date.
