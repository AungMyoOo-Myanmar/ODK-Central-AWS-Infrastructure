# Network Design

## AWS network layout

| Resource | Configuration |
|---|---|
| Region | `ap-southeast-7` (Thailand) |
| Availability Zone | `ap-southeast-7c` |
| VPC | `172.31.0.0/16` |
| Public subnet | `sub1` — `172.31.32.0/20` |
| Private subnet | `ODK-BE-Private` — `172.31.48.0/24` |
| Public route table | Local VPC route and default route to Internet Gateway |
| Private route table | Local VPC route and default route to public NAT Gateway |
| NAT Gateway | `ODK-BE-Temp-NAT` in public subnet, with Elastic IP |

The frontend EC2 instance is in the public subnet. The backend EC2 instance is in the private subnet and has no public IPv4 address.

## Traffic flow

1. Web users and ODK Collect users access the ODK hostname over HTTPS.
2. Cloudflare DNS is currently **Proxied (orange cloud)** and directs proxied requests to the frontend Elastic IP.
3. The frontend instance receives the origin web traffic and runs Nginx and the ODK Central Docker services.
4. ODK-FE connects to PostgreSQL on ODK-BE over the private network using TCP 5432 and TLS.
5. The private backend subnet uses the NAT Gateway for outbound setup and management connectivity; this does not give ODK-BE a public inbound address.

## Security group rules recorded in the implementation guide

| Destination | Inbound rule | Purpose |
|---|---|---|
| ODK-FE | TCP 22 from approved administrator public IP /32 | SSH administration |
| ODK-FE | TCP 80 and 443 from internet | HTTP validation and HTTPS portal |
| ODK-BE | TCP 5432 from ODK-FE private IP /32 | PostgreSQL access only |
| ODK-BE | TCP 22 from ODK-FE only, if needed | Optional SSH jump path |

The implementation guide notes that the demonstration reused an existing frontend security group. For a new installation, use a dedicated frontend group and tightly restrict SSH. Never expose PostgreSQL to the public internet. Review the live security group configuration before changing any rule.

## Routing and egress

- The public subnet default route points to the Internet Gateway.
- The private subnet default route points to the public NAT Gateway.
- The backend needed outbound internet connectivity for package installation and Systems Manager connectivity while retaining no public IP.
- NAT Gateway and its Elastic IP incur charges. Do not remove them until the replacement private management and package-update connectivity is configured and tested.

## Administration

The implementation guide documents PuTTY local port forwarding through ODK-FE to reach ODK-BE SSH on localhost port 2222. It also records Systems Manager Session Manager/IAM role use in the deployment troubleshooting notes. Keep administration restricted to the currently approved method and do not publish private keys or administrator IP addresses.

## Validation

Before making infrastructure changes, verify the live AWS configuration:
- VPC DNS resolution and DNS hostnames are enabled.
- Correct subnet-to-route-table associations are in place.
- Internet Gateway is attached.
- NAT Gateway is Available and the private default route targets it.
- ODK-BE has no public IPv4 address.
- ODK-BE inbound TCP 5432 is restricted to the frontend source.
- PostgreSQL is not listening on a public address.
