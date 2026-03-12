In this lesson you will learn:


terraform fmt (code formatting)
terraform validate (configuration validation)
Terraform dependency graph
Implicit dependencies

Explicit dependencies (depends_on)

### 1️⃣ Terraform Formatting (terraform fmt)

Terraform has a standard coding style.

Command:

terraform fmt

What it does:

Fixes spacing
Aligns arguments
Standardizes indentation

Example before formatting:

resource "local_file" "example"{
filename="hello.txt"
content="Hello Venkat"
}

After running terraform fmt:

resource "local_file" "example" {
  filename = "hello.txt"
  content  = "Hello Venkat"
}

Why this matters

In real projects:

multiple engineers write Terraform code
consistent formatting is required

Many teams run terraform fmt in CI pipelines.

### 2️⃣ Terraform Validation (terraform validate)

This command checks whether the configuration is syntactically valid.

Command:

terraform validate

Example output:

Success! The configuration is valid.
Example of validation error

Suppose you mistakenly write:

filename = var.filenam

Running:

terraform validate

venkat@ubuntu-srelab:~/terraform-zero$ vi main.tf
venkat@ubuntu-srelab:~/terraform-zero$ terraform validate
╷
│ Error: Reference to undeclared input variable
│
│   on main.tf line 2, in resource "local_file" "example":
│    2:   filename = var.filenae
│
│ An input variable with the name "filenae" has not been declared. Did you mean "filename"?
╵
venkat@ubuntu-srelab:~/terraform-zero$ vi main.tf
venkat@ubuntu-srelab:~/terraform-zero$ terraform validate
Success! The configuration is valid.

venkat@ubuntu-srelab:~/terraform-zero$



Terraform detects the error:

Reference to undeclared variable

This helps detect issues before infrastructure changes occur.

### 3️⃣ Terraform Dependency Graph

Terraform builds a dependency graph of all resources.

This determines:

creation order
modification order
deletion order

Example resources:

VPC
 └── Subnet
      └── EC2 Instance

Terraform automatically understands:

Create order:
VPC → Subnet → EC2

Destroy order:

EC2 → Subnet → VPC
### 4️⃣ Implicit Dependencies (Automatic)

Terraform detects dependencies automatically when one resource references another resource.

Example:

resource "local_file" "file1" {
  filename = "hello.txt"
  content  = "Hello"
}

resource "local_file" "file2" {
  filename = "info.txt"
  content  = local_file.file1.filename
}

Here:

file2 depends on file1

Terraform automatically creates:

file1 → file2

No manual dependency required.

### 5️⃣ Explicit Dependencies (depends_on)

Sometimes Terraform cannot detect dependency automatically.

In such cases we use:

depends_on

Example:

resource "local_file" "file1" {
  filename = "hello.txt"
  content  = "Hello"
}

resource "local_file" "file2" {
  filename = "info.txt"
  content  = "Second file"

  depends_on = [
    local_file.file1
  ]
}

Now Terraform will ensure:

file1 is created before file2
When depends_on is commonly used

Typical scenarios:

IAM role → policy attachment

Network → firewall rules

Kubernetes CRDs → custom resources

Load balancer → target group

Bonus: Viewing Terraform Dependency Graph

Terraform can generate a graph of dependencies.

Command:

terraform graph

This outputs a dependency graph representation.

Example concept:

local_file.file1
        ↓
local_file.file2

In advanced workflows, engineers visualize this graph using Graphviz.

Lesson 3 Summary

You learned:

Concept	Purpose
terraform fmt	format Terraform code
terraform validate	check configuration correctness
Dependency graph	determines resource execution order
Implicit dependency	automatic resource dependency
Explicit dependency	manual dependency using depends_on


