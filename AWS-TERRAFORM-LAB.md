## Phase 1 — Environment Setup

Before writing Terraform code, we must install the required tools.

### 1️⃣ Install AWS CLI

Terraform uses AWS credentials from AWS CLI.

On your Ubuntu machine:

sudo apt update
sudo apt install awscli -y

Verify:

aws --version

You should see something like:

venkat@ubuntu-srelab:~$ aws --version
aws-cli/1.22.34 Python/3.10.12 Linux/6.8.0-1044-azure botocore/1.23.34

### 2️⃣ Configure AWS Credentials

venkat@ubuntu-srelab:~$ aws configure
AWS Access Key ID [None]: AKIAR5KEUMANDHF7WJXJ
AWS Secret Access Key [None]: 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
Default region name [None]: us-east-1
Default output format [None]: json
venkat@ubuntu-srelab:~$
venkat@ubuntu-srelab:~$

### 3️⃣ Verify AWS Access

venkat@ubuntu-srelab:~$ aws sts get-caller-identity
{
    "UserId": "AIDAR5KEUMANE72YQELCM",
    "Account": "131677315098",
    "Arn": "arn:aws:iam::131677315098:user/tf-lab"
}
venkat@ubuntu-srelab:~$

## Phase 2 — Terraform Project Structure
Now we create a real DevOps Terraform project structure.

terraform-aws-lab/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
└── terraform.tfvars

Create directory:

mkdir terraform-aws-lab
cd terraform-aws-lab

venkat@ubuntu-srelab:~/terraform-aws-lab$ aws ec2 describe-instance-types \
--filters Name=free-tier-eligible,Values=true \
--query "InstanceTypes[].InstanceType"
[
    "c7i-flex.large",
    "t4g.small",
    "t3.micro",
    "t4g.micro",
    "t3.small",
    "m7i-flex.large"
]
venkat@ubuntu-srelab:~/terraform-aws-lab$




venkat@ubuntu-srelab:~/terraform-aws-lab$ vi main.tf
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web_server" {

  ami           = "ami-0b6c6ebed2801a5cb"
  instance_type = "t3.micro"

  tags = {
    Name = "Terraform-Server"
  }

}

venkat@ubuntu-srelab:~/terraform-aws-lab$ vi output.tf
output "instance_id" {
  value = aws_instance.web_server.id
}

output "public_ip" {
  value = aws_instance.web_server.public_ip
}
venkat@ubuntu-srelab:~/terraform-aws-lab$

venkat@ubuntu-srelab:~/terraform-aws-lab$ ll
total 36
drwxrwxr-x  3 venkat venkat 4096 Mar 15 12:55 ./
drwxr-x--- 23 venkat venkat 4096 Mar 14 22:11 ../
-rw-rw-r--  1 venkat venkat  203 Mar 14 23:13 main.tf
-rw-rw-r--  1 venkat venkat  130 Mar 14 22:17 output.tf
drwxr-xr-x  3 venkat venkat 4096 Mar 14 22:18 .terraform/
-rw-r--r--  1 venkat venkat 1377 Mar 14 22:18 .terraform.lock.hcl
-rw-rw-r--  1 venkat venkat 5589 Mar 15 12:32 terraform.tfstate
-rw-rw-r--  1 venkat venkat  181 Mar 15 12:32 terraform.tfstate.backup


