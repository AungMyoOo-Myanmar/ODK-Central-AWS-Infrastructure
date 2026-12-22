# Deployment Guide

## Purpose

This document provides a safe structure for recording the ODK Central deployment process. It is not yet a copy-and-paste installation runbook: exact commands and configuration values must be taken from the tested implementation and checked against the published project article.

Article: https://pioneermyanmar.tech/2026/12/21/deploy-odk-central-on-aws/

## Phase 1 — Prepare AWS

Record and verify:

- AWS account and target region (`ap-southeast-7`).
- VPC and subnet IDs/CIDRs.
- Route tables, Internet Gateway and any NAT/egress design.
- Security groups and approved ingress/egress.
- IAM role attached to each compute resource.
- DNS zone and domain ownership.

Do not publish AWS account identifiers or private DNS values unless they have been reviewed for disclosure.

## Phase 2 — Prepare compute and storage

For each frontend/backend host, record:

- Purpose and tier.
- EC2 instance type and architecture.
- Operating system and supported version.
- Subnet placement and private/public addressing.
- EBS volume type, size, encryption and mount points.
- IAM instance profile.
- Management and patching method.

Use the actual deployed values; do not infer instance sizes from an example architecture.

## Phase 3 — Configure application and data tiers

Document the tested sequence used in the implementation:

1. Prepare the operating system and required packages.
2. Install and configure Docker Engine and Docker Compose, if used.
3. Configure frontend and backend application components.
4. Configure private service-to-service connectivity.
5. Configure database persistence and access restrictions.
6. Configure application secrets through a secure runtime mechanism.
7. Start services and verify health checks.

Add the exact commands only after reviewing them for secrets, destructive operations and environment-specific values.

## Phase 4 — Configure public access

Record:

- DNS records and provider.
- TLS certificate source and renewal method.
- Reverse proxy or load balancer configuration.
- HTTPS redirect and security headers.
- Any Cloudflare proxy/WAF configuration, if used in the deployed design.

Do not publish origin credentials, API tokens or private certificate material.

## Phase 5 — Validate the deployment

- [ ] ODK Central web interface is reachable over HTTPS.
- [ ] Login and administrator access work.
- [ ] Frontend-to-backend communication succeeds over private networking.
- [ ] Database is not reachable from the public internet.
- [ ] Persistent data survives a controlled service restart.
- [ ] Backup completes and is stored in the intended destination.
- [ ] A restore test has been completed and recorded.
- [ ] Logs, metrics and alerts are available.
- [ ] Security group rules match the intended design.

## Phase 6 — Operate and maintain

Document owners and procedures for:

- OS and container updates.
- ODK Central upgrades.
- Database maintenance.
- Backup review and restore testing.
- Certificate renewal.
- Monitoring and incident response.
- Cost review and resource sizing.

## As-built details still to verify

Complete this table from the running AWS environment before calling the guide final:

| Item | Verified value |
|---|---|
| Frontend EC2 type / OS | Pending verification |
| Backend EC2 type / OS | Pending verification |
| Private subnet CIDR(s) | Pending verification |
| Security group ports | Pending verification |
| DNS and TLS arrangement | Pending verification |
| Container deployment commands | Pending verification |
| Backup destination and schedule | Pending verification |
| Monitoring and alerting | Pending verification |
