Now we will practice backend configuration on your laptop so you understand how Terraform behaves when backend settings change.

### Step 1 — Create Backend Configuration

Create a new file:

vi backend.tf

Add this configuration:

terraform {
  backend "local" {
    path = "state/terraform.tfstate"
  }
}

This means Terraform will now store state in:

state/terraform.tfstate

instead of the root folder.

### Step 2 — Re-initialize Terraform

Run:

terraform init

Terraform will detect a backend configuration change.

You may see something like:

Initializing the backend...

Do you want to copy existing state to the new backend?

Type:

yes

Terraform will migrate your state file.

### Step 3 — Verify New State Location

Run:

ls state

Expected output:

terraform.tfstate

Now your state is stored in the state directory.

### Step 4 — Verify Terraform Still Works

Run:

terraform plan

Terraform should show:

No changes. Infrastructure is up-to-date.

This confirms the state migration worked correctly.

Important Concept You Just Learned

Terraform backend controls where the state lives.

Examples:

Backend	Where state is stored
local	local file
s3	AWS S3 bucket
azurerm	Azure Storage
gcs	Google Cloud Storage
remote	Terraform Cloud

In real DevOps environments, local state is rarely used because it can cause:

State conflicts

No locking

Hard to collaborate

That’s why teams use remote backends.

Quick Knowledge Check (Real-World Scenario)

Suppose your team stores Terraform state in AWS S3 with DynamoDB locking.

Two engineers run:

terraform apply

at the same time.

What happens?

A) Both applies run simultaneously
B) Terraform deletes one engineer’s changes
C) One operation acquires a state lock, the other waits/fails
D) Terraform creates duplicate infrastructure

Answer with A / B / C / D.

C

Correct again, Venkat ✅ — C is the correct answer.

When using a remote backend with state locking (for example AWS S3 + DynamoDB):

The first Terraform process acquires a state lock

Any other Terraform run must wait or fail

Example error message:

Error acquiring the state lock

This prevents:

❌ simultaneous infrastructure changes
❌ state corruption
❌ duplicate resources

This mechanism is critical in production DevOps environments.

What You Have Learned in Lesson 7

You now understand the full Terraform state lifecycle.

Terraform Workflow
Terraform code
       ↓
terraform init
       ↓
Backend initialized
       ↓
State stored (local or remote)
       ↓
terraform plan
       ↓
terraform apply
       ↓
State updated
Types of Terraform Backends
Backend	Used For
local	personal labs
s3	AWS production
azurerm	Azure
gcs	Google Cloud
remote	Terraform Cloud
Why Remote State Is Critical

Without remote state:

Engineer A  → terraform apply
Engineer B  → terraform apply

Both run simultaneously → infrastructure conflicts.

With remote state:

Engineer A → acquires lock
Engineer B → must wait

Safe infrastructure management.

Quick Backend Example (Production)

Example configuration used in many DevOps teams:

terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-lock-table"
  }
}

Architecture:

Terraform
   ↓
S3 bucket (stores state file)
   ↓
DynamoDB table (state lock)
Congratulations — You Have Finished Terraform Fundamentals 🎉

You have now learned:

Lesson	Topic
Lesson 1	Terraform basics
Lesson 2	Providers
Lesson 3	Dependencies
Lesson 4	Variables
Lesson 5	Workspaces
Lesson 6	Modules
Lesson 7	Backend & state

This covers ~85–90% of Terraform knowledge required for DevOps interviews.

Next Step (Very Important for Real Jobs)

Now we should move to Production Terraform Patterns, which include:

1️⃣ Terraform project structure used in companies
2️⃣ Infrastructure modules (VPC, EC2, RDS)
3️⃣ Environment separation (dev / stage / prod)
4️⃣ Terraform with CI/CD pipelines
5️⃣ Terraform mistakes engineers make in production

These topics are what senior DevOps engineers actually use daily.

If you'd like, next I can show you:

“Real Terraform Project Structure Used in Production DevOps Teams.”

It will make everything you learned click together.

LET US MOVE FORWARD AS YOU SUGGESTED

Excellent, Venkat 🚀. Since you finished Terraform fundamentals, the next step is to understand how Terraform is used in real production environments. This is where many beginners struggle, but it’s critical for DevOps/SRE interviews and real jobs.

Production Terraform Architecture (How Companies Use It)

In real companies, Terraform repositories are organized like this:

