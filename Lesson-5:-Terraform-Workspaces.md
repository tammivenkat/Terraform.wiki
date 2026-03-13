Workspaces allow Terraform to use the same code but maintain different state files.

This helps manage environments like:

dev
test
prod

without duplicating Terraform code.

### 1️⃣ Default Workspace

When you initialize Terraform, it automatically creates a workspace called:

default

You can check it with:

terraform workspace show

Example output:

default
### 2️⃣ Listing Workspaces

Command:

terraform workspace list

Example output:

* default

* means the current active workspace.

### 3️⃣ Creating a New Workspace

Create a dev workspace:

terraform workspace new dev

Create a prod workspace:

terraform workspace new prod

Now check again:

terraform workspace list

Example:

* default
  dev
  prod

venkat@ubuntu-srelab:~/terraform-zero$ terraform workspace new dev
Created and switched to workspace "dev"!

You're now on a new, empty workspace. Workspaces isolate their state,
so if you run "terraform plan" Terraform will not see any existing state
for this configuration.
venkat@ubuntu-srelab:~/terraform-zero$ terraform workspace list
  default
* dev

venkat@ubuntu-srelab:~/terraform-zero$ terraform workspace new prod
Created and switched to workspace "prod"!

You're now on a new, empty workspace. Workspaces isolate their state,
so if you run "terraform plan" Terraform will not see any existing state
for this configuration.
venkat@ubuntu-srelab:~/terraform-zero$ terraform workspace list
  default
  dev
* prod

venkat@ubuntu-srelab:~/terraform-zero$ terraform workspace select dev
Switched to workspace "dev".
venkat@ubuntu-srelab:~/terraform-zero$ terraform workspace list
  default
* dev
  prod

venkat@ubuntu-srelab:~/terraform-zero$


### 4️⃣ Switching Workspaces

Switch to dev workspace:

terraform workspace select dev

Check:

terraform workspace show

Output:

dev

venkat@ubuntu-srelab:~/terraform-zero$ terraform workspace select dev
Switched to workspace "dev".
venkat@ubuntu-srelab:~/terraform-zero$ terraform workspace list
  default
* dev
  prod

venkat@ubuntu-srelab:~/terraform-zero$



Now Terraform operations will use the dev state file.

### 5️⃣ Workspace State Storage

Each workspace has its own state.

Example directory structure:

terraform.tfstate.d/
│
├── dev/
│   └── terraform.tfstate
│
└── prod/
    └── terraform.tfstate

<img width="855" height="608" alt="image" src="https://github.com/user-attachments/assets/9f2ec33f-e7ef-45bb-b525-587a8234ff9f" />



This means:

Workspace	Infrastructure
default	default environment
dev	dev infrastructure
prod	production infrastructure

Same Terraform code → different state files.

### 6️⃣ Using Workspace Name in Code

Terraform exposes the current workspace through:

terraform.workspace

Example:

resource "local_file" "example" {
  filename = "${terraform.workspace}.txt"
  content  = "Environment: ${terraform.workspace}"
}


Now behavior changes based on workspace.

Example Execution

If current workspace = dev

Terraform creates:

dev.txt

If workspace = prod

Terraform creates:

prod.txt
7️⃣ Destroying Resources Safely

If you run:

terraform destroy

Terraform only destroys resources in the current workspace state.

Example:

workspace = dev

Only dev infrastructure will be destroyed.

Production remains untouched.

8️⃣ When Workspaces Are Used

Workspaces are commonly used when:

same AWS account

same infrastructure design

small environment differences

Example:

dev
qa
prod
When Workspaces Are NOT Recommended

Large companies often avoid workspaces when:

using separate AWS accounts

strict security boundaries

complex infrastructure

Instead they use separate directories:

terraform/
   dev/
   stage/
   prod/
Lesson 5 Summary

You learned:

Concept	Purpose
Workspace	separate state environments
terraform workspace new	create workspace
terraform workspace select	switch workspace
terraform.workspace	reference workspace in code
Workspace state	separate infrastructure state