venkat@ubuntu-srelab:~/terraform-aws-lab$ terraform destroy
aws_instance.web_server: Refreshing state... [id=i-04d68ee805638ab8c]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  # aws_instance.web_server will be destroyed
  - resource "aws_instance" "web_server" {
      - ami                                  = "ami-0b6c6ebed2801a5cb" -> null
      - arn                                  = "arn:aws:ec2:us-east-1:131677315098:instance/i-04d68ee805638ab8c" -> null
      - associate_public_ip_address          = true -> null
      - availability_zone                    = "us-east-1c" -> null
      - disable_api_stop                     = false -> null
      - disable_api_termination              = false -> null
      - ebs_optimized                        = false -> null
      - force_destroy                        = false -> null
      - get_password_data                    = false -> null
      - hibernation                          = false -> null
      - id                                   = "i-04d68ee805638ab8c" -> null
      - instance_initiated_shutdown_behavior = "stop" -> null
      - instance_state                       = "running" -> null
      - instance_type                        = "t3.micro" -> null
      - ipv6_address_count                   = 0 -> null
      - ipv6_addresses                       = [] -> null
      - monitoring                           = false -> null
      - placement_partition_number           = 0 -> null
      - primary_network_interface_id         = "eni-068520a8245b6c12b" -> null
      - private_dns                          = "ip-172-31-16-92.ec2.internal" -> null
      - private_ip                           = "172.31.16.92" -> null
      - public_dns                           = "ec2-54-235-14-175.compute-1.amazonaws.com" -> null
      - public_ip                            = "54.235.14.175" -> null
      - region                               = "us-east-1" -> null
      - secondary_private_ips                = [] -> null
      - security_groups                      = [
          - "default",
        ] -> null
      - source_dest_check                    = true -> null
      - subnet_id                            = "subnet-0fc176304e48b2445" -> null
      - tags                                 = {
          - "Name" = "Terraform-Server"
        } -> null
      - tags_all                             = {
          - "Name" = "Terraform-Server"
        } -> null
      - tenancy                              = "default" -> null
      - user_data_replace_on_change          = false -> null
      - vpc_security_group_ids               = [
          - "sg-026afae792eee9c6a",
        ] -> null
        # (9 unchanged attributes hidden)

      - capacity_reservation_specification {
          - capacity_reservation_preference = "open" -> null
        }

      - cpu_options {
          - core_count            = 1 -> null
          - threads_per_core      = 2 -> null
            # (2 unchanged attributes hidden)
        }

      - credit_specification {
          - cpu_credits = "unlimited" -> null
        }

      - enclave_options {
          - enabled = false -> null
        }

      - maintenance_options {
          - auto_recovery = "default" -> null
        }

      - metadata_options {
          - http_endpoint               = "enabled" -> null
          - http_protocol_ipv6          = "disabled" -> null
          - http_put_response_hop_limit = 2 -> null
          - http_tokens                 = "required" -> null
          - instance_metadata_tags      = "disabled" -> null
        }

      - primary_network_interface {
          - delete_on_termination = true -> null
          - network_interface_id  = "eni-068520a8245b6c12b" -> null
        }

      - private_dns_name_options {
          - enable_resource_name_dns_a_record    = false -> null
          - enable_resource_name_dns_aaaa_record = false -> null
          - hostname_type                        = "ip-name" -> null
        }

      - root_block_device {
          - delete_on_termination = true -> null
          - device_name           = "/dev/sda1" -> null
          - encrypted             = false -> null
          - iops                  = 3000 -> null
          - tags                  = {} -> null
          - tags_all              = {} -> null
          - throughput            = 125 -> null
          - volume_id             = "vol-063eb70f92b31f1ee" -> null
          - volume_size           = 8 -> null
          - volume_type           = "gp3" -> null
            # (1 unchanged attribute hidden)
        }
    }

Plan: 0 to add, 0 to change, 1 to destroy.

Changes to Outputs:
  - instance_id = "i-04d68ee805638ab8c" -> null
  - public_ip   = "54.235.14.175" -> null

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

aws_instance.web_server: Destroying... [id=i-04d68ee805638ab8c]
aws_instance.web_server: Still destroying... [id=i-04d68ee805638ab8c, 00m10s elapsed]
aws_instance.web_server: Still destroying... [id=i-04d68ee805638ab8c, 00m20s elapsed]
aws_instance.web_server: Still destroying... [id=i-04d68ee805638ab8c, 00m30s elapsed]
aws_instance.web_server: Still destroying... [id=i-04d68ee805638ab8c, 00m40s elapsed]
aws_instance.web_server: Still destroying... [id=i-04d68ee805638ab8c, 00m50s elapsed]
aws_instance.web_server: Still destroying... [id=i-04d68ee805638ab8c, 01m00s elapsed]
aws_instance.web_server: Destruction complete after 1m3s

Destroy complete! Resources: 1 destroyed.
venkat@ubuntu-srelab:~/terraform-aws-lab$


You just completed the full Terraform lifecycle successfully.

Your output:

Destroy complete! Resources: 1 destroyed.

This means Terraform removed the infrastructure from Amazon EC2.

So now you have executed the complete DevOps workflow:

terraform init
terraform plan
terraform apply
terraform destroy

This is exactly how teams manage infrastructure in real environments.

What You Have Successfully Learned

You now understand:

Concept	Status
Terraform installation	✅
AWS CLI configuration	✅
Terraform provider configuration	✅
EC2 creation via Terraform	✅
Terraform outputs	✅
Terraform destroy	✅
Troubleshooting AWS errors	✅

This is already more than many beginners know.

## Now We Start the Real Terraform Project

The EC2 example was only a warm-up.

Now we will build a real AWS infrastructure project using Terraform.

Architecture we will create:

AWS Cloud

VPC
 ├── Public Subnet
 │      └── EC2 Web Server
 │
 ├── Internet Gateway
 │
 ├── Route Table
 │
 └── Security Group

This mimics a real production setup in Amazon EC2 environments.

## Terraform Project Structure (Industry Standard)

Create a new project folder:

mkdir terraform-vpc-project
cd terraform-vpc-project

Inside it we will create:

terraform-vpc-project

