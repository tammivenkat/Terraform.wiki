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


