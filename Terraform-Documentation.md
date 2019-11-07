### The included Terraform configuration files are divided into tasks and will provision the following in an AWS account:

1. [Terraform remote backend](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/SetupTerraformBackend)
2. [IAM](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/CreateUsers) Users, groups, policies
3. [VPC](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/VPC) Subnets, route tables, internet gateway, NAT instance
4. [EC2](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/EC2) Bastion, web severs, Route53 A records 
5. [Lambda and Amazon CloudWatch Events](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/LAMBDA) to stop/start EC2 instances at regular intervals (Start at 8AM Mon-Fri, Stop at 8PM Mon-Fri)