## Terraform AWS VPC Infrastructure

Infrastructure-as-Code project that provisions a complete AWS networking environment and a web server using Terraform.

## Project Overview

This project demonstrates how to use Terraform to provision and manage AWS infrastructure through code.

The infrastructure includes:

- Custom VPC
- Public and private subnets
- Internet Gateway
- Public route table
- Route table association
- Security Group
- EC2 web server
- Nginx web server configuration
- Terraform outputs

The EC2 instance is deployed into the public subnet and automatically configured with Nginx using Terraform `user_data`.



##  Architecture


                         Internet
                            │
                            ▼
                  ┌──────────────────┐
                  │ Internet Gateway │
                  └────────┬─────────┘
                           │
                    ┌──────▼──────┐
                    │     VPC     │
                    │ 10.0.0.0/16 │
                    └──────┬──────┘
                           │
             ┌─────────────┴─────────────┐
             │                           │
      ┌──────▼───────┐           ┌───────▼──────┐
      │ Public Subnet│           │Private Subnet│
      │ 10.0.1.0/24  │           │ 10.0.2.0/24  │
      └──────┬───────┘           └──────────────┘
             │
      ┌──────▼──────────┐
      │   EC2 Instance  │
      │    t3.micro     │
      │     Nginx       │
      └─────────────────┘
