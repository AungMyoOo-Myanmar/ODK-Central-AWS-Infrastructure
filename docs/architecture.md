# Architecture

## Design objective

Deploy ODK Central on two separate AWS EC2 instances: ODK-FE hosts the web application and supporting Docker services; ODK-BE hosts PostgreSQL on a private network. This separates the application lifecycle from the database lifecycle.

## Deployment context

- AWS Region: `ap-southeast-7` (Thailand)
- Availability Zone: `ap-southeast-7c` (single-AZ demonstration)
- VPC CIDR: `172.31.0.0/16`
- Public subnet: `172.31.32.0/20`
- Private subnet: `172.31.48.0/24`
- ODK Central release: `v2026.4.1`
- Frontend OS: Ubuntu 26.04.1 LTS, amd64
- Backend OS: Ubuntu 26.04.1 LTS, amd64
- Demonstration instance sizing: 2 vCPU / 4 GiB RAM per instance
- Public DNS: Cloudflare proxied (orange cloud); hostname resolves to the frontend Elastic IP

## Logical architecture

```mermaid
flowchart TB
    U[Web users and ODK Collect users]
    CF[Cloudflare DNS and proxy]
    IGW[Internet Gateway]
    FE[ODK-FE EC2 - Public subnet]
    BE[ODK-BE EC2 - Private subnet]
    NAT[NAT Gateway]
    DB[(PostgreSQL 18.7)]

    U -->|HTTPS 443| CF
    CF -->|Origin HTTPS| IGW
    IGW --> FE
    FE -->|PostgreSQL TLS 5432| DB
    DB --- BE
    BE -->|Outbound setup / management| NAT
```

The diagram shows the documented logical traffic path. The backend has no public IP and PostgreSQL is not exposed to the internet. The NAT Gateway provides outbound connectivity from the private subnet.

## Frontend — ODK-FE

ODK-FE is launched in the public subnet and uses a stable Elastic IP for the public DNS record.

Documented components:
- Nginx reverse proxy and HTTPS.
- Let's Encrypt certificate.
- ODK Central Docker Compose application stack.
- Enketo, Pyxform, Redis and mail supporting services.
- Application configuration connects to the external PostgreSQL server.

Demonstration software versions:
- Docker Engine 29.1.3.
- Docker Compose 2.40.3.
- ODK Central `v2026.4.1`.

## Backend — ODK-BE

ODK-BE is launched in the private subnet without a public IPv4 address.

Documented components and controls:
- Native PostgreSQL 18.7 installation.
- PostgreSQL cluster `18/main`, listening on port 5432.
- Database `odk` and role `odk`.
- Required extensions: `citext`, `pg_trgm`, and `pgrowlocks`.
- Private database access from the frontend.
- PostgreSQL TLS configured for hostname verification from ODK-FE.

## Network and administration

- Internet users access the public application endpoint over HTTPS.
- Cloudflare is currently set to Proxied (orange cloud).
- ODK-FE connects to PostgreSQL on ODK-BE over private networking, TCP 5432.
- ODK-BE has no direct public internet ingress.
- A NAT Gateway in the public subnet provides outbound connectivity for backend setup and management.
- The implementation guide records private administration using an SSH tunnel through ODK-FE and also documents Systems Manager Session Manager in the troubleshooting/management notes. Use the currently configured approved access path.

## Scope and limitations

This is a working demonstration deployment, not a high-availability architecture. Both EC2 instances are in one Availability Zone. The implementation record confirms the core web portal was operational after integration testing; ODK Collect submissions, attachments/media workflows and full production readiness were not yet verified.
