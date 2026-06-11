# Exercise 1.2: Cloud Infrastructure Provisioning

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform and AWS. The infrastructure includes networking, security, load balancing, and auto-scaling components required to support a scalable web application.

## Architecture

The deployed infrastructure consists of:

* AWS VPC
* Public Subnets across multiple Availability Zones
* Internet Gateway
* Route Tables
* Security Group
* EC2 Instance
* Application Load Balancer (ALB)
* Launch Template
* Auto Scaling Group (ASG)

### Architecture Flow

Internet → Application Load Balancer → Auto Scaling Group → EC2 Instances → VPC

## Terraform Commands Used

Initialize Terraform:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Format code:

```bash
terraform fmt
```

Preview changes:

```bash
terraform plan
```

Deploy infrastructure:

```bash
terraform apply
```

Destroy infrastructure:

```bash
terraform destroy
```
## Challenges Encountered

* Resolved Terraform configuration errors, including duplicate resources and syntax issues.
* Fixed provider initialization and connectivity problems.
* Encountered AWS IAM permission restrictions when provisioning certain resources.
* Troubleshot dependencies between networking, load balancing, and auto-scaling resources.
* Managed costs by using free-tier eligible resources and removing unused infrastructure.

## Outcome

Successfully provisioned a scalable AWS infrastructure using Terraform, including networking, security, load balancing, and auto-scaling components while following Infrastructure as Code best practices.
