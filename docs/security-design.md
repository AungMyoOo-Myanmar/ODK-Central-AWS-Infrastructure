# Security Design

## Security objectives

- Keep backend and data services off the public internet.
- Permit only required application and administrative traffic.
- Protect credentials and persistent data.
- Maintain a repeatable patching, backup and recovery process.
- Avoid publishing sensitive operational details in a public repository.

## Identity and access

- Use IAM roles for EC2 workloads where AWS API access is required.
- Apply least-privilege IAM policies.
- Require MFA for human AWS identities.
- Prefer IAM Identity Center or another centrally managed identity approach where available.
- Use Systems Manager Session Manager for administration when configured.
- Avoid shared administrator accounts and long-lived access keys.

## Network controls

- Expose only the required public application endpoint.
- Restrict backend ingress to the frontend/application security group.
- Restrict database ingress to the exact service that needs it.
- Do not expose PostgreSQL, Docker APIs, SSH or internal application ports publicly.
- Review IPv4 and IPv6 rules, not only IPv4.

## Secrets and configuration

Never commit:

- AWS access key IDs or secret access keys.
- SSH private keys or certificates with private key material.
- Database passwords, application secrets, API tokens or session secrets.
- Production `.env` files, credential stores or configuration backups.
- Terraform state files or plan files that may contain secrets.

Use AWS Secrets Manager or Systems Manager Parameter Store with encryption and restrictive IAM access for secrets. Inject secrets at runtime rather than storing them in source control.

## Data protection

Verify and document:

- Encryption at rest for EBS volumes and database storage.
- TLS for public access and sensitive service-to-service communication.
- Backup encryption, access control and retention.
- Whether uploaded media and database records are both included in backups.
- Restore testing and recovery ownership.
- Log retention and access restrictions.

## Operational security

- Apply operating system and container image security updates.
- Pin and review container image versions where practical.
- Monitor authentication events, system health and application errors.
- Alert on backup failures, disk capacity, service availability and unusual access.
- Review IAM permissions and security group rules periodically.

## Before making the repository public

- [ ] Search all files for passwords, tokens, keys and private certificates.
- [ ] Remove account IDs, private IPs, personal IPs and internal DNS names unless intentionally approved for publication.
- [ ] Review screenshots and diagrams for console identifiers and sensitive metadata.
- [ ] Remove production `.env` files and backups.
- [ ] Confirm no Terraform state, crash logs or credential files are committed.
- [ ] Confirm that the repository contains no respondent data or research data.
- [ ] Have the final architecture and network values checked against the live environment.
