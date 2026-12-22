# Architecture

## Design objective

Run ODK Central on AWS with separate frontend (FE) and backend (BE) EC2 instances. The separation provides distinct compute boundaries and makes application traffic, administration, and security controls easier to document and maintain.

## Confirmed project context

- AWS account: User's AWS account (account identifiers intentionally omitted)
- AWS Region: `ap-southeast-7` (Thailand)
- VPC CIDR: `10.0.0.0/16`
- Public subnet recorded for the design: `10.0.1.0/24`
- Compute layout: separate FE and BE EC2 instances; both are running
- Installation approach: official ODK Central self-hosting installation instructions/scripts
- Public project article: https://pioneermyanmar.tech/2026/12/21/deploy-odk-central-on-aws/

## Current logical architecture

```mermaid
flowchart TB
    U[Survey users and administrators]
    DNS[DNS / HTTPS entry point]
    FE[Frontend EC2 instance]
    BE[Backend EC2 instance]
    DATA[(Application data and database services)]
    BK[Backup destination]

    U --> DNS --> FE
    FE <-->|Application/API traffic| BE
    BE --> DATA
    DATA --> BK
```

This diagram records the confirmed two-instance FE/BE compute layout at a logical level. The exact placement of database, Docker containers, persistent volumes, and backup services must be verified from the live environment before this is treated as a complete as-built diagram.

## Frontend (FE) EC2 instance

Confirmed:
- A dedicated frontend EC2 instance is running in the Thailand AWS region.
- It is part of the separated FE/BE deployment.

Verify and record:
- Instance type, operating system and availability zone.
- Subnet ID/CIDR and public/private addressing.
- Which ODK services or containers run on this instance.
- Inbound security group rules and TLS termination.
- Administrative access method and patching process.

## Backend (BE) EC2 instance

Confirmed:
- A dedicated backend EC2 instance is running in the Thailand AWS region.
- It is separate from the frontend EC2 instance.

Verify and record:
- Instance type, operating system and availability zone.
- Subnet ID/CIDR and public/private addressing.
- Which ODK services or containers run on this instance.
- Database and persistent storage placement.
- Only the required FE-to-BE and administrative traffic should be allowed.
- Backup, restore, patching and monitoring procedures.

## AWS building blocks to document

| Area | Current record |
|---|---|
| Region | `ap-southeast-7` |
| VPC | `10.0.0.0/16` |
| Public subnet | `10.0.1.0/24` |
| Frontend compute | Separate FE EC2 instance — running; instance details pending verification |
| Backend compute | Separate BE EC2 instance — running; instance details pending verification |
| Other subnet(s) | Verify actual CIDR(s) and placement |
| Security groups | Verify actual rules and FE-to-BE paths |
| Storage/database | Verify actual service, placement, volume layout and encryption |
| Public entry | Verify DNS, TLS termination and reverse proxy |
| Backup | Verify destination, schedule, retention and restore test |
| Monitoring | Verify metrics, logs, alarms and alert destination |

## Installation approach

The project uses the official ODK Central self-hosting installation approach. ODK's documentation describes Central as a Docker Compose deployment. This repository documents the user's AWS FE/BE infrastructure layout; it does not claim that the two-instance arrangement is the default ODK installation topology.

Reference: https://docs.getodk.org/central-install/

## Availability and recovery

Two separate EC2 instances do not by themselves establish high availability. Document the actual recovery objectives and test evidence:

- Backup frequency and retention.
- Database and uploaded-media backup coverage.
- Restore procedure and last successful restore test.
- Recovery Time Objective (RTO) and Recovery Point Objective (RPO), once agreed.
- Single points of failure and future high-availability improvements.

Do not describe the environment as highly available unless redundancy and failover have been implemented and tested.
