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
