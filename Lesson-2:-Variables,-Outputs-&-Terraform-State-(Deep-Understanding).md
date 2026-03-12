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

venkat@ubuntu-srelab:~/terraform-zero$ terraform plan

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # local_file.example will be created
  + resource "local_file" "example" {
      + content              = "Hello Venkat"
      + content_base64sha256 = (known after apply)
      + content_base64sha512 = (known after apply)
      + content_md5          = (known after apply)
      + content_sha1         = (known after apply)
      + content_sha256       = (known after apply)
      + content_sha512       = (known after apply)
      + directory_permission = "0777"
      + file_permission      = "0777"
      + filename             = "hello.txt"
      + id                   = (known after apply)
    }

  # local_file.hello will be created
  + resource "local_file" "hello" {
      + content              = "Hello Venkat, we just started and Terraform is working!"
      + content_base64sha256 = (known after apply)
      + content_base64sha512 = (known after apply)
      + content_md5          = (known after apply)
      + content_sha1         = (known after apply)
      + content_sha256       = (known after apply)
      + content_sha512       = (known after apply)
      + directory_permission = "0777"
      + file_permission      = "0777"
      + filename             = "hello.txt"
      + id                   = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply"
now.
venkat@ubuntu-srelab:~/terraform-zero$


Then:

terraform apply

Terraform creates:

hello.txt

Inside the file:

Hello Venkat

venkat@ubuntu-srelab:~/terraform-zero$ terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # local_file.example will be created
  + resource "local_file" "example" {
      + content              = "Hello Venkat"
      + content_base64sha256 = (known after apply)
      + content_base64sha512 = (known after apply)
      + content_md5          = (known after apply)
      + content_sha1         = (known after apply)
      + content_sha256       = (known after apply)
      + content_sha512       = (known after apply)
      + directory_permission = "0777"
      + file_permission      = "0777"
      + filename             = "hello.txt"
      + id                   = (known after apply)
    }

  # local_file.hello will be created
  + resource "local_file" "hello" {
      + content              = "Hello Venkat, we just started and Terraform is working!"
      + content_base64sha256 = (known after apply)
      + content_base64sha512 = (known after apply)
      + content_md5          = (known after apply)
      + content_sha1         = (known after apply)
      + content_sha256       = (known after apply)
      + content_sha512       = (known after apply)
      + directory_permission = "0777"
      + file_permission      = "0777"
      + filename             = "hello.txt"
      + id                   = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

local_file.hello: Creating...
local_file.example: Creating...
local_file.hello: Creation complete after 0s [id=c00163e2c065cbda359a7ef068e7ff9f947b2612]
local_file.example: Creation complete after 0s [id=d2305a24759d62c5455b828cfa0095e0462ec197]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
venkat@ubuntu-srelab:~/terraform-zero$ ls
hello.txt  main-1.tf  main.tf  terraform.tfstate  terraform.tfstate.backup  variables.tf
venkat@ubuntu-srelab:~/terraform-zero$ ll
total 40
drwxrwxr-x  3 venkat venkat 4096 Mar 12 16:49 ./
drwxr-x--- 21 venkat venkat 4096 Mar 12 00:32 ../
-rwxrwxr-x  1 venkat venkat   12 Mar 12 16:49 hello.txt*
-rw-rw-r--  1 venkat venkat  271 Mar 12 12:56 main-1.tf
-rw-rw-r--  1 venkat venkat   99 Mar 12 16:46 main.tf
drwxr-xr-x  3 venkat venkat 4096 Mar 12 00:34 .terraform/
-rw-r--r--  1 venkat venkat 1182 Mar 12 00:34 .terraform.lock.hcl
-rw-rw-r--  1 venkat venkat 3108 Mar 12 16:49 terraform.tfstate
-rw-rw-r--  1 venkat venkat  181 Mar 12 16:49 terraform.tfstate.backup
-rw-rw-r--  1 venkat venkat  226 Mar 12 16:45 variables.tf
venkat@ubuntu-srelab:~/terraform-zero$ cat hello.txt
Hello Venkat
venkat@ubuntu-srelab:~/terraform-zero$




### Part 5: Overriding Variables

You can change variables without editing code.

Example:

terraform apply -var="username=LittleVille"

Now the file content becomes:

Hello LittleVille

venkat@ubuntu-srelab:~/terraform-zero$ terraform apply -var="username=LittleVille"
local_file.hello: Refreshing state... [id=c00163e2c065cbda359a7ef068e7ff9f947b2612]
local_file.example: Refreshing state... [id=d2305a24759d62c5455b828cfa0095e0462ec197]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create
-/+ destroy and then create replacement

Terraform will perform the following actions:

  # local_file.example must be replaced
-/+ resource "local_file" "example" {
      ~ content              = "Hello Venkat" -> "Hello LittleVille" # forces replacement
      ~ content_base64sha256 = "3QEzOvF1QOAFtSTrzD74/3SRQa7XHgbkO07smJttOHo=" -> (known after apply)
      ~ content_base64sha512 = "VsM2h6ZJN1hdfU8mSj0v6jx0hzgtDBqmzBLl+J/0wCiNTGEijmILWN7aRyQymRy6ofOrlnJRp5Y4fS63KolgYA==" -> (known after apply)
      ~ content_md5          = "8021d8fda4d91aec50f546937977e522" -> (known after apply)
      ~ content_sha1         = "d2305a24759d62c5455b828cfa0095e0462ec197" -> (known after apply)
      ~ content_sha256       = "dd01333af17540e005b524ebcc3ef8ff749141aed71e06e43b4eec989b6d387a" -> (known after apply)
      ~ content_sha512       = "56c33687a64937585d7d4f264a3d2fea3c7487382d0c1aa6cc12e5f89ff4c0288d4c61228e620b58deda472432991cbaa1f3ab967251a796387d2eb72a896060" -> (known after apply)
      ~ id                   = "d2305a24759d62c5455b828cfa0095e0462ec197" -> (known after apply)
        # (3 unchanged attributes hidden)
    }

  # local_file.hello will be created
  + resource "local_file" "hello" {
      + content              = "Hello Venkat, we just started and Terraform is working!"
      + content_base64sha256 = (known after apply)
      + content_base64sha512 = (known after apply)
      + content_md5          = (known after apply)
      + content_sha1         = (known after apply)
      + content_sha256       = (known after apply)
      + content_sha512       = (known after apply)
      + directory_permission = "0777"
      + file_permission      = "0777"
      + filename             = "hello.txt"
      + id                   = (known after apply)
    }

Plan: 2 to add, 0 to change, 1 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

local_file.example: Destroying... [id=d2305a24759d62c5455b828cfa0095e0462ec197]
local_file.example: Destruction complete after 0s
local_file.hello: Creating...
local_file.hello: Creation complete after 0s [id=c00163e2c065cbda359a7ef068e7ff9f947b2612]
local_file.example: Creating...
local_file.example: Creation complete after 0s [id=3051a7dfac9aff8bc6506d8bf34944d0aea7aec5]

Apply complete! Resources: 2 added, 0 changed, 1 destroyed.
venkat@ubuntu-srelab:~/terraform-zero$ ll
total 40
drwxrwxr-x  3 venkat venkat 4096 Mar 12 16:59 ./
drwxr-x--- 21 venkat venkat 4096 Mar 12 00:32 ../
-rwxrwxr-x  1 venkat venkat   17 Mar 12 16:59 hello.txt*
-rw-rw-r--  1 venkat venkat  271 Mar 12 12:56 main-1.tf
-rw-rw-r--  1 venkat venkat   99 Mar 12 16:46 main.tf
drwxr-xr-x  3 venkat venkat 4096 Mar 12 00:34 .terraform/
-rw-r--r--  1 venkat venkat 1182 Mar 12 00:34 .terraform.lock.hcl
-rw-rw-r--  1 venkat venkat 3114 Mar 12 16:59 terraform.tfstate
-rw-rw-r--  1 venkat venkat 3108 Mar 12 16:59 terraform.tfstate.backup
-rw-rw-r--  1 venkat venkat  226 Mar 12 16:45 variables.tf
venkat@ubuntu-srelab:~/terraform-zero$ cat hello.txt
Hello LittleVillevenkat@ubuntu-srelab:~/terraform-zero$


This is very useful in:

CI/CD pipelines
Dev / Test / Prod environments


### Part 6: Terraform Outputs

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

venkat@ubuntu-srelab:~/terraform-zero$ vi outputs.tf
venkat@ubuntu-srelab:~/terraform-zero$ terraform apply
local_file.example: Refreshing state... [id=3051a7dfac9aff8bc6506d8bf34944d0aea7aec5]
local_file.hello: Refreshing state... [id=c00163e2c065cbda359a7ef068e7ff9f947b2612]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create
-/+ destroy and then create replacement

Terraform will perform the following actions:

  # local_file.example must be replaced
-/+ resource "local_file" "example" {
      ~ content              = "Hello LittleVille" -> "Hello Venkat" # forces replacement
      ~ content_base64sha256 = "NFCFZQklyp9iQmIpzWdjdAkGpWCjnfl7ynE42MuiJsA=" -> (known after apply)
      ~ content_base64sha512 = "PKK9Quj82eLTI1P7nlvxRx+eTVOhvvw3VkQSxVDL3adKaGMPH8eC/DiikUwvizLmicPeiIdh/wr6ivhkg4sfqw==" -> (known after apply)
      ~ content_md5          = "6d051845c812a91c8ff30b222a2f9579" -> (known after apply)
      ~ content_sha1         = "3051a7dfac9aff8bc6506d8bf34944d0aea7aec5" -> (known after apply)
      ~ content_sha256       = "345085650925ca9f62426229cd6763740906a560a39df97bca7138d8cba226c0" -> (known after apply)
      ~ content_sha512       = "3ca2bd42e8fcd9e2d32353fb9e5bf1471f9e4d53a1befc37564412c550cbdda74a68630f1fc782fc38a2914c2f8b32e689c3de888761ff0afa8af864838b1fab" -> (known after apply)
      ~ id                   = "3051a7dfac9aff8bc6506d8bf34944d0aea7aec5" -> (known after apply)
        # (3 unchanged attributes hidden)
    }

  # local_file.hello will be created
  + resource "local_file" "hello" {
      + content              = "Hello Venkat, we just started and Terraform is working!"
      + content_base64sha256 = (known after apply)
      + content_base64sha512 = (known after apply)
      + content_md5          = (known after apply)
      + content_sha1         = (known after apply)
      + content_sha256       = (known after apply)
      + content_sha512       = (known after apply)
      + directory_permission = "0777"
      + file_permission      = "0777"
      + filename             = "hello.txt"
      + id                   = (known after apply)
    }

Plan: 2 to add, 0 to change, 1 to destroy.

Changes to Outputs:
  + file_name_created = "hello.txt"

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

local_file.example: Destroying... [id=3051a7dfac9aff8bc6506d8bf34944d0aea7aec5]
local_file.example: Destruction complete after 0s
local_file.hello: Creating...
local_file.hello: Creation complete after 0s [id=c00163e2c065cbda359a7ef068e7ff9f947b2612]
local_file.example: Creating...
local_file.example: Creation complete after 0s [id=d2305a24759d62c5455b828cfa0095e0462ec197]

Apply complete! Resources: 2 added, 0 changed, 1 destroyed.

Outputs:

file_name_created = "hello.txt"



Output example:

Outputs:

file_name_created = "hello.txt"

Outputs are often used to display:

Load balancer DNS
Public IP address
Database endpoint
Kubernetes cluster endpoint

### Part 7: Terraform State (VERY IMPORTANT)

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

### Part 8: Golden Rule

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

