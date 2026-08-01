# Lab M4.07 — Terraform AWS Networking Deep Dive

## 1. Introduction

This lab recreates the Week 3 AWS VPC architecture using Terraform. The objective is to replace the manual AWS Console process with Infrastructure as Code so that the network can be deployed consistently, reviewed in version control, modified safely, and recreated when required.

The completed infrastructure provides a three-tier network across three Availability Zones:

- Public subnets for internet-facing resources such as load balancers
- Private subnets for application servers
- Isolated database subnets for data services
- An Internet Gateway for public internet access
- A configurable NAT Gateway design for private-subnet outbound access
- Dedicated route tables and subnet associations

## 2. Final Result

The Terraform deployment completed successfully with:

```text
Apply complete! Resources: 25 added, 0 changed, 0 destroyed.
```

### Infrastructure summary

| Component                | Quantity | Purpose                                                                    |
| ------------------------ | -------: | -------------------------------------------------------------------------- |
| VPC                      |        1 | Main isolated network,`10.0.0.0/16`                                      |
| Availability Zones       |        3 | High availability across`us-east-1a`, `us-east-1b`, and `us-east-1c` |
| Public subnets           |        3 | Web/load-balancer tier                                                     |
| Private subnets          |        3 | Application tier                                                           |
| Database subnets         |        3 | Isolated data tier                                                         |
| Internet Gateway         |        1 | Internet connectivity for public subnets                                   |
| NAT Gateway              |        1 | Outbound internet for private subnets in the development configuration     |
| Elastic IP               |        1 | Public address assigned to the NAT Gateway                                 |
| Route tables             |        3 | Public, private, and database routing                                      |
| Route-table associations |        9 | Associates each subnet with its intended route table                       |

The optional custom Network ACL section was not required for the successful core deployment.

## 3. Architecture

```text
                         Internet
                            │
                    Internet Gateway
                            │
              Public route: 0.0.0.0/0 → IGW
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
     us-east-1a          us-east-1b          us-east-1c
        │                   │                   │
  Public subnet 1     Public subnet 2     Public subnet 3
   10.0.1.0/24         10.0.2.0/24         10.0.3.0/24
        │
   NAT Gateway
        │
 Private route: 0.0.0.0/0 → NAT Gateway
        │
        ├───────────────────┼───────────────────┐
        │                   │                   │
 Private subnet 1     Private subnet 2     Private subnet 3
  10.0.11.0/24         10.0.12.0/24         10.0.13.0/24

 Database subnet 1    Database subnet 2    Database subnet 3
  10.0.21.0/24         10.0.22.0/24         10.0.23.0/24
        │                   │                   │
        └──── Isolated database route table — local VPC route only ────┘
```

The public subnets use the Internet Gateway. The private subnets use the NAT Gateway for outbound-only internet connectivity. The database subnets do not receive a default internet route and therefore remain isolated.

## 4. Project Structure

The following project structure was created:

```text
ce-lab-terraform-networking/
├── .gitignore
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── test-connectivity.sh
├── cost-comparison.md
├── README.md
├── SOLUTION.md
└── screenshots/
    ├── 01-project-structure.png
    ├── 02-deployes-infrastructure.png
    └── 03-test-network-connectivity.png
```

![Project structure in Visual Studio Code](screenshots/01-project-structure.png)

The initial files were created with:

```bash
mkdir -p ~/Ironhack/Week4/LM4_07/ce-lab-terraform-networking
cd ~/Ironhack/Week4/LM4_07/ce-lab-terraform-networking

touch main.tf variables.tf outputs.tf terraform.tfvars
mkdir -p screenshots
```

## 5. Terraform Variables

The following configuration was added to `variables.tf`:

```hcl
variable "project_name" {
  description = "Project name"
  type        = string
  default     = "networking-lab"
}

variable "environment" {
  description = "Environment"
  type        = string
  default     = "dev"
}

variable "vpc_cidr" {
  description = "VPC CIDR block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "availability_zones" {
  description = "Availability zones"
  type        = list(string)
  default     = ["us-east-1a", "us-east-1b", "us-east-1c"]
}

variable "public_subnet_cidrs" {
  description = "Public subnet CIDR blocks"
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
}

variable "private_subnet_cidrs" {
  description = "Private subnet CIDR blocks"
  type        = list(string)
  default     = ["10.0.11.0/24", "10.0.12.0/24", "10.0.13.0/24"]
}

variable "database_subnet_cidrs" {
  description = "Database subnet CIDR blocks"
  type        = list(string)
  default     = ["10.0.21.0/24", "10.0.22.0/24", "10.0.23.0/24"]
}

variable "single_nat_gateway" {
  description = "Use a single NAT Gateway for cost savings"
  type        = bool
  default     = true
}
```

