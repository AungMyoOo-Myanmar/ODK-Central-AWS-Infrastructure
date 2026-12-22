# ODK Central on AWS — Infrastructure Design

A documentation-first project describing the AWS infrastructure design and deployment approach for an ODK Central implementation.

- **Project article:** https://pioneermyanmar.tech/2026/12/21/deploy-odk-central-on-aws/
- **AWS Region:** `ap-southeast-7` (Asia Pacific – Thailand)
- **VPC CIDR:** `10.0.0.0/16`
- **Known public subnet:** `10.0.1.0/24`
- **Architecture approach:** separated frontend and backend tiers

> **Documentation status:** Initial architecture documentation. Confirm all live resource names, subnet assignments, instance sizes, ports, DNS records, and deployment commands against the running AWS environment before treating this repository as an exact as-built record. This repository does not currently contain deployable Terraform or CloudFormation.

## Architecture at a glance

The design separates the user-facing ODK Central frontend from backend services and data components. The public entry point should be limited to the required web traffic; backend services should communicate over private networking and should not be directly exposed to the internet.

See [Architecture](docs/architecture.md), [Network design](docs/network-design.md), [Security design](docs/security-design.md), and [Deployment guide](docs/deployment-guide.md).

## Repository contents

| Path | Purpose |
|---|---|
| `docs/architecture.md` | Logical architecture and component responsibilities |
| `docs/network-design.md` | VPC, subnet and traffic-flow design |
| `docs/security-design.md` | Security controls and publication checklist |
| `docs/deployment-guide.md` | Deployment documentation framework and validation checklist |
| `diagrams/README.md` | Diagram source and update guidance |

## Scope

This repository documents the infrastructure design and operational considerations. It is not the ODK Central application source code and does not redistribute ODK software.

## Safety and secrets

Never commit AWS access keys, IAM credentials, private keys, database passwords, session cookies, production `.env` files, Terraform state, or unredacted configuration backups. Use AWS IAM roles and a secrets manager for runtime credentials. Review every file and diagram before making this repository public.

## Related resource

Read the implementation article: [Deploy ODK Central on AWS](https://pioneermyanmar.tech/2026/12/21/deploy-odk-central-on-aws/).

## Project phases

1. **Phase 1 — Repository foundation:** project overview, scope, documentation structure and safe-publication guidance.
2. **Phase 2 — Architecture documentation:** frontend/backend separation and component responsibilities.
3. **Phase 3 — Network documentation:** VPC, subnet and traffic-flow design.
4. **Phase 4 — Security documentation:** access boundaries, secrets handling, and hardening checklist.
5. **Phase 5 — Deployment documentation:** implementation sequence and as-built validation checklist.
6. **Phase 6 — Publication review:** validate live values, add reviewed diagrams, and change repository visibility to Public when ready.

## Status

The initial documentation baseline is committed. The remaining publication review requires verification against the live AWS environment and article details.
