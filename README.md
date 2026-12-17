# Prathamesh Kulkarni — Cloud & DevOps Portfolio

This repository contains hands-on AWS infrastructure projects using Terraform, with sample application assets and deployment documentation.

## Projects

### 1. [Highly Available Web Application on AWS](./aws-high-availability-webapp/)
A two-Availability-Zone architecture with a public Application Load Balancer, private EC2 Auto Scaling Group, NAT gateways, and CloudWatch monitoring.

### 2. [Secure Static Website Hosting with S3 and CloudFront](./aws-secure-static-site/)
A private S3 origin protected by Block Public Access and served through CloudFront Origin Access Control (OAC), with HTTPS redirect and least-privilege bucket policy.

## Tools and concepts
- AWS: VPC, EC2, ALB, Auto Scaling, S3, CloudFront, IAM, CloudWatch
- Infrastructure as Code: Terraform
- Operations: Linux, AWS CLI, Git, GitHub Actions

## Getting started
Choose a project folder and follow its README. Install Terraform and AWS CLI, configure a dedicated AWS identity, review `terraform plan`, and only then apply. **These projects are source-code examples and have not been deployed to an AWS account.** AWS resources can incur charges. Run the documented cleanup steps when finished.

## About
Prathamesh Kulkarni — AWS Certified Solutions Architect – Associate; Cloud Engineer Intern. See [my GitHub profile](https://github.com/Prathamesh2400) and [LinkedIn](https://www.linkedin.com/in/prathamesh-kulkarni-150b39352).
