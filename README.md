AWS VPC Infrastructure using Terraform

Overview
This project uses Terraform to provision a basic AWS networking infrastructure. It creates a custom VPC with public and database subnets across two Availability Zones, an Internet Gateway, route tables, route table associations, and a Security Group.

Architecture
The infrastructure includes:
- 1 Custom VPC
- 2 Public Subnets
- 2 Database (Private) Subnets
- 1 Internet Gateway
- 1 Public Route Table
- 1 Database Route Table
- Route Table Associations
- 1 Security Group
- Output for VPC ID

Project Structure

```text
terraform-vpc/
├── data.tf             # Data source to fetch AWS Availability Zones
├── main.tf             # Main infrastructure resources
├── provider.tf         # AWS provider configuration
├── variables.tf        # Input variables
├── outputs.tf          # Terraform outputs
├── terraform.tfvars    # Optional variable values
└── README.md           # Project documentation
```



Resources Created
VPC
- Custom VPC
- CIDR Block: (192.168.0.0/16)

 Public Subnets
- Public Subnet 1
- Public Subnet 2

 Database Subnets
- Database Subnet 1
- Database Subnet 2

 Internet Gateway
- Internet Gateway attached to the VPC

 Route Tables
- Public Route Table
- Database Route Table

 Route Table Associations
- Public Route Table associated with Public Subnets
- Database Route Table associated with Database Subnets

 Security Group
Allows:
- All inbound traffic
- All outbound traffic

Provider Configuration**
The project uses AWS provider.
provider "aws" {
  region = "us-east-1"
}

Variables
Most variables are defined with default values in `variables.tf`.

Example:
| Variable | Default Value |
|--||
| cidr | 192.168.0.0/16 |
| public_subnets_cidr_1 | 192.168.1.0/24 |
| public_subnets_cidr_2 | 192.168.2.0/24 |
| database_subnets_cidr_1 | 192.168.5.0/24 |
| database_subnets_cidr_2 | 192.168.6.0/24 |

Variables can also be overridden using `terraform.tfvars`.
Example:
cidr = "10.0.0.0/16"
vpc_name = "production-vpc"
enable_dns_support = true
enable_dns_hostnames = true
map_public_ip_on_launch = true




Data Source
The project fetches available Availability Zones dynamically.
data "aws_availability_zones" "available_1" {
  state = "available"
}

Outputs
After successful deployment, Terraform outputs:
vpc_id
Example:
vpc_id = vpc-0123456789abcdef0


AWS Resources Created

- VPC
- Internet Gateway
- Public Route Table
- Database Route Table
- Public Subnet 1
- Public Subnet 2
- Database Subnet 1
- Database Subnet 2
- Route Table Associations
- Security Group

Author
Richa Kumari
Terraform AWS VPC Project