terraform-infra
│
├── modules
│   ├── vpc
│   ├── ec2
│   ├── rds
│   └── security-group
│
├── environments
│   ├── dev
│   │    ├── main.tf
│   │    ├── variables.tf
│   │    └── terraform.tfvars
│   │
│   ├── stage
│   │    ├── main.tf
│   │    ├── variables.tf
│   │    └── terraform.tfvars
│   │
│   └── prod
│        ├── main.tf
│        ├── variables.tf
│        └── terraform.tfvars
│
└── backend
    └── backend.tf
Why This Structure Is Used
### 1️⃣ Modules (Reusable Infrastructure)

Modules contain reusable infrastructure components.

Example module:

modules/ec2

Example inside:

resource "aws_instance" "web" {
  ami           = var.ami
  instance_type = var.instance_type
}

So instead of rewriting EC2 code many times, teams reuse modules.

### 2️⃣ Environments

Each environment has separate configuration.

Example:

Environment	Purpose
dev	developers testing
stage	pre-production testing
prod	live production

Example dev configuration:

module "ec2" {
  source = "../../modules/ec2"

  instance_type = "t3.micro"
}

Example prod configuration:

module "ec2" {
  source = "../../modules/ec2"

  instance_type = "t3.large"
}

Same module → different environment size.

How DevOps Engineers Deploy

Example workflow:

Developer writes Terraform code
        ↓
Push code to Git
        ↓
CI/CD pipeline runs terraform plan
        ↓
Review changes
        ↓
terraform apply

This ensures controlled infrastructure changes.

Why Workspaces Are Rare in Large Companies

Earlier you used:

terraform workspace dev
terraform workspace prod

But large companies usually prefer separate folders per environment because:

Workspaces	Folder Environments
Harder to track	Easier to track
State confusion	Clear separation
Harder CI/CD	Better pipelines

So most companies use:

environments/dev
environments/prod

instead of workspaces.

Example Production Deployment Flow
GitHub
   ↓
CI/CD Pipeline (Jenkins / GitHub Actions)
   ↓
Terraform Plan
   ↓
Manual approval
   ↓
Terraform Apply
   ↓
Infrastructure updated
Example DevOps Terraform Pipeline

Example GitHub Action:

steps:
  - name: Terraform Init
    run: terraform init

  - name: Terraform Plan
    run: terraform plan

  - name: Terraform Apply
    run: terraform apply -auto-approve
What You Will Learn Next

Now that fundamentals are done, we should cover very practical Terraform topics:

### 1️⃣ Terraform Production Mistakes (very important)

Examples:

State corruption

Resource recreation

Accidental deletion

Wrong backend configuration

### 2️⃣ Terraform Debugging

Commands engineers use:

terraform state list
terraform state show
terraform state rm
terraform import
### 3️⃣ Terraform Interview Questions (real ones)

For example:

Difference between module and resource

What happens if terraform.tfstate is deleted

How to import existing infrastructure

My Recommendation for Your Next Learning Steps

Best order now:

1️⃣ Terraform production mistakes (very important)
2️⃣ Terraform debugging commands
3️⃣ Terraform importing existing resources
4️⃣ Terraform with AWS (your next lab in new chat)

Before we continue, quick check for you:

Real DevOps question:

If someone accidentally deletes terraform.tfstate, what will happen when you run:

terraform apply

A) Terraform recreates infrastructure
B) Terraform thinks infrastructure does not exist
C) Terraform fails immediately
D) Nothing happens

Answer with A / B / C / D.

A

Close, Venkat 👍 — but the correct answer is B.

Terraform thinks the infrastructure does not exist.

Let’s understand why, because this is a very common production incident.

What Happens If terraform.tfstate Is Deleted

Terraform state file contains the mapping between Terraform code and real infrastructure.

Example entry in state:

{
 "resource": "aws_instance.web",
 "id": "i-123456789"
}

This tells Terraform:

Terraform resource → actual cloud resource
When the State File Is Deleted

If you delete:

terraform.tfstate

Terraform loses the knowledge of existing resources.

So when you run:

terraform apply

Terraform thinks:

No resources exist

Then it tries to create everything again.

Example:

aws_instance.web → create
aws_security_group.sg → create
aws_vpc.main → create
Result in Production

This can cause serious issues:

Scenario	Result
EC2 instance exists	Terraform tries to create another
VPC already exists	Creation may fail
Database exists	Duplicate infrastructure

Worst case:

Duplicate infrastructure
Unexpected costs
Broken architecture
Real DevOps Recovery Method

If state is lost, engineers must rebuild the state.

Command used:

terraform import

Example:

terraform import aws_instance.web i-123456789