These variables keep the network reusable. The Availability Zones, CIDR ranges, project name, environment, and NAT Gateway model can be changed without rewriting the resources.

## 6. Terraform Input Values

The development values were recorded in `terraform.tfvars`:

```hcl
project_name       = "networking-lab"
environment        = "dev"
vpc_cidr           = "10.0.0.0/16"
availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]

public_subnet_cidrs = [
  "10.0.1.0/24",
  "10.0.2.0/24",
  "10.0.3.0/24"
]

private_subnet_cidrs = [
  "10.0.11.0/24",
  "10.0.12.0/24",
  "10.0.13.0/24"
]

database_subnet_cidrs = [
  "10.0.21.0/24",
  "10.0.22.0/24",
  "10.0.23.0/24"
]

single_nat_gateway = true
```

A single NAT Gateway was selected for this development lab to reduce cost. The value can be changed to `false` for a NAT Gateway in every Availability Zone.

## 7. Main Infrastructure Configuration

The following configuration was implemented in `main.tf`:

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.project_name}-${var.environment}-vpc"
    Environment = var.environment
  }
}

# Public subnets
resource "aws_subnet" "public" {
  count = length(var.public_subnet_cidrs)

  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project_name}-public-${count.index + 1}"
    Tier = "Public"
  }
}

# Private subnets
resource "aws_subnet" "private" {
  count = length(var.private_subnet_cidrs)

  vpc_id            = aws_vpc.main.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${var.project_name}-private-${count.index + 1}"
    Tier = "Private"
  }
}

# Database subnets
resource "aws_subnet" "database" {
  count = length(var.database_subnet_cidrs)

  vpc_id            = aws_vpc.main.id
  cidr_block        = var.database_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${var.project_name}-database-${count.index + 1}"
    Tier = "Database"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.project_name}-igw"
  }
}

# Elastic IP addresses for NAT Gateways
resource "aws_eip" "nat" {
  count = var.single_nat_gateway ? 1 : length(var.public_subnet_cidrs)

  domain = "vpc"

  tags = {
    Name = "${var.project_name}-nat-eip-${count.index + 1}"
  }

  depends_on = [aws_internet_gateway.main]
}

# NAT Gateways
resource "aws_nat_gateway" "main" {
  count = var.single_nat_gateway ? 1 : length(var.public_subnet_cidrs)

  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id

  tags = {
    Name = "${var.project_name}-nat-${count.index + 1}"
  }

  depends_on = [aws_internet_gateway.main]
}

# Public route table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "${var.project_name}-public-rt"
  }
}

# Public route-table associations
resource "aws_route_table_association" "public" {
  count = length(var.public_subnet_cidrs)

  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Private route tables
resource "aws_route_table" "private" {
  count = var.single_nat_gateway ? 1 : length(var.private_subnet_cidrs)

  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[var.single_nat_gateway ? 0 : count.index].id
  }

  tags = {
    Name = "${var.project_name}-private-rt-${count.index + 1}"
  }
}

# Private route-table associations
resource "aws_route_table_association" "private" {
  count = length(var.private_subnet_cidrs)

  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[var.single_nat_gateway ? 0 : count.index].id
}

# Database route table
resource "aws_route_table" "database" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.project_name}-database-rt"
  }
}

# Database route-table associations
resource "aws_route_table_association" "database" {
  count = length(var.database_subnet_cidrs)

  subnet_id      = aws_subnet.database[count.index].id
  route_table_id = aws_route_table.database.id
}
```

### Routing behaviour

- The public route table sends `0.0.0.0/0` to the Internet Gateway.
- The private route table sends `0.0.0.0/0` to a NAT Gateway.
- The database route table has no explicit internet route, leaving only the automatic local VPC route.
- With `single_nat_gateway = true`, all three private subnets share one NAT Gateway.
- With `single_nat_gateway = false`, Terraform creates one NAT Gateway and one private route table per Availability Zone.

## 8. Terraform Outputs

The following output definitions were placed in `outputs.tf`:

```hcl
output "vpc_id" {
  description = "ID of the created VPC"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "CIDR block of the created VPC"
  value       = aws_vpc.main.cidr_block
}

