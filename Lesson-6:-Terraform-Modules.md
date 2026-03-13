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



## LAB:- Step-by-Step Lesson 6 Lab (Modules)

### Step 1 — Create Module Directory

venkat@ubuntu-srelab:~/terraform-zero$ mkdir -p modules/localfile

venkat@ubuntu-srelab:~/terraform-zero$ rm *.txt
venkat@ubuntu-srelab:~/terraform-zero$ tree
.
├── dev.tfvars
├── Explicit_Dependencies
├── Implicit_Dependencies
├── main.tf
├── modules
│   └── localfile
├── outputs.tf
├── terraform.tfstate
├── terraform.tfstate.backup
├── terraform.tfstate.d
│   ├── dev
│   │   ├── terraform.tfstate
│   │   └── terraform.tfstate.backup
│   ├── prod
│   │   ├── terraform.tfstate
│   │   └── terraform.tfstate.backup
│   └── test
│       ├── terraform.tfstate
│       └── terraform.tfstate.backup
├── terraform.tfvars
└── variables.tf

6 directories, 15 files
venkat@ubuntu-srelab:~/terraform-zero$

### Step 2 — Create Module main.tf

venkat@ubuntu-srelab:~/terraform-zero$ vi modules/localfile/main.tf
resource "local_file" "file" {
  filename = var.filename
  content  = var.content
}

save and exit

### Step 3 — Create Module variables.tf

venkat@ubuntu-srelab:~/terraform-zero$ vi modules/localfile/variables.tf
variable "filename" {}
variable "content" {}

save and exit

Now your module is ready.

### Step 4 — Modify Root main.tf

Edit your root main.tf.

Replace everything with:

venkat@ubuntu-srelab:~/terraform-zero$ vi main.tf
module "workspace_file" {
  source   = "./modules/localfile"
  filename = "${terraform.workspace}.txt"
  content  = "Hello from ${terraform.workspace}"
}

save and exit

Now the root module calls your custom module.

### Step 5 — Initialize Modules

Now run:
venkat@ubuntu-srelab:~/terraform-zero$ terraform init
Initializing the backend...
Initializing modules...
- workspace_file in modules/localfile
Initializing provider plugins...
- Reusing previous version of hashicorp/local from the dependency lock file
- Using previously-installed hashicorp/local v2.7.0

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
venkat@ubuntu-srelab:~/terraform-zero$

<img width="1056" height="426" alt="image" src="https://github.com/user-attachments/assets/a4af05be-326f-4913-9f48-212ac4ea4655" />


### Step 6 — Plan

Run:

terraform plan

<img width="1316" height="512" alt="image" src="https://github.com/user-attachments/assets/ad109040-bb65-495a-930b-9b004d12cfab" />


terraform apply

<img width="1263" height="687" alt="image" src="https://github.com/user-attachments/assets/b4d1cd2e-52a9-493c-9a43-9c3416109e8e" />


### One Small Check (Optional but Good Practice)

<img width="997" height="606" alt="image" src="https://github.com/user-attachments/assets/4acd4340-f25d-4836-86c5-78488f91d01f" />


<img width="633" height="78" alt="image" src="https://github.com/user-attachments/assets/bc8a8a4d-9546-4988-95ca-30739b27ea8e" />


<img width="873" height="563" alt="image" src="https://github.com/user-attachments/assets/7586c14e-03f7-4a5e-a4b7-060b1544cb2b" />

<img width="873" height="563" alt="image" src="https://github.com/user-attachments/assets/764f063e-2ec4-4ed0-ab19-15ceedb88d96" />

This proves three important Terraform concepts are working correctly.

### 1️⃣ Workspace Isolation

Each workspace maintains its own state.

Example:

terraform workspace select dev

State file used internally:

terraform.tfstate.d/dev/terraform.tfstate

When you switch:

terraform workspace select prod

Terraform now reads:

terraform.tfstate.d/prod/terraform.tfstate

So each workspace manages separate infrastructure.

### 2️⃣ Dynamic Resource Creation Using Workspace

Your module configuration:

module "workspace_file" {
  source   = "./modules/localfile"
  filename = "${terraform.workspace}.txt"
  content  = "Hello from ${terraform.workspace}"
}

Terraform automatically replaces:

${terraform.workspace}

Example results:

Workspace	File Created
dev	dev.txt
prod	prod.txt
test	test.txt

<img width="691" height="795" alt="image" src="https://github.com/user-attachments/assets/cb7be75c-ad36-48d9-9c3e-5b8d38f6cff1" />


### 3️⃣ Module Is Working Correctly

Your resource is now created through the module:

module.workspace_file.local_file.file

Which means:

Root module
   ↓
workspace_file module
   ↓
local_file resource

This is exactly how real Terraform projects are structured.

Your Lab Status
Concept	Status
Terraform CLI	✅
Providers	✅
Resources	✅
Dependencies	✅
Variables	✅
Workspaces	✅
Modules	✅
Outputs	✅

You have completed all Terraform fundamentals.
