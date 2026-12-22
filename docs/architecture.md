# Architecture

## Design objective

Run ODK Central on AWS with a clear separation between the public-facing application entry point and backend/data services. This separation reduces direct exposure of internal services and makes network boundaries easier to understand and maintain.

## Confirmed project context

- AWS Region: `ap-southeast-7`
- VPC CIDR: `10.0.0.0/16`
- Public subnet recorded for the design: `10.0.1.0/24`
- Application design: separate frontend and backend tiers
- Public project article: https://pioneermyanmar.tech/2026/12/21/deploy-odk-central-on-aws/

## Logical architecture

```mermaid
flowchart TB
    U[Survey users and administrators]
    DNS[DNS / HTTPS entry point]
    EDGE[Public application entry point]
    FE[ODK Central frontend tier]
    BE[ODK Central backend tier]
    DB[(Database and persistent data)]
    BK[Backup destination]

    U --> DNS --> EDGE --> FE
    FE <-->|Private application traffic| BE
    BE --> DB
    DB --> BK
```

This is a logical view, not a claim that every box is a separate AWS service or EC2 instance. Confirm the actual service placement and data flow from the deployed environment before publishing a final as-built diagram.

## Tier responsibilities

### Frontend tier

- Handles inbound HTTPS application traffic.
- Hosts the user-facing ODK Central web/application components as implemented.
- Communicates with backend services over explicitly allowed private network paths.
- Should not expose database or internal service ports to the public internet.

### Backend tier

- Hosts backend application and data services as implemented.
- Accepts connections only from approved frontend/application sources and administrative paths.
- Should use private addressing and avoid direct public ingress wherever possible.
- Requires documented backup, restore, patching and monitoring procedures.

## AWS building blocks to document

Record the exact deployed resources before publishing final values:

| Area | As-built value to record |
|---|---|
| Region | `ap-southeast-7` |
| VPC | `10.0.0.0/16` |
| Public subnet | `10.0.1.0/24` |
| Private subnet(s) | Verify actual CIDR(s) |
| Frontend compute | Verify instance type, OS and placement |
| Backend compute | Verify instance type, OS and placement |
| Storage/database | Verify service, volume layout and encryption |
| Public entry | Verify DNS, TLS termination and reverse proxy |
| Backup | Verify destination, schedule, retention and restore test |
| Monitoring | Verify metrics, logs, alarms and alert destination |

## Availability and recovery

Document the actual recovery objectives and test evidence:

- Backup frequency and retention.
- Database and uploaded-media backup coverage.
- Restore procedure and last successful restore test.
- Recovery Time Objective (RTO) and Recovery Point Objective (RPO), once agreed.
- Single points of failure and future high-availability improvements.

Do not describe the environment as highly available unless redundancy and failover have been implemented and tested.
