# Terraform AWS VPC Infrastructure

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

<img width="1919" height="937" alt="image" src="https://github.com/user-attachments/assets/451c4a46-5c77-4da3-b3b9-20d6a8abe954" />


## AWS Resources

| Resource         | Purpose                                            |
| ---------------- | -------------------------------------------------- |
| VPC              | Provides isolated networking                       |
| Public Subnet    | Hosts the web server                               |
| Private Subnet   | Provides private network space                     |
| Internet Gateway | Provides internet connectivity                     |
| Route Table      | Routes public traffic through the Internet Gateway |
| Security Group   | Controls inbound and outbound traffic              |
| EC2              | Hosts the web server                               |
| Nginx            | Serves the test webpage                            |



## Security Group

The web server Security Group allows:

| Protocol     | Port | Purpose               |
| ------------ | ---- | --------------------- |
| HTTP         | 80   | Web traffic           |
| SSH          | 22   | Remote administration |
| All outbound | All  | Outbound connectivity |

Note: SSH access is currently allowed from 0.0.0.0/0 for learning purposes. In a production environment, SSH should be restricted to trusted IP addresses or replaced with a more secure access method.





## Terraform Files

main.tf - Contains the AWS infrastructure resources 

> VPC, Subnets, Internet Gateway, Route Table, Security Group, EC2 instance

variables.tf - Contains configurable Terraform input variables.

outputs.tf - Defines useful outputs such as:

> VPC ID, Subnet IDs, Internet Gateway ID, EC2 instance ID, EC2 public IP, Website URL

versions.tf - Defines Terraform and AWS provider configuration.


## Deployment

### 1. Initialize Terraform
```terraform init```
### 2. Format the configuration
```terraform fmt```
### 3. Validate the configuration
```terraform validate```
### 4. Review the execution plan
```terraform plan```
### 5. Deploy the infrastructure
```terraform apply```


## Web Server

The EC2 instance is automatically configured using Terraform user_data.

Nginx is installed and started during instance initialization.

### The test webpage displays:

Hello from Terraform!

The website URL is provided through the Terraform output:

```terraform output website_url```


## Cleanup

To remove the infrastructure:

```terraform destroy```

Enter: yes

This removes the AWS resources managed by Terraform.


## Terraform Workflow

The project follows the standard Terraform workflow:

Write Configuration
        ↓
        
terraform init
        ↓
        
terraform fmt
        ↓
        
terraform validate
        ↓
        
terraform plan
        ↓
        
terraform apply
        ↓
        
Test Infrastructure
        ↓
        
terraform destroy


## Project Screenshots

### 1. Terraform Apply

<img width="949" height="463" alt="Screenshot 2026-08-26 014100" src="https://github.com/user-attachments/assets/8f75c431-bb23-4ac1-bd9e-e403f5c46c43" />


### 2. AWS Infrastructure
<img width="949" height="463" alt="Screenshot 2026-08-25 033528" src="https://github.com/user-attachments/assets/13237f8d-e68f-4d4b-af83-ee7586711215" >
<img width="949" height="463" alt="Screenshot 2026-08-25 033550" src="https://github.com/user-attachments/assets/a0cb5e1a-5729-4243-93f6-42ceb5285053" />
<img width="949" height="463" alt="Screenshot 2026-08-25 033643" src="https://github.com/user-attachments/assets/3adb0501-24d4-4210-b99d-c23ed20b4af6" />
<img width="949" height="463" alt="Screenshot 2026-08-25 033658" src="https://github.com/user-attachments/assets/80c68b83-a38e-4b6b-8e75-a500afb3f82b" />
<img width="386" height="127" alt="Screenshot 2026-08-26 004654" src="https://github.com/user-attachments/assets/601c1405-297f-44f7-898a-486d9611cb42" />
<img width="952" height="483" alt="Screenshot 2026-08-26 014521" src="https://github.com/user-attachments/assets/61fda922-9bec-4b78-a75c-e7c6c9fabce0" />
<img width="953" height="487" alt="Screenshot 2026-08-26 015820" src="https://github.com/user-attachments/assets/e33b86a0-57c3-43f6-aae4-b9dbb1f17b7a" />



### 3. Deployed Web Server

<img width="953" height="550" alt="Screenshot 2026-08-26 014333" src="https://github.com/user-attachments/assets/42032a8c-c0fb-4bc3-b30a-a5239c647ccd" />

