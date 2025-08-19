# terraform-aws-s3-bucket

A simple Terraform module to create an AWS S3 bucket.

## Usage

```hcl
module "s3_bucket" {
  source      = "SaintClair33/s3-bucket-mr/aws"
  bucket_name = "my-bucket"
}
``` 