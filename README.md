# terraform-aws-s3-bucket

A simple Terraform module to create an AWS S3 bucket.

## Usage

```hcl
module "s3_bucket" {
  source      = "aws_s3_bucket/s3-bucket-bg/aws"
  bucket_name = "my-bucket"
}
``` 