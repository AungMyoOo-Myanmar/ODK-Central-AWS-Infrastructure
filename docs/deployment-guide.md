# Deployment Guide

## Purpose and source

This guide records the demonstrated ODK Central deployment using the upstream ODK Central installation repository and a separate external PostgreSQL server.

Implementation article: https://pioneermyanmar.tech/2026/12/21/deploy-odk-central-on-aws/

The commands and values below are a sanitized deployment record. Replace example hostnames, addresses, email addresses and passwords with values from your own environment. Never publish production credentials, private keys or the real `.env` file.

## Phase 1 — Planning and pre-deployment verification

Documented demonstration configuration:

| Component | Configuration |
|---|---|
| Region / AZ | `ap-southeast-7` / `ap-southeast-7c` |
| FE and BE OS | Ubuntu 26.04.1 LTS, amd64 |
| Instance sizing | 2 vCPU / 4 GiB each (demonstration sizing, not a capacity guarantee) |
| Root storage | Approximately 30 GiB EBS per instance |
| ODK Central | `v2026.4.1` |
| PostgreSQL | `18.7`, native installation on ODK-BE |
| Docker / Compose | `29.1.3` / `2.40.3` on ODK-FE |
| Object storage | Amazon S3 not configured |
| Database connectivity | Private network; TLS hostname verification |

The release was pinned to a version tag rather than tracking the moving default branch. Confirm release-specific PostgreSQL requirements before repeating the deployment.

## Phase 2 — AWS network infrastructure

1. Use the VPC `172.31.0.0/16` with DNS resolution and DNS hostnames enabled.
2. Use public subnet `172.31.32.0/20` for ODK-FE and the NAT Gateway.
3. Create private subnet `172.31.48.0/24` for ODK-BE, with no automatic public IP assignment.
4. Associate the public route table with the public subnet and route `0.0.0.0/0` to the Internet Gateway.
5. Associate the private route table with the private subnet and route `0.0.0.0/0` to the NAT Gateway.
6. Create the NAT Gateway in the public subnet and associate its Elastic IP.
7. Restrict ODK-FE ingress to required web traffic and approved administration.
8. Restrict ODK-BE PostgreSQL ingress to the ODK-FE private source only.

The implementation guide records TCP 22 from an approved administrator /32 and TCP 80/443 for ODK-FE; TCP 5432 from the frontend private IP /32 for ODK-BE. Do not expose PostgreSQL publicly.

## Phase 3 — Frontend server deployment

Launch ODK-FE in the public subnet. The demonstration used Ubuntu 26.04.1 LTS (amd64), 2 vCPU and 4 GiB RAM.

### Update the operating system and install Docker

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version
```

Observed versions in the guide: Docker Engine 29.1.3 and Docker Compose 2.40.3.

### Clone and pin ODK Central

```bash
sudo apt install -y git
cd ~
umask 022
git clone https://github.com/getodk/central
cd central
git checkout v2026.4.1
git submodule update --init --recursive
git describe --tags --always
```

### Configure the external database deployment

Create the private environment file and restrict its permissions:

```bash
cd ~/central
test -e .env || cp .env.template .env
chmod 600 .env
```

The implementation used `docker-compose.override.yml` to disable automatic startup of the bundled local PostgreSQL services and remove the application service's dependency on those local database containers. The upstream `docker-compose.yml` was preserved.

Validate the Compose configuration before starting:

```bash
sudo docker compose config --quiet
sudo docker compose config --services
```

The documented active application services were nginx, service, pyxform, enketo, Enketo Redis services, mail and secrets. The local `postgres` and `postgres14` services were not started.

## Phase 4 — Backend server deployment

Launch ODK-BE in the private subnet with no public IP. The demonstration used Ubuntu 26.04.1 LTS, 2 vCPU and 4 GiB RAM.

### Install PostgreSQL

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y postgresql-18 postgresql-client-18
psql --version
sudo pg_lsclusters
sudo -u postgres psql -c "SELECT version();"
```

The recorded PostgreSQL version was 18.7, with cluster `18/main` online on port 5432.

### Create the ODK role, database and required extensions

Run SQL in a PostgreSQL administrator session. Set the role password interactively; do not put a real password in shell history or this public guide.

```sql
CREATE ROLE odk WITH LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE;
\password odk
CREATE DATABASE odk OWNER odk ENCODING 'UTF8' TEMPLATE template0;
\c odk
CREATE EXTENSION IF NOT EXISTS citext;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS pgrowlocks;
\dx
\q
```

### Restrict PostgreSQL to private access

Configure PostgreSQL to listen on localhost and the backend private IP. Add a `pg_hba.conf` rule that permits the `odk` database and role only from the frontend private IP, using SCRAM authentication. Preserve existing local rules and validate the configuration before restarting the PostgreSQL cluster.

The implementation guide further validates connectivity from ODK-FE and configures TLS hostname verification. Use the actual backend private DNS name that matches the certificate SAN; do not copy example IPs or hostnames blindly.

## Phase 5 — Integration and functional testing

### Configure ODK Central on ODK-FE

Set the domain, administrator email, HTTPS ports and external database connection in the private `.env` file. The final database settings use:
- `PGHOST`: backend private DNS name matching the certificate SAN.
- `PGUSER=odk`
- `PGDATABASE=odk`
- `PGSSLMODE=verify-full`

Keep the database password private. Do not set the legacy `DB_SSL` variable for the documented Central release.

### Configure database certificate trust

The implementation encountered a self-signed PostgreSQL certificate and resolved trust for both Node.js and libpq:
- Mount the verified public PostgreSQL certificate into the application service.
- Set `NODE_EXTRA_CA_CERTS` for Node.js trust.
- Set `PGSSLROOTCERT` for libpq trust.
- Use the certificate's DNS SAN hostname with `PGSSLMODE=verify-full`.
- Compare certificate SHA-256 fingerprints between hosts.

Never copy the backend private key to the frontend or publish it.

### Configure Cloudflare and HTTPS

The current Cloudflare DNS record is **Proxied (orange cloud)** and points to the frontend Elastic IP. The implementation guide's earlier test procedure used DNS-only; the live setting has since been confirmed as Proxied. Confirm the Cloudflare SSL/TLS mode and origin certificate behavior against the live zone before changing it.

The frontend uses Nginx and Let's Encrypt. Validate the application service health and Nginx configuration before testing public HTTPS. Do not bypass certificate verification with `curl -k`.

### Start and validate the application

```bash
cd ~/central
sudo docker compose --parallel 1 build
sudo docker compose up -d
sudo docker compose ps -a
sudo docker compose logs --tail=100 service
sudo docker compose exec nginx nginx -t
```

The implementation record reports that database migrations completed, the application service remained running with restart count zero, and the public HTTPS portal returned HTTP/2 200 with a valid Let's Encrypt certificate.

Create and promote the initial administrator using the ODK command-line tool, then sign in to the web administration interface.

### Recorded validation status

- Core ODK Central web portal operational.
- FE-to-BE PostgreSQL connectivity and authentication verified.
- PostgreSQL TLS configured with hostname verification.
- Public HTTPS browser access confirmed.
- ODK Collect submission, attachments/media workflows and broader production readiness were not yet verified in the implementation record.

## Public repository precautions

Publish sanitized examples only. Never commit production `.env`, real database passwords, SSH private keys, database dumps, secrets volumes, private certificate keys, or unredacted command output. Keep environment-specific values in a private runbook.
