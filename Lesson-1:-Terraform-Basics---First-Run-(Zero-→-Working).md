We’ll do this on Ubuntu (works the same on VM / WSL).

### Step 1: What Terraform actually is (simple words)

Terraform is a tool that creates infrastructure using code.

Instead of clicking:

“Create VM”
“Create network”
“Create container”

You write code, and Terraform:

Reads it
Compares with reality
Creates / updates / deletes automatically

Think of it as:

kubectl for infrastructure

### Step 2: Install Terraform on Ubuntu

Open terminal and run exactly this:

sudo apt update
sudo apt install -y gnupg software-properties-common curl

Add HashiCorp key:

curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

Add repository:

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list

Install Terraform:

sudo apt update
sudo apt install terraform -y

Verify:

terraform -version

✅ You should see something like:

venkat@ubuntu-srelab:~$ terraform --version
Terraform v1.14.7
on linux_amd64
venkat@ubuntu-srelab:~$

Create a working folder:

mkdir terraform-zero
cd terraform-zero

Create your first Terraform file:

nano main.tf

Paste this exactly:

terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

provider "local" {}

Save & exit (CTRL + O, Enter, CTRL + X).

<img width="975" height="428" alt="image" src="https://github.com/user-attachments/assets/54590a70-0f9d-4faa-a764-cdd7a95394b8" />



### Step 4: Initialize Terraform (VERY IMPORTANT)

venkat@ubuntu-srelab:~/terraform-zero$ terraform init

Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/local versions matching "~> 2.5"...
- Installing hashicorp/local v2.7.0...
- Installed hashicorp/local v2.7.0 (signed by HashiCorp)
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
venkat@ubuntu-srelab:~/terraform-zero$

What just happened:

Terraform downloaded the local provider
Created .terraform/ directory
Prepared your workspace

You should see:

Terraform has been successfully initialized!

### Step 5: Create your first resource (a file)

Edit main.tf again:

nano main.tf

Add this below the provider:

resource "local_file" "hello" {
  filename = "hello.txt"
  content  = "Hello Venkat, we just started and Terraform is working!"
}

Final file should look like:

terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

provider "local" {}

resource "local_file" "hello" {
  filename = "hello.txt"
  content  = "Hello Venkat, we just started and Terraform is working!"
}

Save & exit.

### Step 6: See what Terraform plans to do
terraform plan

You’ll see:

venkat@ubuntu-srelab:~/terraform-zero$ terraform plan

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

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

Plan: 1 to add, 0 to change, 0 to destroy.

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply"
now.
venkat@ubuntu-srelab:~/terraform-zero$


+ create local_file.hello

👉 Terraform is saying:

“I will create a file called hello.txt”

### Step 7: Apply (this actually creates it)
terraform apply

Type:

yes

venkat@ubuntu-srelab:~/terraform-zero$ terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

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

Plan: 1 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

local_file.hello: Creating...
local_file.hello: Creation complete after 0s [id=c00163e2c065cbda359a7ef068e7ff9f947b2612]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
venkat@ubuntu-srelab:~/terraform-zero$



🎉 DONE!

Check:

ls
cat hello.txt

venkat@ubuntu-srelab:~/terraform-zero$ ls
hello.txt  main.tf  terraform.tfstate
venkat@ubuntu-srelab:~/terraform-zero$ cat hello.txt
Hello Venkat, we just started and Terraform is working!venkat@ubuntu-srelab:~/terraform-zero$

You just created infrastructure using code.


### Step 8: Destroy (cleanup)
terraform destroy

Type:

yes

File will be removed.

venkat@ubuntu-srelab:~/terraform-zero$ terraform destroy
local_file.hello: Refreshing state... [id=c00163e2c065cbda359a7ef068e7ff9f947b2612]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  # local_file.hello will be destroyed
  - resource "local_file" "hello" {
      - content              = "Hello Venkat, we just started and Terraform is working!" -> null
      - content_base64sha256 = "/FjLJ1d3+250f+Dhj9RbpOcGYJjrUW67SdMCbnt+sdM=" -> null
      - content_base64sha512 = "/OO8jFWQiW3imGz/NC+/dLvbTzMB+FBtc2G92yZBP46TenQvJhgZDylXI5EwYKmeY8izCLH9vPz4684IdEf4fg==" -> null
      - content_md5          = "7165058b4aefb616f5040f4518bf23ac" -> null
      - content_sha1         = "c00163e2c065cbda359a7ef068e7ff9f947b2612" -> null
      - content_sha256       = "fc58cb275777fb6e747fe0e18fd45ba4e7066098eb516ebb49d3026e7b7eb1d3" -> null
      - content_sha512       = "fce3bc8c5590896de2986cff342fbf74bbdb4f3301f8506d7361bddb26413f8e937a742f2618190f295723913060a99e63c8b308b1fdbcfcf8ebce087447f87e" -> null
      - directory_permission = "0777" -> null
      - file_permission      = "0777" -> null
      - filename             = "hello.txt" -> null
      - id                   = "c00163e2c065cbda359a7ef068e7ff9f947b2612" -> null
    }

Plan: 0 to add, 0 to change, 1 to destroy.

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

local_file.hello: Destroying... [id=c00163e2c065cbda359a7ef068e7ff9f947b2612]
local_file.hello: Destruction complete after 0s

Destroy complete! Resources: 1 destroyed.
venkat@ubuntu-srelab:~/terraform-zero$ ll
total 28
drwxrwxr-x  3 venkat venkat 4096 Mar 12 13:03 ./
drwxr-x--- 21 venkat venkat 4096 Mar 12 00:32 ../
-rw-rw-r--  1 venkat venkat  271 Mar 12 12:56 main.tf
drwxr-xr-x  3 venkat venkat 4096 Mar 12 00:34 .terraform/
-rw-r--r--  1 venkat venkat 1182 Mar 12 00:34 .terraform.lock.hcl
-rw-rw-r--  1 venkat venkat  181 Mar 12 13:03 terraform.tfstate
-rw-rw-r--  1 venkat venkat 1666 Mar 12 13:03 terraform.tfstate.backup
venkat@ubuntu-srelab:~/terraform-zero$ ls
main.tf  terraform.tfstate  terraform.tfstate.backup
venkat@ubuntu-srelab:~/terraform-zero$





What you learned (important)

main.tf → Terraform configuration

provider → where resources come from

resource → what to create

terraform init → setup

plan → preview

apply → create

destroy → delete

Terraform keeps state (we’ll cover this next)

Next lesson (Lesson 2)