provider.tf
variables.tf
vpc.tf
subnet.tf
igw.tf
route-table.tf
security-group.tf
ec2.tf
outputs.tf

This structure is used in real DevOps repositories.

### Step 1 — Create Provider File

Create file:

nano provider.tf

Add:

provider "aws" {
  region = "us-east-1"
}

### Step 2 — Create VPC

Create file:

nano vpc.tf

Add:

resource "aws_vpc" "main_vpc" {

  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "terraform-vpc"
  }

}

This creates a custom VPC instead of using default VPC.

### Step 3 — Create Public Subnet

Create:

nano subnet.tf

Add:

resource "aws_subnet" "public_subnet" {

  vpc_id     = aws_vpc.main_vpc.id
  cidr_block = "10.0.1.0/24"

  tags = {
    Name = "terraform-public-subnet"
  }

}
What You Will Learn Next

In the next steps we will add:

1️⃣ Internet Gateway
2️⃣ Route Table
3️⃣ Security Group
4️⃣ EC2 inside subnet

After that you will have a fully working cloud network.

Small DevOps Tip

Most engineers fail Terraform interviews because they only know:

terraform apply

But companies expect knowledge of:

VPC networking
Subnets
Routing
Security groups
Infrastructure architecture

We are now moving into that real infrastructure layer.

✅ Before we continue, confirm one thing:

Did you create the new folder?

terraform-vpc-project


## Terraform Lab-2: Build a Real AWS Network Infrastructure

Terraform Lab-2: Build a Real AWS Network Infrastructure using Terraform on Amazon EC2.

This will look very similar to what DevOps teams deploy in production.

Architecture We Will Build
AWS Cloud

VPC (10.0.0.0/16)
 │
 ├── Public Subnet (10.0.1.0/24)
 │      │
 │      └── EC2 Web Server
 │
 ├── Internet Gateway
 │
 ├── Route Table
 │
 └── Security Group (Allow SSH + HTTP)
### Step 1 — Create Project Folder

In your Ubuntu VM:

mkdir terraform-vpc-project
cd terraform-vpc-project

### Step 2 — Create Terraform Files

Create all files at once:

touch provider.tf vpc.tf subnet.tf igw.tf route-table.tf security-group.tf ec2.tf outputs.tf

Check:

ls

Expected:

provider.tf
vpc.tf
subnet.tf
igw.tf
route-table.tf
security-group.tf
ec2.tf
outputs.tf

### Step 3 — Provider Configuration

Open:

nano provider.tf

Add:

provider "aws" {
  region = "us-east-1"
}

Save.

### Step 4 — Create VPC

Open:

nano vpc.tf

Add:

resource "aws_vpc" "main_vpc" {

  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "terraform-vpc"
  }

}

This creates a custom VPC.

### Step 5 — Create Public Subnet

Open:

nano subnet.tf

Add:

resource "aws_subnet" "public_subnet" {

  vpc_id     = aws_vpc.main_vpc.id
  cidr_block = "10.0.1.0/24"

  map_public_ip_on_launch = true

  tags = {
    Name = "terraform-public-subnet"
  }

}

This ensures instances get public IPs automatically.

### Step 6 — Create Internet Gateway

Open:

nano igw.tf

Add:

resource "aws_internet_gateway" "igw" {

  vpc_id = aws_vpc.main_vpc.id

  tags = {
    Name = "terraform-igw"
  }

}

Internet gateway allows internet access.

### Step 7 — Create Route Table

Open:

nano route-table.tf

Add:

resource "aws_route_table" "public_rt" {

  vpc_id = aws_vpc.main_vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = {
    Name = "terraform-public-rt"
  }

}

### Step 8 — Associate Route Table with Subnet

Add below in same file:

resource "aws_route_table_association" "public_assoc" {

  subnet_id      = aws_subnet.public_subnet.id
  route_table_id = aws_route_table.public_rt.id

}

### Step 9 — Create Security Group

Open:

nano security-group.tf

Add:

resource "aws_security_group" "web_sg" {

  name   = "terraform-web-sg"
  vpc_id = aws_vpc.main_vpc.id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

}

This allows:

SSH

Web traffic

### Step 10 — Create EC2 Instance

Open:

nano ec2.tf

Add:

resource "aws_instance" "web_server" {

  ami           = "ami-0b6c6ebed2801a5cb"
  instance_type = "t3.micro"

  subnet_id              = aws_subnet.public_subnet.id
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  tags = {
    Name = "terraform-web-server"
  }

}
### Step 11 — Outputs

Open:

nano outputs.tf

Add:

output "instance_public_ip" {
  value = aws_instance.web_server.public_ip
}
Step 12 — Deploy Infrastructure

Run:

terraform init
terraform plan
terraform apply

Type:

yes

