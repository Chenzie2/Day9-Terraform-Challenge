# Day 9: Advanced Terraform Module Usage... Versioning, Gotchas, and Multi-Environment Reuse

Part of my 30 Day Terraform Challenge journey with AWS AI/ML UserGroup Kenya, Meru HashiCorp User Group, and EveOps.

## What I Built Today

Versioned the webserver cluster module from Day 8, pushed it to a standalone GitHub repository, and deployed different versions across dev and production environments.

## Project Structure
```
day9-terraform/
└── live/
    ├── dev/
    │   └── services/
    │       └── webserver-cluster/
    │           └── main.tf
    └── production/
        └── services/
            └── webserver-cluster/
                └── main.tf
```

## Module Repository

The reusable module lives in its own repository:
https://github.com/Chenzie2/terraform-aws-webserver-cluster

Versions available:
- v0.0.1 - initial release
- v0.0.2 - added enable_autoscaling variable

## Prerequisites

AWS CLI configured:
```bash
aws configure
```

Terraform installed:
```bash
terraform version
```

Existing S3 bucket and DynamoDB table for remote state from Day 6.

## How to Deploy Dev (uses v0.0.2)
```bash
cd live/dev/services/webserver-cluster
terraform init
terraform apply
```

## How to Deploy Production (uses v0.0.1)
```bash
cd live/production/services/webserver-cluster
terraform init
terraform apply
```

## How to Destroy
```bash
terraform destroy
```

Run from whichever environment directory you deployed from.

## Key Concepts

Version pinning guarantees every engineer pulls the exact same module code. Dev tests new versions first. Production stays pinned to the last validated version until the new version is confirmed stable.

## Author

Grace Zawadi, Software Engineer
[LinkedIn](https://www.linkedin.com/in/gracezawadi) | [Medium](https://medium.com/@gracezawadi24)

#30DayTerraformChallenge #AWSUserGroupKenya #EveOps
