We’ll go in small, confidence-building steps, with hands-on labs you can run on your Windows laptop (no AWS charges at first).

Phase 1: Terraform Foundations (Day 1–2)

Goal: Understand what Terraform actually does

You’ll learn:

What Terraform is & how it works (HCL, state, providers)

Terraform vs Ansible vs ARM/CloudFormation

Core blocks:

provider

resource

variable

output

Terraform workflow:

terraform init
terraform plan
terraform apply
terraform destroy

✅ Lab: Create local resources (safe & free)

Phase 2: Terraform on Your Laptop (Free setup)

Since you already asked about hypervisor + Ubuntu, we’ll use:

Option A (Recommended for you)
👉 Terraform + Docker provider on Ubuntu
(No cloud, 100% free)

Option B
👉 Terraform + Local provider

This keeps learning focused, not billing 💸

Phase 3: Terraform with Cloud (Later)

Only when you’re confident:

AWS Free Tier

IAM user + least privilege

EC2, VPC, Security Groups

Remote state (S3 + DynamoDB)

Phase 4: Terraform + Kubernetes (Your end goal)

Perfect for your K8s labs:

Terraform → create infra

Terraform → deploy K8s resources

Terraform vs Helm

Real-world DevOps patterns