Terraform will create:

VPC

Subnet

Internet Gateway

Route Table

Security Group

EC2

All inside Amazon EC2.

What You Will Achieve After This

You will have a complete AWS network environment built using Terraform.

This is the first real DevOps infrastructure project.

✅ Start by creating the files and pasting the code.

Then run:

terraform init

If any error appears, paste it here and we will debug it together.


I did terraform apply, but I can see public ip is blank from output

<img width="913" height="202" alt="image" src="https://github.com/user-attachments/assets/18d90eba-da39-4bb7-bef9-d2f8189ae9f0" />


this is a very common issue when creating EC2 inside a custom VPC with Terraform.

Your infrastructure creation is actually 100% successful:

Resources: 7 added

The instance was created in Amazon EC2, but the public IP is missing, which is why the output shows:

instance_public_ip = ""
Why Public IP Is Empty

When launching EC2 in a custom subnet, AWS does NOT automatically assign a public IP unless you explicitly request it.

Even though you set:

map_public_ip_on_launch = true

Terraform sometimes still needs the explicit EC2 setting.

Fix: Add Public IP Assignment

Open your EC2 configuration:

nano ec2.tf

Update it like this:

resource "aws_instance" "web_server" {

  ami           = "ami-0b6c6ebed2801a5cb"
  instance_type = "t3.micro"

  subnet_id              = aws_subnet.public_subnet.id
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  associate_public_ip_address = true

  tags = {
    Name = "terraform-web-server"
  }

}

The important line is:

associate_public_ip_address = true
Apply the Fix

Run:

terraform apply

Terraform will show something like:

~ aws_instance.web_server will be updated

Type:

yes
Check Output Again

After the update finishes, run:

terraform output

Now you should see something like:

<img width="797" height="216" alt="image" src="https://github.com/user-attachments/assets/5e29f2e2-a66b-4ee8-bb64-f6fcb5faa6d3" />

What You Just Learned (Important DevOps Concept)

Default VPC behavior:

Public IP automatically assigned

Custom VPC behavior:

Public IP must be explicitly enabled

This is why production Terraform always defines networking explicitly.

Next Step (Very Interesting)

Once your instance gets the public IP, we will upgrade this project and make the EC2 auto-install a web server using Terraform.

You will deploy a website automatically using Terraform.

Architecture will become:

Internet
   ↓
EC2 (Apache Web Server)
   ↓
Browser → Your Website

👉 First run:

terraform apply

after adding the public IP line.

Then paste the new output here.
Your first Terraform-based web server is just one step away 🚀.

Your Terraform VPC project is now working correctly.

You successfully provisioned an EC2 instance using Terraform in Amazon EC2 and received the public IP:

instance_public_ip = 18.215.236.213

That means your infrastructure flow worked exactly as expected.

What Just Happened (Important)

Terraform detected a configuration change:

associate_public_ip_address = true

Because this attribute cannot be modified on an existing instance, Terraform automatically performed a resource replacement:

Old Instance → Destroyed
New Instance → Created

That’s why you saw:

1 destroyed
1 added

This behavior is called:

Immutable Infrastructure

This is a core DevOps principle.

Your Current Cloud Architecture

You have successfully built this infrastructure:

AWS Cloud
│
├── VPC
│
├── Public Subnet
│
├── Internet Gateway
│
├── Route Table
│
├── Security Group
│
└── EC2 Instance
        │
        └── Public IP → 18.215.236.213

This is real production-style cloud networking.

Quick Test (Optional)

Open your browser and try:

http://18.215.236.213

Nothing will appear yet because no web server is installed.
But the instance is reachable.

Next Step — Deploy a Web Server Automatically

Now we will make Terraform install Apache automatically when the server launches.

Your architecture will become:

Internet
   │
   ▼
EC2 Instance
   │
   ├── Apache Web Server
   └── HTML Page

Then visiting:

http://18.215.236.213

will show a website deployed by Terraform.

Next Terraform Feature You Will Learn

We will introduce user_data, which allows EC2 to run scripts during boot in Amazon EC2.

Example concept:

#!/bin/bash
apt update
apt install apache2 -y
echo "Hello from Terraform" > /var/www/html/index.html
systemctl start apache2

Terraform injects this script automatically.

Your Terraform Skill Level Now

You already know:

✔ Terraform provider
✔ Terraform resource
✔ Terraform apply/destroy
✔ AWS authentication
✔ EC2 provisioning
✔ VPC + subnet networking
✔ Security groups
✔ Terraform outputs

You are already beyond beginner level.

Next Lab (Very Important)

In the next step we will build:

Terraform Project 3 – Automated Web Server

You will learn:

user_data

provisioning scripts

automated infrastructure setup

testing deployments

This is where Terraform becomes powerful DevOps automation.

