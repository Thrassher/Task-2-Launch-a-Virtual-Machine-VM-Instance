# Task-2-Launch-a-Virtual-Machine-VM-Instance
Steps to Create Ubuntu 22.04 LTS VM in AWS EC2
1.	Login to AWS Console
Go to https://aws.amazon.com/console and sign in to your AWS account.
2.	Navigate to EC2 Service
In the AWS Management Console, search for EC2 and click Launch Instance.
3.	Configure Instance Details
o	Name: Give your instance a meaningful name i.e. (Task_2)
o	AMI (Amazon Machine Image): Select Ubuntu Server 22.04 LTS (HVM), SSD Volume Type.
o	Instance Type: Choose t2.micro (Free Tier eligible) or another type as per your needs.
o	Key Pair: Select an existing key pair or create a new one to SSH into your instance.
o	Network Settings:
	Allow SSH (port 22) access.
	Optionally, allow HTTP (port 80) and HTTPS (port 443) if hosting web apps.
4.	Configure Storage
Default 8 GB is sufficient for basic use; increase if required.
5.	Review and Launch
Click Launch Instance, wait for a few minutes while AWS provisions your VM.
6.	Connect to Your Instance
Once the instance state is Running, select it → click Connect → choose SSH client → run the given command in your terminal:
•	ssh -i "Linux01.pem" ubuntu@ec2-43-204-35-109.ap-south-1.compute.amazonaws.com

