Now we’ll build Project-3: Automated Web Server Deployment using Terraform on Amazon EC2.

This is a real DevOps pattern used in production:
Infrastructure + Server Configuration = Fully automated deployment.

Architecture for Project-3
Internet
   │
   ▼
VPC
 │
 ├── Public Subnet
 │
 ├── Internet Gateway
 │
 ├── Route Table
 │
 ├── Security Group (SSH + HTTP)
 │
 └── EC2 Instance
        │
        └── Apache Web Server (installed automatically)

When finished, opening your EC2 public IP in browser will show a webpage.

Step 1 — Update EC2 Configuration

Open your EC2 Terraform file:

nano ec2.tf

Replace the existing content with:

resource "aws_instance" "web_server" {

  ami           = "ami-0b6c6ebed2801a5cb"
  instance_type = "t3.micro"

  subnet_id              = aws_subnet.public_subnet.id
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  associate_public_ip_address = true

  user_data = <<-EOF
              #!/bin/bash
              apt update -y
              apt install apache2 -y
              systemctl start apache2
              systemctl enable apache2
              echo "<h1>Deployed using Terraform</h1>" > /var/www/html/index.html
              EOF

  tags = {
    Name = "terraform-web-server"
  }

}
Step 2 — What This Script Does

When the instance launches in Amazon EC2, the user_data script runs automatically:

apt update
apt install apache2
start apache2
create webpage

This installs Apache HTTP Server and creates a webpage.

Step 3 — Apply Terraform Changes

Run:

terraform apply

Approve:

yes

Terraform will likely show:

1 to destroy
1 to create

because user_data requires instance replacement.

Step 4 — Get Public IP

After completion:

terraform output

Example:

instance_public_ip = 54.210.112.55
Step 5 — Test the Website

Open your browser:

http://<PUBLIC-IP>

Example:

http://54.210.112.55

You should see:

Deployed using Terraform

🎉 Congratulations — you just deployed a web server using Infrastructure as Code.

What You Just Learned

You now know how to use Terraform to:

✔ Create AWS infrastructure
✔ Configure networking
✔ Deploy Apache HTTP Server automatically
✔ Deploy applications at server startup

This is the foundation of DevOps automation.

Real DevOps Evolution (Next Projects)

Next we can build production-level Terraform projects:

Project 4

Terraform + Amazon S3 backend (remote state)

Project 5

Terraform + Amazon RDS

Project 6

Terraform + Kubernetes cluster

Project 7 (Advanced DevOps)

Terraform + Amazon EKS

Small Challenge for You (Real DevOps Practice)

Try modifying the HTML message:

<h1>Hello from Venkat Terraform Lab</h1>

Run:

terraform apply

Refresh the browser and see the change.

Once your website loads successfully, send:

"Website working"

Then I’ll show you the #1 Terraform concept used in real companies — Remote State & Team Collaboration. 🚀

website not working, but I terraform apply output as below like modifyig instead of destroy and create                                                              Only 'yes' will be accepted to approve. 

  Enter a value: yes

aws_instance.web_server: Modifying... [id=i-0cb13c9bf29e33ce6]
aws_instance.web_server: Still modifying... [id=i-0cb13c9bf29e33ce6, 00m10s elapsed]
aws_instance.web_server: Still modifying... [id=i-0cb13c9bf29e33ce6, 00m20s elapsed]
aws_instance.web_server: Still modifying... [id=i-0cb13c9bf29e33ce6, 00m30s elapsed]
aws_instance.web_server: Still modifying... [id=i-0cb13c9bf29e33ce6, 00m40s elapsed]
aws_instance.web_server: Still modifying... [id=i-0cb13c9bf29e33ce6, 00m50s elapsed]
aws_instance.web_server: Still modifying... [id=i-0cb13c9bf29e33ce6, 01m00s elapsed]
aws_instance.web_server: Modifications complete after 1m9s [id=i-0cb13c9bf29e33ce6]

Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

Outputs:

instance_public_ip = "35.173.190.186"
venkat@ubuntu-srelab:~/terraform-vpc-project$

Good debugging step, Venkat 👍 — this is a very common Terraform + EC2 behavior, so you're learning something important.

Your Terraform output shows:

Resources: 0 added, 1 changed, 0 destroyed

This means Terraform only modified the instance, it did not recreate it.

Because of that, the user_data script did NOT run again on the instance in Amazon EC2.

⚠️ Important rule in AWS EC2:

user_data runs ONLY during the first boot of the instance.

So your Apache installation never executed, which is why the website is not working.

Step 1 — Confirm the Instance Is Reachable

Open browser:

http://35.173.190.186

If the page shows connection timeout, it means Apache isn't installed.

Step 2 — Correct Terraform Behavior

We must force Terraform to recreate the instance so the user_data script runs.

Run:

terraform taint aws_instance.web_server

You will see something like:

Resource instance aws_instance.web_server has been marked as tainted

This tells Terraform:

Destroy this instance and create a new one.

Step 3 — Reapply Terraform

Now run:

terraform apply

Expected output:

1 to destroy
1 to create

Approve:

yes
Step 4 — Wait 30–60 Seconds

After Terraform completes, run:

terraform output

Example:

instance_public_ip = 3.88.210.44
Step 5 — Test the Website

Open browser:

http://<NEW-PUBLIC-IP>

Example:

http://3.88.210.44

You should see:

Deployed using Terraform

which means Apache HTTP Server installed successfully.

Why DevOps Engineers Prefer Recreating Instances

Instead of modifying servers, teams recreate them because:

Immutable Infrastructure

Benefits:

✔ No configuration drift
✔ Predictable environments
✔ Easy rollback
✔ Works well with CI/CD

Small Tip (Very Useful)

You can watch Apache installation logs by SSH later:

/var/log/cloud-init-output.log

This file shows what user_data executed.

Next Project (Very Important DevOps Skill)

Once the website works, the next step will be Terraform Remote State, using:

Amazon S3

Amazon DynamoDB

This is how real DevOps teams collaborate using Terraform.

👉 First run:

terraform taint aws_instance.web_server
terraform apply

Then open the website and tell me if it loads.

If it still doesn't work, paste:

terraform plan

and we’ll debug it together like real SRE engineers. 🚀