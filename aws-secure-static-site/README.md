# Secure Static Website Hosting on AWS with S3, CloudFront and IAM

This Terraform project hosts a static site in a private S3 bucket and serves it globally through CloudFront using Origin Access Control (OAC). The bucket is not public; CloudFront is the only intended reader.

## Prerequisites
- Terraform >= 1.6
- AWS CLI v2 with an IAM identity permitted to create S3, CloudFront, and IAM resources

## Deploy
```bash
cd aws-secure-static-site
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
# Review the plan and charges before applying
terraform apply tfplan
```

Upload the sample site:
```bash
aws s3 sync site/ s3://$(terraform output -raw bucket_name)/ --delete
```

Open `terraform output -raw cloudfront_url`. CloudFront may take several minutes to deploy.

## Cleanup
```bash
aws s3 rm s3://$(terraform output -raw bucket_name)/ --recursive
terraform destroy
```

CloudFront distributions can incur ongoing charges. Delete uploaded objects before destroying the bucket. This project is source code only and has not been deployed to an AWS account.

## Security design
- S3 Block Public Access is fully enabled.
- S3 bucket ownership controls disable ACLs.
- CloudFront Origin Access Control signs origin requests.
- Bucket policy grants `s3:GetObject` only to the specific CloudFront distribution.
- TLS is enforced for viewers with HTTPS redirect.

For a custom domain, add an ACM certificate in `us-east-1`, Route 53 records, and configure the distribution aliases.
