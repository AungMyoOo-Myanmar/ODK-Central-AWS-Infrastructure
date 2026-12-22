# ODK Central Two-Tier AWS Architecture

A documented two-tier ODK Central demonstration deployment on AWS Thailand, using a separate frontend EC2 instance and external PostgreSQL backend EC2 instance.

- **Implementation article:** https://pioneermyanmar.tech/2026/12/21/deploy-odk-central-on-aws/
- **AWS Region:** `ap-southeast-7` (Thailand)
- **Availability Zone:** `ap-southeast-7c`
- **VPC:** `172.31.0.0/16`
- **Public subnet:** `172.31.32.0/20`
- **Private subnet:** `172.31.48.0/24`
- **Frontend:** ODK-FE EC2 in the public subnet
- **Backend:** ODK-BE EC2 in the private subnet, running PostgreSQL 18.7
- **Public DNS:** Cloudflare proxied (orange cloud)

## Architecture

ODK-FE runs the ODK Central application and supporting Docker Compose services. ODK-BE runs PostgreSQL separately on a private network. The FE-to-BE database connection uses TLS with hostname verification (`verify-full`). The backend has no public IP; a NAT Gateway was used for outbound setup and management connectivity.

See [Architecture](docs/architecture.md), [Network design](docs/network-design.md), [Security design](docs/security-design.md), and [Deployment guide](docs/deployment-guide.md).

## Implementation status

| Phase | Scope | Result |
|---|---|---|
| 1 | Planning and pre-deployment verification | Complete |
| 2 | AWS network infrastructure | Complete |
| 3 | Frontend server deployment | Complete |
| 4 | Backend server deployment | Complete |
| 5 | Integration and functional testing | Core portal operational |

The guide records a working demonstration. ODK Collect submissions, attachments/media workflows and broader production readiness were not yet verified in the implementation record. This is a single-AZ design, not a high-availability architecture.

## Repository contents

| Path | Purpose |
|---|---|
| `docs/architecture.md` | Actual two-tier architecture |
| `docs/network-design.md` | VPC, subnet, routes and security groups |
| `docs/security-design.md` | Network, access and secrets controls |
| `docs/deployment-guide.md` | Five implementation phases and deployment notes |
| `diagrams/README.md` | Diagram guidance |

## Scope and source

This repository documents the AWS infrastructure and deployment approach. It is not the ODK Central application source code and does not redistribute ODK software. The implementation uses the upstream ODK Central release `v2026.4.1` and an external PostgreSQL 18.7 server.

Primary implementation record: [ODK Central V2 AWS Implementation Guide](https://pioneermyanmar.tech/2026/12/21/deploy-odk-central-on-aws/).

## Public repository safety

Never commit production `.env` files, passwords, private keys, database dumps, secrets volumes, session tokens, or private certificate keys. Review command output, screenshots and configuration examples before publishing. Keep environment-specific credentials and values outside this public repository.
