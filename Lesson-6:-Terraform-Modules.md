This is one of the most important Terraform concepts used in real companies.

A module in Terraform is simply:

Reusable Terraform code

Instead of writing the same infrastructure again and again, we create a module once and reuse it.

### 1️⃣ Why Modules Are Needed

Without modules, your code might look like this:

resource "aws_instance" "dev_server" {
  instance_type = "t3.micro"
}

resource "aws_instance" "test_server" {
  instance_type = "t3.micro"
}

resource "aws_instance" "prod_server" {
  instance_type = "t3.large"
}

This becomes hard to maintain.

Instead, we create one reusable module.

### 2️⃣ Basic Module Structure

Example project:

terraform-project/
│
├── main.tf
├── variables.tf
│
└── modules/
      └── localfile/
            ├── main.tf
            ├── variables.tf
            └── outputs.tf

Here:

modules/localfile/

is our custom Terraform module.

### 3️⃣ Create Your First Module (Lab)

Let's do this on your machine.

Step 1 — Create Module Folder

Run:

mkdir -p modules/localfile
Step 2 — Create Module main.tf

Create file:

vi modules/localfile/main.tf

Add:

resource "local_file" "file" {
  filename = var.filename
  content  = var.content
}
Step 3 — Create Module variables.tf

Create:

vi modules/localfile/variables.tf

Add:

variable "filename" {}
variable "content" {}
### 4️⃣ Use the Module in Root Terraform

Now edit root main.tf:

vi main.tf

Example:

module "dev_file" {
  source   = "./modules/localfile"
  filename = "dev-module.txt"
  content  = "This file was created by Terraform module"
}
### 5️⃣ Run Terraform

Now run:

terraform init

You will see something like:

Initializing modules...

Then run:

terraform apply

Approve:

yes

Now check your folder:

ls

You should see:

dev-module.txt
### 6️⃣ Reuse the Module (Real Power)

Now add another module block:

module "test_file" {
  source   = "./modules/localfile"
  filename = "test-module.txt"
  content  = "Second file created using same module"
}

Run:

terraform apply

Now you will see:

dev-module.txt
test-module.txt

Same module → reused twice.

### 7️⃣ How Real Companies Use Modules

Enterprise Terraform projects look like this:

terraform/
│
├── environments/
│      ├── dev
│      ├── stage
│      └── prod
│
└── modules/
       ├── vpc
       ├── ec2
       ├── rds
       ├── s3
       └── security-group

Each module represents one infrastructure component.

### 8️⃣ Example Enterprise Module

Example EC2 module:

module "web_server" {
  source        = "../modules/ec2"
  instance_type = "t3.micro"
  environment   = "dev"
}

Same module used in:

dev
stage
prod
### 9️⃣ Terraform Module Sources

Modules can come from:

Source	Example
Local	./modules/vpc
Git	GitHub repo
Registry	Terraform public modules

Example registry module:

module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
}

Used by thousands of companies.