This tells Terraform:

Existing EC2 instance belongs to this Terraform resource
This Is Why Remote State Is Critical

Companies store state remotely:

S3 bucket
Azure storage
GCS
Terraform Cloud

Benefits:

version history

team access

state locking

backup

So state cannot be accidentally deleted.

Very Important Terraform Commands (Used in Production)

You should remember these:

Command	Purpose
terraform state list	show resources in state
terraform state show	inspect resource
terraform state rm	remove resource from state
terraform state mv	move resource in state
terraform import	attach existing infra
Next (Very Valuable Topic)

Now we should cover:

Top Terraform Production Mistakes

These are things even experienced engineers break in real companies, such as:

terraform destroy disasters

state corruption

accidental resource replacement

backend misconfiguration

module refactoring issues

These topics are gold for DevOps interviews.

If you want, we can now start:

“Terraform Production Mistakes Engineers Make (Real Incidents)”

This will prepare you for real-world Terraform usage, not just labs.

SURE

Great, Venkat 👍. Now we’ll go through real Terraform production mistakes that engineers often make. These are very useful for DevOps/SRE interviews and real-world operations.

I’ll explain the mistake, what happens, and how to prevent it.

### 1️⃣ Running terraform destroy in the Wrong Environment

Imagine you are in production workspace:

terraform workspace show

Output:

prod

If someone runs:

terraform destroy

Terraform will delete ALL infrastructure in that workspace.

Example:

- EC2 instances
- Load balancers
- Databases
- Security groups

Production outage happens immediately.

How Engineers Prevent This

Many teams block destroy in production.

Example:

lifecycle {
  prevent_destroy = true
}

Example resource:

resource "aws_db_instance" "prod_db" {
  lifecycle {
    prevent_destroy = true
  }
}

Now Terraform will refuse to destroy that resource.

### 2️⃣ Accidentally Recreating Infrastructure

This happens when certain attributes change.

Example:

resource "aws_instance" "web" {
  instance_type = "t3.micro"
}

If someone changes:

instance_type = "t3.large"

Terraform may do:

destroy old instance
create new instance

Result:

Server downtime
Engineers Always Check
terraform plan

before running:

terraform apply
### 3️⃣ Losing Terraform State

If someone deletes:

terraform.tfstate

Terraform believes nothing exists.

Running:

terraform apply

will recreate everything.

Result:

duplicate infrastructure
unexpected cost
broken architecture

This is why companies use remote state backends.

### 4️⃣ Editing Infrastructure Manually in Cloud

Example:

Engineer manually changes AWS console:

EC2 instance type changed
security group modified

Terraform state still contains old configuration.

Next time Terraform runs:

terraform apply

Terraform may revert the manual changes.

This is called:

Infrastructure drift
Best Practice

Infrastructure must be changed only through Terraform.

### 5️⃣ Forgetting terraform init After Backend Change

If someone adds backend configuration:

backend "s3" {
  bucket = "terraform-state"
}

But forgets to run:

terraform init

Terraform will fail or behave incorrectly.

Always run:

terraform init

after:

backend change

module change

provider change

6️⃣ Hardcoding Values Instead of Variables

Bad practice:

instance_type = "t3.large"

Better practice:

instance_type = var.instance_type

Then define environment values:

instance_type = "t3.micro"   # dev
instance_type = "t3.large"   # prod

This makes infrastructure flexible and reusable.

### 7️⃣ Not Using Modules

Large Terraform files become messy:

2000+ lines of code
hard to maintain
copy-paste resources

Modules solve this:

modules/
   vpc/
   ec2/
   rds/

Reusable infrastructure components.

What Senior DevOps Engineers Always Do

Before applying Terraform:

terraform fmt
terraform validate
terraform plan

Then finally:

terraform apply

This prevents most mistakes.

Quick Knowledge Check

Suppose someone changes the resource name:

Old:

resource "aws_instance" "web" {}

New:

resource "aws_instance" "frontend" {}

What will Terraform do?

A) Rename the resource automatically
B) Destroy old instance and create new one
C) Ignore the change
D) Terraform fails immediately

Reply with A / B / C / D.

B

Correct, Venkat ✅ — the answer is B) Destroy old instance and create new one.

This is a very important Terraform behavior.

Why Terraform Destroys the Resource

Terraform tracks resources using the resource address stored in the state file.

Example in state:

aws_instance.web

When you change the code to:

