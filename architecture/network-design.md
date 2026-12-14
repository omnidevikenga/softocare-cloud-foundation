# Softocare Network Design

## Region
eu-west-2 (London)

## Proposed VPC
10.0.0.0/16

## Subnets
- Public: 10.0.1.0/24
- Private A: 10.0.2.0/24
- Private B: 10.0.3.0/24

## Security
- Database must not be publicly accessible.
- Backend access restricted to required ports.
- Private database subnets across two availability zones.
- Encryption in transit and at rest.
- No NAT Gateway during initial development.

## Status
Design only. Infrastructure not yet provisioned.


## Implementation Log

### Custom VPC
- Name: softocare-dev-vpc
- Region: eu-west-2
- IPv4 CIDR: 10.0.0.0/16
- Tenancy: Default
- Status: Created and verified

### Automatically provisioned components
- Main route table
- Default security group
- Default network ACL

### Cost considerations
No NAT gateways, compute instances, public IP
allocations or databases have been provisioned.


## Subnet Implementation

- Public A: 10.0.1.0/24 (eu-west-2a)
- Private A: 10.0.2.0/24 (eu-west-2a)
- Private B: 10.0.3.0/24 (eu-west-2b)

All three subnets initially inherit the main route table.
Internet connectivity has not yet been configured.

Status: Created and verified.


## Internet Gateway and Routing

### Objective

Configure public and private route tables and associate them with their respective subnets.

### Implementation

- Created an internet gateway and attached it to `softocare-dev-vpc`.
- Created a public route table.
- Reused the main route table as the private route table.
- Associated the public and private subnets with their respective route tables.

### Configuration

| Route table | Destination | Target |
|---|---|---|
| Public | `10.0.0.0/16` | Local |
| Public | `0.0.0.0/0` | Internet gateway |
| Private | `10.0.0.0/16` | Local |

### Reasoning

The public subnet requires a route to the internet gateway to support future internet-facing services.

The private subnets should remain isolated from direct internet access to protect database infrastructure.

Both route tables retain the local route to allow internal VPC communication, subject to security rules.

### Verification

- [x] Internet gateway attached to the VPC.
- [x] Public and private routes are active.
- [x] Public subnet associated with the public route table.
- [x] Both private subnets associated with the private route table.
- [x] Private route table contains no internet gateway route.

- [ ] ## Security Groups

### Objective

Implement resource-level network security by controlling
inbound and outbound traffic using AWS security groups.

### Backend Security Group

- Name: `softocare-backend-sg`
- VPC: `softocare-dev-vpc`

| Direction | Protocol | Port | Source/Destination |
|-----------|----------|------|--------------------|
| Inbound | TCP | 443 | 0.0.0.0/0 |
| Outbound | All | All | 0.0.0.0/0 |

The backend permits incoming HTTPS connections.
SSH access is not enabled.

Outbound traffic is temporarily unrestricted during
development and will be reviewed before production.

### Database Security Group

- Name: `softocare-db-sg`
- VPC: `softocare-dev-vpc`

| Direction | Protocol | Port | Source |
|-----------|----------|------|--------|
| Inbound | TCP | 5432 | softocare-backend-sg |

No outbound rules are configured.

### Design Reasoning

- Apply the principle of least privilege.
- Prevent direct public access to the database.
- Authorise database connections using security group
  references rather than individual IP addresses.
- Use stateful security groups to automatically permit
  response traffic for authorised connections.
- Separate network routing from resource-level security.

### Verification

- [x] Backend security group created.
- [x] Database security group created.
- [x] HTTPS inbound rule configured.
- [x] PostgreSQL access restricted to backend security group.
- [x] Database outbound rules removed.
- [x] Both security groups associated with the Softocare VPC.
- [ ] Live connectivity testing.

### Status

Configuration completed and verified.
Live connectivity testing is pending EC2 and database
deployment.
