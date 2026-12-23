# 07 - TLS Certificates

## Certificate requirements

Issue certificates from the enterprise CA. Each NiFi node certificate must include the DNS names used by clients and cluster communication in Subject Alternative Name (SAN). The certificate identity must map consistently to the intended NiFi user identity.

## Required material

- Node private key and certificate
- Full issuing CA chain
- Truststore containing trusted CA certificates
- Keystore/truststore passwords stored securely
- Certificate expiry and renewal owner

## Operational rules

- Never email or commit private keys/passwords.
- Restrict private-key and keystore file permissions to the NiFi service account.
- Use approved algorithms and key sizes.
- Ensure all nodes trust the same required CA chain.
- Renew before expiry and test reload/restart requirements.
- Verify certificate chain and hostname from each client network.

## Example validation

```bash
openssl s_client -connect nifi01.example.com:8443 \
  -servername nifi01.example.com -showcerts </dev/null
```

The HTTPS port is an example. Use the configured endpoint and validate the full chain and SANs.
