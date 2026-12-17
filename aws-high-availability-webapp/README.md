# Highly Available Web Application on AWS

A reproducible Terraform project that provisions a two-AZ VPC, public and private subnets, an internet-facing Application Load Balancer, an Auto Scaling Group of Linux web servers, and CloudWatch monitoring.

## Architecture

- VPC across two Availability Zones
- Public subnets for the Application Load Balancer
- Private subnets for EC2 application instances
- NAT gateways for private-instance outbound access (one per AZ by default)
- Launch Template + Auto Scaling Group
- ALB health checks and CloudWatch CPU alarm

## Prerequisites

- Terraform >= 1.6
- AWS CLI v2 configured with a dedicated IAM identity
- An AWS region with at least two Availability Zones

## Deploy

```bash
cd aws-high-availability-webapp
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars before proceeding
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
# Review the plan and estimated AWS costs before applying
terraform apply tfplan
```

Open the `alb_dns_name` output in a browser. The sample web server responds with a simple page and instance metadata.

## Cleanup

```bash
terraform destroy
```

Destroy resources when finished. NAT Gateways, load balancers, and EC2 instances can incur charges while running. This repository contains infrastructure code; it has not been deployed to an AWS account.

## Security notes

- EC2 instances are placed in private subnets.
- Only the ALB security group can reach the web port on EC2.
- SSH is not opened to the internet.
- This is a portfolio learning baseline, not a production-hardened design. Add HTTPS/ACM, WAF, patching, secrets management, and stricter IAM before production use.