output "public_subnet_ids" {
  description = "IDs of the public subnets"
  value       = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  description = "IDs of the private subnets"
  value       = aws_subnet.private[*].id
}

output "database_subnet_ids" {
  description = "IDs of the database subnets"
  value       = aws_subnet.database[*].id
}

output "nat_gateway_ips" {
  description = "Public IP addresses assigned to the NAT Gateways"
  value       = aws_eip.nat[*].public_ip
}

output "availability_zones" {
  description = "Availability Zones used by the network"
  value       = var.availability_zones
}
```

Each output name is defined only once. Terraform output names must be unique within the root module.

## 9. Initialize, Format, Validate, and Plan

The working directory was initialized and checked with:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

### Command purposes

| Command                | Purpose                                                          |
| ---------------------- | ---------------------------------------------------------------- |
| `terraform init`     | Downloads the AWS provider and initializes the working directory |
| `terraform fmt`      | Applies standard Terraform formatting                            |
| `terraform validate` | Checks configuration syntax and internal references              |
| `terraform plan`     | Displays the infrastructure changes before deployment            |

The final validation result was successful:

```text
Success! The configuration is valid.
```

The `.terraform.lock.hcl` file created by `terraform init` should be committed to version control so that future runs use consistent provider selections.

## 10. Deploy the Infrastructure

The infrastructure was deployed with:

```bash
terraform apply -auto-approve
```

The deployment result confirmed that 25 resources were created:

![Successful Terraform deployment and outputs](screenshots/02-deployes-infrastructure.png)

### Saved output details

These values were produced by the successful deployment and should be retained for the next lab:

| Output                | Deployed value                                 |
| --------------------- | ---------------------------------------------- |
| VPC ID                | `vpc-0f8951e14256f8ec2`                      |
| VPC CIDR              | `10.0.0.0/16`                                |
| Availability Zones    | `us-east-1a`, `us-east-1b`, `us-east-1c` |
| NAT Gateway public IP | `34.227.196.122`                             |
| Public subnet count   | 3                                              |
| Private subnet count  | 3                                              |
| Database subnet count | 3                                              |

Terraform also returned the generated IDs for every public, private, and database subnet. The exact IDs remain available through the Terraform state and can be retrieved at any time with:

```bash
terraform output
terraform output public_subnet_ids
terraform output private_subnet_ids
terraform output database_subnet_ids
```

Machine-readable outputs can be saved for the next lab with:

```bash
terraform output -json > networking-outputs.json
```

## 11. Test Network Resources

The following script was created as `test-connectivity.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail
export AWS_PAGER=""

# Get VPC ID from the Terraform state
VPC_ID=$(terraform output -raw vpc_id)

# Test 1: Verify the VPC
echo "=== VPC Details ==="
aws ec2 describe-vpcs \
  --vpc-ids "$VPC_ID" \
  --no-cli-pager

# Test 2: Count the subnets
echo ""
echo "=== Subnet Count ==="
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'Subnets[*].[Tags[?Key==`Name`].Value|[0]]' \
  --output text \
  --no-cli-pager | wc -l

# Test 3: Verify the NAT Gateway
echo ""
echo "=== NAT Gateways ==="
aws ec2 describe-nat-gateways \
  --filter "Name=vpc-id,Values=$VPC_ID" \
  --query 'NatGateways[*].[NatGatewayId,State,SubnetId]' \
  --output table \
  --no-cli-pager

# Test 4: Check the route tables
echo ""
echo "=== Route Tables ==="
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'RouteTables[*].[RouteTableId,Tags[?Key==`Name`].Value|[0]]' \
  --output table \
  --no-cli-pager
