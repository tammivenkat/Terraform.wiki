🧠 What You Will Learn Now

Modules = Reusable Infrastructure Code

Instead of writing everything in one file:

resource "aws_vpc" ...
resource "aws_subnet" ...
resource "aws_instance" ...

👉 You will structure like this:

modules/
   ├── vpc/
   ├── subnet/
   ├── ec2/
🎯 Real-World Benefit

Reuse same VPC in multiple environments

Clean, readable code

Team collaboration

Production-grade architecture

🧪 What We Will Build

👉 Same infra, but modular:

VPC module

Subnet module

EC2 module


### 🚀 Step 1 – Folder Structure
mkdir -p terraform-modules-project/modules/vpc
mkdir -p terraform-modules-project/modules/ec2
cd terraform-modules-project

### 🚀 Step 2 – Root Files

Create:

touch main.tf variables.tf provider.tf

### 🔥 Step 3 – Configure Provider
provider.tf
provider "aws" {
  region = "us-east-1"
}

### 🚀 Step 3 – VPC Module (modules/vpc/main.tf)

Start with:

resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = "module-vpc"
  }
}


### 🚀 Step 4 – variables (modules/vpc/variables.tf)
variable "vpc_cidr" {}

### 🚀 Step 5 – Root main.tf
module "vpc" {
  source   = "./modules/vpc"
  vpc_cidr = "10.0.0.0/16"
}


🏗️ Real-World Structure

Companies separate things like this:

terraform/
   ├── bootstrap/        ← S3 + DynamoDB (backend setup)
   ├── network/          ← VPC, subnets
   ├── compute/          ← EC2
   └── modules/          ← reusable code




🔥 Step 1 – Setup Base Files

Inside your new directory:

touch provider.tf backend.tf main.tf variables.tf
mkdir -p modules/vpc
🔥 Step 2 – Configure Provider
provider.tf
provider "aws" {
  region = "us-east-1"
}
🔥 Step 3 – Configure Remote Backend
backend.tf
terraform {
  backend "s3" {
    bucket         = "venkat-terraform-state-bucket-001"
    key            = "modules-project/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"
  }
}

👉 Same S3 bucket, new state path = clean design

🔥 Step 4 – Create VPC Module

Go inside module folder:

cd modules/vpc
touch main.tf variables.tf outputs.tf
✅ modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = "module-vpc"
  }
}
✅ modules/vpc/variables.tf
variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type        = string
}
✅ modules/vpc/outputs.tf
output "vpc_id" {
  value = aws_vpc.main.id
}
🔥 Step 5 – Call Module from Root

Go back:

cd ../../
✅ main.tf
module "vpc" {
  source   = "./modules/vpc"
  vpc_cidr = "10.0.0.0/16"
}
🔥 Step 6 – Initialize & Run
terraform init
terraform plan
terraform apply
🧠 What You Just Did (Very Important)

You created:

✔ Reusable module
✔ Input variables
✔ Output values
✔ Clean structure

🎯 Expected Result

Terraform should:

✔ Create a VPC in AWS
✔ Store state in Amazon S3
✔ Lock state using Amazon DynamoDB

🚀 Next Step (After You Confirm)

We will:

👉 Add Subnet Module
👉 Pass vpc_id from VPC → Subnet (dependency handling 🔥)

Your Task

Run:

terraform init
terraform apply

Then tell me:

👉 “VPC module working”

If any error comes — share it, we’ll debug like real engineers 😎

No errors,       venkat@ubuntu-srelab:~/terraform-modules-project$ terraform apply
Acquiring state lock. This may take a few moments...
module.vpc.aws_vpc.main: Refreshing state... [id=vpc-0e8b6fe34a4241707]

No changes. Your infrastructure matches the configuration.

Terraform has compared your real infrastructure against your configuration and found no differences, so no changes are needed.
Releasing state lock. This may take a few moments...

Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
venkat@ubuntu-srelab:~/terraform-modules-project$

Excellent, Venkat 👏 — this is exactly what we want to see.

🧠 What Just Happened
No changes. Your infrastructure matches the configuration.

👉 This means:

✔ Your module is working perfectly
✔ Terraform is reading state from Amazon S3
✔ State locking via Amazon DynamoDB is working
✔ Infra already exists → so no changes needed

👉 This is idempotency (core Terraform concept)

🔥 Now We Level Up (Important)

So far:

✔ You created a VPC module
❗ But it's still isolated

Now we build real dependency flow:

🚀 Next Step – Subnet Module (Dependency Magic)

We will:

👉 Create subnet module
👉 Pass vpc_id from VPC → Subnet
👉 Learn module-to-module communication

🔥 Step 1 – Create Subnet Module
mkdir -p modules/subnet
cd modules/subnet
touch main.tf variables.tf outputs.tf
✅ modules/subnet/main.tf
resource "aws_subnet" "public_subnet" {
  vpc_id     = var.vpc_id
  cidr_block = var.subnet_cidr

  tags = {
    Name = "module-public-subnet"
  }
}
✅ modules/subnet/variables.tf
variable "vpc_id" {
  description = "VPC ID from VPC module"
  type        = string
}

variable "subnet_cidr" {
  description = "Subnet CIDR"
  type        = string
}
✅ modules/subnet/outputs.tf
output "subnet_id" {
  value = aws_subnet.public_subnet.id
}
🔥 Step 2 – Update Root main.tf

Modify your root main.tf:

module "vpc" {
  source   = "./modules/vpc"
  vpc_cidr = "10.0.0.0/16"
}

module "subnet" {
  source      = "./modules/subnet"
  vpc_id      = module.vpc.vpc_id   # 🔥 dependency link
  subnet_cidr = "10.0.1.0/24"
}
🧠 VERY IMPORTANT CONCEPT
vpc_id = module.vpc.vpc_id

👉 This means:

VPC module → produces output → subnet module consumes it

👉 This is how real Terraform architecture works

🚀 Step 3 – Run
terraform plan
terraform apply
🎯 Expected Result

✔ Subnet created inside VPC
✔ Automatic dependency handling
✔ No manual linking needed

🔥 What You Are Learning Now

You just moved into:

Basic Terraform ❌
Modular Infrastructure Design ✅
After Execution

Tell me:

👉 “Subnet module working”

Then we go next level:

🔥 EC2 module + full web server (final architecture)

<img width="980" height="217" alt="image" src="https://github.com/user-attachments/assets/9db042af-2cc1-4ea5-b047-b744e4a0ad5a" />



<img width="1912" height="197" alt="image" src="https://github.com/user-attachments/assets/57143ffa-a73e-4170-9b8c-5a605c4c848a" />