resource "aws_instance" "frontend" {

Terraform now sees:

Old resource: aws_instance.web
New resource: aws_instance.frontend

Terraform thinks:

aws_instance.web → no longer defined
aws_instance.frontend → new resource

So the plan becomes:

- destroy aws_instance.web
+ create aws_instance.frontend

That is why the answer is B.

How Engineers Safely Rename Resources

Instead of destroying infrastructure, engineers move the state reference.

Command used:

terraform state mv aws_instance.web aws_instance.frontend

This tells Terraform:

Old name → New name
Same infrastructure

After that:

terraform plan

will show:

No changes

Infrastructure remains untouched.

Another Common Production Scenario

Engineers refactor modules.

Example old resource:

aws_instance.web

After moving into module:

module.ec2.aws_instance.web

Terraform would normally destroy and recreate the instance.

To prevent that, engineers run:

terraform state mv aws_instance.web module.ec2.aws_instance.web

This preserves the infrastructure.

Terraform Knowledge You Now Have

You now understand these advanced Terraform concepts:

Terraform state

State drift

State movement

Resource recreation

Backend concepts

Modules and environments

This is already strong Terraform knowledge for DevOps interviews.

Final Terraform Topic (Very Important)

Before you move to AWS labs, there is one more skill real engineers must know:

Terraform Debugging & State Inspection

Very commonly used commands:

terraform state list
terraform state show
terraform taint
terraform import
terraform graph

These commands are used when:

Infrastructure already exists

State becomes inconsistent

Terraform behaves unexpectedly

If you'd like, we can finish with:

“Terraform Debugging & Advanced Commands (Final Practical Lesson)”

This will complete your Terraform learning journey before AWS labs.

GO AHEAD

Excellent, Venkat 👨‍💻. This will be the final practical Terraform lesson before you move to AWS infrastructure labs.

This topic is very important because real DevOps engineers spend more time debugging Terraform than writing it.

Terraform Debugging & Advanced Commands

We will cover the most commonly used debugging commands.

### 1️⃣ terraform state list

This command shows all resources Terraform is managing.

Run in your lab:

terraform state list

Example output (similar to what you already saw):

module.workspace_file.local_file.file

Meaning:

module.workspace_file
        ↓
local_file.file

Terraform state knows this resource exists.

Engineers use this command to quickly see managed infrastructure.

2️⃣ terraform state show

This command shows detailed information about a resource stored in the state.

Example:

terraform state show module.workspace_file.local_file.file

Example output:

# module.workspace_file.local_file.file
resource "local_file" "file" {
    filename = "test.txt"
    content  = "Hello from test"
}

This is useful when debugging what Terraform thinks exists.

3️⃣ terraform import

This command connects existing infrastructure to Terraform.

Example scenario:

Someone manually created an AWS EC2 instance.

Terraform code:

resource "aws_instance" "web" {}

But Terraform state doesn't know it exists.

So you import it:

terraform import aws_instance.web i-123456789

Now Terraform knows:

aws_instance.web → i-123456789

This is very common in real migrations to Terraform.

### 4️⃣ terraform taint

This forces Terraform to recreate a resource.

Example:

terraform taint module.workspace_file.local_file.file

Next time you run:

terraform apply

Terraform will:

destroy resource
create new resource

Engineers use this when resources become corrupted.

5️⃣ terraform graph

This command shows dependency relationships.

Run:

terraform graph

Output example:

module.workspace_file.local_file.file

In large infrastructures this becomes a huge dependency diagram.

Used for:

debugging dependencies

architecture visualization

### 6️⃣ terraform refresh (Important Concept)

This command updates Terraform state to match real infrastructure.

Example:

Terraform state → outdated
Cloud resources → changed manually

Run:

terraform refresh

Terraform updates state with current infrastructure values.

(Note: In modern Terraform versions this is integrated into plan.)

Real DevOps Terraform Debugging Workflow

When something breaks, engineers usually run:

terraform state list
terraform state show <resource>
terraform plan
terraform graph

This helps identify:

wrong state
dependency issues
resource drift
Your Terraform Skills Now

You have learned almost everything needed for real Terraform work.

Topic	Status
Terraform basics	✅
Providers	✅
Resources	✅
Dependencies	✅
Variables	✅
Workspaces	✅
Modules	✅
Backends	✅
State management	✅
Debugging	✅

You now understand ~90% of Terraform used in DevOps jobs.

What Should Be Your Next Step

Your next step should be Terraform with AWS infrastructure, where you will create:

VPC

Subnets

EC2

Security groups

Load balancers

This is where Terraform becomes real DevOps engineering.