```

The script was made executable and run with:

```bash
chmod +x test-connectivity.sh
./test-connectivity.sh
```

![AWS CLI verification of the Terraform-created VPC](screenshots/03-test-network-connectivity.png)

The VPC verification returned:

```text
VpcId:    vpc-0f8951e14256f8ec2
State:    available
CidrBlock: 10.0.0.0/16
```

The expected subnet count is `9`: three public, three private, and three database subnets.

## 12. NAT Gateway Cost Comparison

### Single NAT Gateway

Configuration:

```hcl
single_nat_gateway = true
```

Estimated lab figures:

- One NAT Gateway: approximately `$32.40/month`
- Data processing: approximately `$0.045/GB`
- Estimated total at 100 GB/month: approximately `$36.90/month`

Advantages:

- Lower monthly cost
- Suitable for development and testing

Trade-offs:

- A single NAT Gateway is a possible point of failure for private-subnet internet access
- Private subnets in other Availability Zones may generate cross-AZ data-transfer charges

### Multi-AZ NAT Gateways

Configuration:

```hcl
single_nat_gateway = false
```

Estimated lab figures:

- Three NAT Gateways: approximately `$97.20/month`
- Data processing: approximately `$0.045/GB`
- Estimated total at 100 GB/month: approximately `$102.70/month`

Advantages:

- Better Availability Zone resilience
- Each private subnet can use a NAT Gateway in the same Availability Zone
- Avoids cross-AZ routing through a single NAT Gateway

Trade-off:

- Higher monthly cost

### Recommendation

| Environment         | Recommended configuration             |
| ------------------- | ------------------------------------- |
| Development/testing | Single NAT Gateway                    |
| Production          | One NAT Gateway per Availability Zone |

The listed costs are estimates from the lab instructions and can vary by AWS Region, usage, and current AWS pricing.

## 13. Manual Process Compared with Terraform

| Area            | Manual AWS Console process                     | Terraform process                               |
| --------------- | ---------------------------------------------- | ----------------------------------------------- |
| Deployment time | Approximately 45 minutes                       | Approximately 5 minutes after configuration     |
| Repeatability   | Requires repeating console steps               | Recreated from the same code                    |
| Version control | No native configuration history                | Terraform files can be committed to Git         |
| Review          | Changes are difficult to compare               | `terraform plan` shows intended changes       |
| Consistency     | More vulnerable to human error                 | Consistent naming, CIDRs, and associations      |
| Scaling         | Additional resources require more manual work  | Controlled with variables and`count`          |
| Cleanup         | Resources must be located and deleted manually | `terraform destroy` removes managed resources |

Terraform required more initial configuration, but it produced a reusable and auditable networking deployment.

## 14. Issues Encountered and Resolution

### AWS provider schema did not respond

An earlier `terraform plan` attempt returned a provider schema error. The provider was reinitialized and the local provider installation was refreshed before planning again.

Typical recovery commands are:

```bash
rm -rf .terraform
terraform init -upgrade
terraform validate
terraform plan
```

### Duplicate Terraform output definitions

The first version of `outputs.tf` contained duplicate definitions for outputs such as `vpc_id`, `vpc_cidr`, and the subnet ID lists. Terraform requires each output name to be unique within a module.

The repeated output blocks were removed, leaving one definition for each output. The corrected configuration then passed:

```bash
terraform fmt
terraform validate
```

### Test script continued after an error

The script was strengthened with:

```bash
set -euo pipefail
export AWS_PAGER=""
```

This makes it stop on command failures and prevents AWS CLI output from opening an interactive pager during the automated test.

## 15. Git Repository and Submission

A suitable `.gitignore` file is:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
crash.log
crash.*.log
*.tfplan
.terraform.tfstate.lock.info
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

The provider lock file should normally be committed:

```text
.terraform.lock.hcl
```

Repository commands:

```bash
git init
git add .
git commit -m "Complete Lab M4.07 Terraform AWS networking"

git branch -M main
git remote add origin <repository-url>
git push -u origin main
```

Before committing, verify that no AWS access keys, secrets, or credentials are stored in the repository.

## 16. Cleanup

A NAT Gateway and its Elastic IP can generate charges while they exist. After completing and submitting the lab, the infrastructure can be removed with:

```bash
terraform plan -destroy
terraform destroy -auto-approve
```

The AWS Console or AWS CLI should then be checked to confirm that the NAT Gateway, Elastic IP, subnets, route tables, Internet Gateway, and VPC were removed.

## 17. Conclusion

The lab was completed successfully. Terraform created a production-style, three-tier AWS network across three Availability Zones. The deployment included nine subnets, an Internet Gateway, a NAT Gateway, dedicated route tables, and all required subnet associations. The final VPC was available with CIDR block `10.0.0.0/16`, and Terraform reported `25 added, 0 changed, 0 destroyed`.

The completed solution demonstrates the principal benefits of Infrastructure as Code: automation, repeatability, consistent configuration, version control, clear change planning, and straightforward cleanup.
