### The included Terraform configuration files are divided into 5 tasks and will provision the following items in an AWS account:

For quick reference our Terraform files are located at [Terraform Files](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform)

1. [Setup a Terraform remote backend](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/SetupTerraformBackend) Remote state for Terraform files
2. [Setup IAM](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/CreateUsers) Users, groups, policies
3. [Setup a VPC](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/VPC) Subnets, route tables, internet gateway, NAT instance
4. [Setup multiple EC2 instances](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/EC2) Bastion, web severs, Route53 A records 
5. [Setup a Lambda function and Amazon CloudWatch Events](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/LAMBDA) to stop/start EC2 instances at regular intervals (Start at 8AM Mon-Fri, Stop at 8PM Mon-Fri)

### Each folder contains the following files  
`main.tf'  The main Terraform file  
`variables.tf'  For user supplied variables  
`outputs.tf'  For outputs that are needed for the modules and useful for the programmer running the Terraform file  