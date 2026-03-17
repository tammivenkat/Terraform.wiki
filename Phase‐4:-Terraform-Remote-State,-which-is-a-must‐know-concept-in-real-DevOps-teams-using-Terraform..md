Now we move to Project-4: Terraform Remote State, which is a must-know concept in real DevOps teams using Terraform.

Right now your Terraform state is stored locally:

terraform.tfstate

This works for learning, but in companies multiple engineers collaborate, so the state must be stored remotely.

Why Remote State Is Required

If two engineers run Terraform from different machines:

Engineer A → terraform apply
Engineer B → terraform apply

Without shared state:

❌ Infrastructure conflicts
❌ Resource duplication
❌ Accidental deletion

So teams store state in:

Amazon S3 → stores Terraform state file

Amazon DynamoDB → provides state locking

Remote State Architecture
Terraform CLI
      │
      ▼
S3 Bucket
(terraform.tfstate stored here)
      │
      ▼
DynamoDB Table
(State Locking)

Now Terraform becomes team-safe.

Step 1 — Create New Project

Create a new folder:

mkdir terraform-backend-lab
cd terraform-backend-lab

Create files:

touch provider.tf backend.tf s3.tf dynamodb.tf
Step 2 — Provider Configuration

Open:

nano provider.tf

Add:

provider "aws" {
  region = "us-east-1"
}
Step 3 — Create S3 Bucket (State Storage)

Open:

nano s3.tf

Add:

resource "aws_s3_bucket" "terraform_state" {

  bucket = "venkat-terraform-state-bucket-12345"

  tags = {
    Name = "Terraform State Bucket"
  }

}

⚠️ Important:
S3 bucket names must be globally unique, so you may adjust the name slightly.

Example:

venkat-terraform-state-2026
Step 4 — Create DynamoDB Table (State Locking)

Open:

nano dynamodb.tf

Add:

resource "aws_dynamodb_table" "terraform_lock" {

  name         = "terraform-lock-table"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }

}

This table prevents two Terraform runs at the same time.

Step 5 — Configure Terraform Backend

Open:

nano backend.tf

Add:

terraform {

  backend "s3" {

    bucket         = "venkat-terraform-state-bucket-12345"
    key            = "terraform/state.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-lock-table"

  }

}

This tells Terraform to store state remotely.

Step 6 — Initialize Terraform

Run:

terraform init

Expected message:

Terraform has been successfully initialized!

Terraform will configure the remote backend.

Step 7 — Deploy Backend Infrastructure

Run:

terraform apply

Approve:

yes

Terraform will create:

S3 bucket

DynamoDB table

Step 8 — Verify in AWS

Open AWS Management Console

Check:

S3
S3 → Buckets → venkat-terraform-state-xxxx
DynamoDB
DynamoDB → Tables → terraform-lock-table
What You Just Built

You created a professional Terraform backend architecture:

Terraform
    │
    ▼
S3 Bucket
(terraform.tfstate)
    │
    ▼
DynamoDB Table
(State Lock)

This is used in almost every enterprise Terraform project.

Next Level (Very Powerful)

Next we will upgrade your Terraform skills to professional DevOps architecture:

Project-5

Terraform Modules

Reusable infrastructure like:

modules/
   vpc/
   ec2/
   security-group/

This is how companies manage thousands of resources cleanly.

✅ First complete this lab.

Run:

terraform init
terraform apply

Then paste the output here.




<img width="1326" height="1036" alt="image" src="https://github.com/user-attachments/assets/eff35389-77a4-4399-95fb-77924070d55f" />



# LAB PHASE 4:-

When you ran Terraform, it created a local file called:

terraform.tfstate

This file stores the entire infrastructure state of your Amazon Web Services resources.

Example:

Terraform State
   │
   ├── VPC ID
   ├── Subnet ID
   ├── Security Group
   ├── EC2 Instance
   └── Public IP

If this file is lost or corrupted → Terraform cannot manage the infrastructure properly.

In real companies, multiple engineers run Terraform, so storing state locally is dangerous.

Solution: Remote State

We store the Terraform state in:

Amazon S3 → state file storage

Amazon DynamoDB → state locking

Architecture:

Terraform
   │
   ▼
S3 Bucket (terraform state file)
   │
   ▼
DynamoDB Table (state lock)

Benefits:

✔ Team collaboration
✔ Prevent concurrent changes
✔ Secure centralized state
✔ Disaster recovery

Step 1 — Create a New Terraform Project

We will keep this separate from your previous project.

mkdir terraform-remote-state
cd terraform-remote-state

Create files:

touch provider.tf backend.tf s3.tf dynamodb.tf

Check:

ls

Expected:

provider.tf
backend.tf
s3.tf
dynamodb.tf

<img width="1224" height="266" alt="image" src="https://github.com/user-attachments/assets/322c386a-037c-42ad-b7f9-c0a85b5add49" />


Step 2 — Provider Configuration

Open:

nano provider.tf

Add:

provider "aws" {
  region = "us-east-1"
}
Step 3 — Create S3 Bucket (Terraform State Storage)

Open:

nano s3.tf

Add:

resource "aws_s3_bucket" "terraform_state" {

  bucket = "venkat-terraform-state-bucket-001"

  tags = {
    Name = "Terraform State Bucket"
  }

}

⚠️ Important:

S3 bucket names must be globally unique.
If it fails, change slightly like:

venkat-tf-state-78945
Step 4 — Create DynamoDB Table (State Locking)

Open:

nano dynamodb.tf

Add:

resource "aws_dynamodb_table" "terraform_locks" {

  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }

}

This prevents two engineers running terraform apply at the same time.

Step 5 — Configure Terraform Backend

Open:

nano backend.tf

Add:

terraform {

  backend "s3" {
    bucket         = "venkat-terraform-state-bucket-001"
    key            = "terraform/state"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"
  }

}
Step 6 — Initialize Terraform

Run:

terraform init

Terraform will initialize the backend.

Step 7 — Deploy

Run:

terraform apply

Approve:

yes

Terraform will create:

S3 bucket

DynamoDB table

Step 8 — Verify

Go to AWS Management Console

Check:

S3
S3 → venkat-terraform-state-bucket-001
DynamoDB
DynamoDB → terraform-state-lock
What You Just Learned

You now understand one of the most critical Terraform enterprise practices:

Local State ❌
Remote State ✅

Every DevOps team uses Amazon S3 for Terraform state.

