# Lab M4.07 - Terraform AWS Networking

## Infrastructure Created
- **VPC:** 10.0.0.0/16 across 3 AZs
- **Public Subnets:** 3 (for load balancers)
- **Private Subnets:** 3 (for app servers)
- **Database Subnets:** 3 (for databases)
- **Internet Gateway:** 1
- **NAT Gateway:** 1 (configurable to 3)

## Architecture

```
AZ-A          AZ-B          AZ-C
├─ Public     ├─ Public     ├─ Public
├─ Private    ├─ Private    ├─ Private
└─ Database   └─ Database   └─ Database
```

## Subnet CIDR Layout

| Tier     | AZ-A          | AZ-B          | AZ-C          |
|----------|---------------|---------------|---------------|
| Public   | 10.0.1.0/24   | 10.0.2.0/24   | 10.0.3.0/24   |
| Private  | 10.0.11.0/24  | 10.0.12.0/24  | 10.0.13.0/24  |
| Database | 10.0.21.0/24  | 10.0.22.0/24  | 10.0.23.0/24  |

## Routing

| Subnet Tier | Route          | Target        |
|-------------|----------------|---------------|
| Public      | 0.0.0.0/0      | Internet GW   |
| Private     | 0.0.0.0/0      | NAT Gateway   |
| Database    | (none)         | Isolated      |

## Deployment

```bash
# Initialize
terraform init

# Validate
terraform fmt && terraform validate

# Single NAT (dev - cost optimized)
terraform apply -var="single_nat_gateway=true"

# Multi-AZ NAT (prod - high availability)
terraform apply -var="single_nat_gateway=false"
```

## Cleanup

```bash
terraform destroy
```

## Comparison: Manual vs Terraform
- **Manual (Week 3):** 45 minutes
- **Terraform:** 5 minutes
