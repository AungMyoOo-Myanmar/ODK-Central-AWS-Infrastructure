# Architecture Diagrams

## ODK Central two-tier AWS architecture

![ODK Central two-tier AWS architecture](architecture.svg)

The diagram summarizes the documented deployment in AWS Thailand (`ap-southeast-7`): Cloudflare Proxied public HTTPS access to ODK-FE in the public subnet, private PostgreSQL on ODK-BE, and NAT Gateway outbound connectivity for the private subnet.

- [View the SVG diagram](architecture.svg)
- [Architecture details](../docs/architecture.md)
- [Network design](../docs/network-design.md)

The diagram is a documentation illustration based on the implementation guide and confirmed Cloudflare Proxied setting. Confirm live security group and management paths before using it as a change or audit record. It intentionally omits account IDs, public IPs, private IPs and credentials.
