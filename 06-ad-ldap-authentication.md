# 06 - Active Directory / LDAP Authentication

## Design

Use LDAPS or StartTLS with a trusted enterprise CA. Confirm the directory endpoint, base DN, bind identity, user search filter, group search filter and required attributes with the AD team.

## Example values (replace all)

```text
LDAP URL: ldaps://ad.example.com:636
User search base: OU=Users,DC=example,DC=com
Group search base: OU=Groups,DC=example,DC=com
User identity attribute: sAMAccountName
Group membership attribute: member
```

These are illustrative values, not a ready-to-use provider configuration. The exact provider property names and syntax depend on the NiFi release. Use the shipped `login-identity-providers.xml` template and official documentation.

## Security

- Store bind credentials in the approved protected secret mechanism.
- Restrict file permissions on identity-provider configuration.
- Import the enterprise CA chain into the truststore used by NiFi.
- Do not disable certificate validation to work around LDAPS errors.
- Map directory groups to NiFi policies using stable group identities.
- Test disabled users, removed group membership and directory outage behavior.

## Validation

Test a standard user, administrator and read-only/operator user. Confirm that users receive only the policies assigned to their groups.
