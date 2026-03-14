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



