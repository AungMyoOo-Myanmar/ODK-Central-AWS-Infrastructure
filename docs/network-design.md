# Network Design

## Addressing baseline

| Network | CIDR | Notes |
|---|---|---|
| VPC | `10.0.0.0/16` | Project VPC |
| Public subnet | `10.0.1.0/24` | Known subnet from the project design |
| Private subnet(s) | To be verified | Record actual backend subnet CIDR(s) |

Do not allocate new CIDRs based only on this document. Confirm the live VPC route tables and subnet associations first.

## Intended traffic flow

1. Users reach the published ODK Central endpoint over HTTPS.
2. The public entry point forwards application traffic to the frontend tier.
3. The frontend tier communicates with backend services using private IP addressing.
4. Backend/data services accept traffic only from the required application security group or explicitly approved sources.
5. Administrative access uses a controlled management path; prefer AWS Systems Manager Session Manager where supported rather than exposing SSH to the internet.

## Security group policy

Use security-group references instead of broad CIDR rules wherever practical.

| Rule | Recommended source/destination | Publication note |
|---|---|---|
| Public HTTPS | Internet to public entry point, TCP 443 | Confirm TLS termination point |
| HTTP redirect | TCP 80 only if required for redirect or certificate validation | Avoid serving application traffic unencrypted |
| Frontend to backend | Frontend security group to only required backend ports | List exact ports from deployed ODK configuration |
| Administrative access | Systems Manager or approved management source | Do not publish personal or office IPs |
| Database access | Backend/application security group only | Never expose database ports publicly |

The table expresses design guidance, not a statement that these exact rules are currently configured.

## Routing and egress

Verify and document:

- Public subnet route to the Internet Gateway.
- Private subnet route and whether a NAT Gateway or another controlled egress method is used.
- Whether private resources require outbound internet access for updates, image pulls or external integrations.
- Route table associations and network ACLs.
- Any VPC endpoints used to reduce public egress.

NAT Gateway costs can be material. Record whether it is required continuously or only during controlled maintenance, and validate the operational impact before changing it.

## Validation commands

Run from an authorized AWS administration environment and redact account-specific or sensitive output before sharing:

```bash
aws ec2 describe-vpcs --region ap-southeast-7
aws ec2 describe-subnets --region ap-southeast-7
aws ec2 describe-route-tables --region ap-southeast-7
aws ec2 describe-security-groups --region ap-southeast-7
```

Review the results against the live environment before marking this document as-built.
