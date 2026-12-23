# Terraform AWS VPC: Dev only, NAT enabled, S3 bootstrap

## What is included
- Reusable VPC module, two public and two private subnets, two AZs, IGW, public/private route tables, **one NAT Gateway + Elastic IP**.
- GitHub Actions workflow: PR plan, manual plan/apply/destroy; AWS access key/secret key from GitHub Secrets.
- Separate `bootstrap/` configuration creates a private encrypted versioned S3 bucket with public access blocked. Bootstrap state remains **local** and must be securely backed up. The bucket has `prevent_destroy` enabled.

## Region confirmed: us-east-1
The default region is `us-east-1` (N. Virginia), with subnet AZs `us-east-1a` and `us-east-1b`. Set the GitHub repository variable `AWS_REGION=us-east-1`. Verify both AZs are available in your AWS account.

## 1. Bootstrap the state bucket LOCALLY (one-time)
Install Terraform 1.10+ and AWS CLI, and configure your IAM access key securely (environment variables or local AWS profile). Use an IAM principal authorized to create S3 buckets, versioning, encryption, and public access block. From `bootstrap/`:

```bash
terraform init
terraform plan -var='bucket_name=YOUR-GLOBALLY-UNIQUE-STATE-BUCKET' -var='aws_region=YOUR_REGION'
terraform apply -var='bucket_name=YOUR-GLOBALLY-UNIQUE-STATE-BUCKET' -var='aws_region=YOUR_REGION'
```

Keep the local `bootstrap/terraform.tfstate` in a secure backup; **never commit it**. The main VPC workflow cannot create its own backend bucket, so bootstrap must run first.

## 2. Configure GitHub
Repository > Settings > Secrets and variables > Actions:
- **Secrets:** `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
- **Variables:** `TF_STATE_BUCKET` (exact name created above), `AWS_REGION` (chosen AWS region)

Configure GitHub environments `dev-plan` and `dev`; protect `dev` with required reviewers. Ensure the IAM principal has VPC/EC2 networking permissions, S3 state read/write, and S3 lockfile permissions. Never use root credentials. Avoid exposing secrets to untrusted pull requests.

## 3. Deploy
Push repository. Go to Actions > Terraform AWS VPC > Run workflow and choose `plan`, then `apply`. To remove VPC resources, choose `destroy` (does not destroy the state bucket). PRs run plan for trusted contributors. Confirm that the selected region supports your AZs.

## Local VPC usage
Copy `environments/dev/backend.hcl.example` to `backend.hcl` and set its values. In `environments/dev` run:

```bash
terraform init -backend-config=backend.hcl
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

## Costs and limitations
- NAT Gateway incurs hourly and data processing charges while provisioned. Default is **enabled** per request.
- One NAT Gateway serves both AZs; this is not highly available. For production use one per AZ and separate private route tables.
- The workflow uses long-lived IAM keys as requested. Prefer least-privilege IAM, rotation, and protected environments; OIDC is generally safer.
- `destroy` uses `-auto-approve` only after manual dispatch and any configured environment approval.
- Terraform binary is not included; Terraform validation was not executed during packaging.
