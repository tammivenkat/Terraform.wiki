In real environments, Terraform code must support:

Multiple environments (dev / test / prod)
Different configurations
Clean project organization

This lesson explains how teams structure Terraform projects.

### 1️⃣ Terraform Project Structure

Terraform loads all .tf files in the directory automatically.

Example project:

terraform-zero/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── dev.tfvars
├── prod.tfvars
└── terraform.tfstate

<img width="872" height="272" alt="image" src="https://github.com/user-attachments/assets/e38db248-0fd8-4eaf-8482-4df8b03f09a8" />


Meaning of each file:

File	Purpose
main.tf	main infrastructure resources
variables.tf	variable definitions
outputs.tf	outputs after deployment
*.tfvars	environment variable values
terraform.tfstate	infrastructure state

Important:

Terraform merges all .tf files into one configuration.

File names are just for organization.

### 2️⃣ Using .tfvars Files

Instead of typing variables manually every time:

terraform apply -var="username=Venkat"

We store them in a tfvars file.

Create:

dev.tfvars

Example:

username = "Venkat-dev"
filename = "dev-file.txt"

Now run Terraform using this file:

terraform apply -var-file="dev.tfvars"

Terraform will read variables from that file.

### 3️⃣ Multiple Environment Example

You can create different tfvars files.

Example project:

terraform-zero/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── dev.tfvars
├── stage.tfvars
└── prod.tfvars

Example contents:

dev.tfvars
username = "venkat-dev"
filename = "dev.txt"
prod.tfvars
username = "venkat-prod"
filename = "prod.txt"

Execution:

terraform apply -var-file="dev.tfvars"

or

terraform apply -var-file="prod.tfvars"

Same code → different environment behavior.

### 4️⃣ Variable Precedence (Very Important)

Terraform decides variable values using this priority:

Lowest priority → Highest priority

Default values in variables.tf
        ↓
terraform.tfvars
        ↓
*.auto.tfvars
        ↓
-var-file
        ↓
-var (CLI)

Meaning:

If you run:

terraform apply -var="username=override"

This will override everything else.

### 5️⃣ terraform.tfvars (Automatic Loading)

Terraform automatically loads this file:

terraform.tfvars

Example:

username = "venkat-auto"
filename = "auto.txt"

Now you can run:

terraform apply

No need to specify -var-file.

### 6️⃣ .gitignore for Terraform

Never commit these files to Git:

terraform.tfstate
terraform.tfstate.backup
.terraform/

Example .gitignore:

.terraform/
*.tfstate
*.tfstate.backup

This prevents sensitive infrastructure data from leaking.

Lesson 4 Summary

You learned:

Concept	Purpose
Project structure	organize Terraform code
tfvars files	store environment variables
Multiple environments	dev / stage / prod configs
Variable precedence	override behavior
terraform.tfvars	auto variable loading
Quick Knowledge Check

Suppose we have this variable:

variable "environment" {
  default = "dev"
}

And we also have:

dev.tfvars
environment = "development"

Now we run:

terraform apply -var="environment=production"

What will be the final value of environment?

A) dev
B) development
C) production

Think about the variable precedence rule we just discussed.