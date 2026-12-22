# Security Design

## Security objectives

The deployment separates the public-facing ODK Central application from the PostgreSQL backend. The backend has no public IP, and database access is restricted to the frontend over the private network.

## Network controls

- ODK-FE is deployed in the public subnet and serves the ODK Central web application over HTTPS.
- Cloudflare DNS is currently configured as **Proxied (orange cloud)** for the public hostname.
- ODK-BE is deployed in the private subnet without a public IPv4 address.
- PostgreSQL TCP 5432 is permitted only from the ODK-FE private source.
- Do not expose PostgreSQL, Docker APIs or internal application ports to the public internet.
- The private subnet uses a NAT Gateway for outbound setup and management connectivity; NAT does not provide unsolicited inbound access to ODK-BE.
- Restrict SSH to approved administration sources and use a controlled management path.

## Database security

The implementation guide records:
- PostgreSQL 18.7 installed natively on ODK-BE.
- Database role `odk` created without superuser, database-creation or role-creation privileges.
- SCRAM password authentication.
- Required extensions: `citext`, `pg_trgm` and `pgrowlocks`.
- Private network connectivity from ODK-FE.
- TLS hostname verification using `PGSSLMODE=verify-full`.
- Certificate trust configured for Node.js and libpq using `NODE_EXTRA_CA_CERTS` and `PGSSLROOTCERT`.

The implementation guide describes the initial certificate as self-signed. For a hardened production deployment, use a properly managed certificate or private CA, enforce encrypted database connections, and maintain a certificate renewal and trust-distribution process.

## Public access and TLS

- Nginx provides the frontend web/reverse-proxy service.
- Let's Encrypt was used for the ODK public hostname.
- Cloudflare is currently Proxied (orange cloud); verify the zone's SSL/TLS mode and origin connection settings.
- Keep HTTP limited to required validation/redirect behavior and serve the application over HTTPS.
- Do not disable certificate validation to work around TLS issues.

## Administration and identity

- The implementation guide records PuTTY SSH tunneling through ODK-FE for private backend administration.
- It also records Systems Manager Session Manager and an EC2 IAM role in the deployment management/troubleshooting notes.
- Use the currently configured approved administration path.
- Do not transfer private keys to a jump host or commit them to source control.
- Apply least-privilege IAM permissions and MFA for human AWS access.

## Secrets and public repository safety

Never commit:
- Production `.env` files or database passwords.
- AWS access keys, IAM credentials or session tokens.
- SSH private keys or TLS private keys.
- Database dumps, secrets volumes or unredacted backups.
- Private host credentials or sensitive administrator details.

Use restrictive file permissions for environment files on the server (the guide uses `chmod 600 .env`). Keep real credentials and environment-specific values in a private runbook or a suitable secrets-management service.

## Demonstration limitations

The implementation guide records a working core web portal, but not full production readiness. ODK Collect submissions, attachments/media workflows and recovery procedures were not verified in that record. The deployment is in one Availability Zone and should not be described as highly available.
