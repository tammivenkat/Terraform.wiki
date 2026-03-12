### Part 1: Why Variables are Needed

Imagine this hard-coded configuration:

resource "local_file" "example" {
  filename = "hello.txt"
  content  = "Hello Venkat"
}

Problems:

Cannot reuse code
Cannot switch environments
Cannot parameterize deployments

Solution → Variables

Variables allow you to change behavior without changing code.

### Part 2: Creating Variables

Create a file:

variables.tf

Example:

variable "username" {
  description = "Name used inside file"
  type        = string
  default     = "Venkat"
}

variable "filename" {
  description = "File name to create"
  type        = string
  default     = "hello.txt"
}

Important parts:

Field	Meaning
description	human readable explanation
type	data type
default	fallback value

<img width="871" height="586" alt="image" src="https://github.com/user-attachments/assets/6c8c556c-440e-4234-9a89-c4cc460d156f" />



### Part 3: Using Variables in Resources

Now update main.tf.

Example:

resource "local_file" "example" {
  filename = var.filename
  content  = "Hello ${var.username}"
}

Key syntax:

var.variable_name

Example:

var.username
var.filename

<img width="873" height="505" alt="image" src="https://github.com/user-attachments/assets/48ce283a-9c27-40ec-9fcd-8cae0029345c" />



### Part 4: Running Terraform

Run:

terraform plan

Then:

terraform apply

Terraform creates:

hello.txt

Inside the file:

Hello Venkat
Part 5: Overriding Variables

You can change variables without editing code.

Example:

terraform apply -var="username=LittleVille"

Now the file content becomes:

Hello LittleVille

This is very useful in:

CI/CD pipelines

Dev / Test / Prod environments

Part 6: Terraform Outputs

Outputs allow Terraform to display information after deployment.

Create file:

outputs.tf

Example:

output "file_name_created" {
  description = "Name of file created"
  value       = local_file.example.filename
}

Run:

terraform apply

Output example:

Outputs:

file_name_created = "hello.txt"

Outputs are often used to display:

Load balancer DNS

Public IP address

Database endpoint

Kubernetes cluster endpoint

Part 7: Terraform State (VERY IMPORTANT)

Terraform stores infrastructure metadata in:

terraform.tfstate

This file contains:

resources created

resource IDs

metadata

dependencies

Example simplified state:

local_file.example

Terraform uses this state to know:

what exists

what needs to change

what must be destroyed

Part 8: Golden Rule

Terraform works by comparing:

Configuration (.tf files)
        VS
State (terraform.tfstate)
        VS
Real Infrastructure

Based on differences, Terraform decides to:

Create
Update
Destroy

