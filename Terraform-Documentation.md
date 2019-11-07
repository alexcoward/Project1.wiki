### The included Terraform configuration files are divided into 5 tasks and will provision the following items in an AWS account:

1. [Setup a Terraform remote backend](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/SetupTerraformBackend) Remote state for Terraform files
2. [Setup IAM](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/CreateUsers) Users, groups, policies
3. [Setup a VPC](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/VPC) Subnets, route tables, internet gateway, NAT instance
4. [Setup multiple EC2 instances](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/EC2) Bastion, web severs, Route53 A records 
5. [Setup a Lambda function and Amazon CloudWatch Events](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform/LAMBDA) to stop/start EC2 instances at regular intervals (Start at 8AM Mon-Fri, Stop at 8PM Mon-Fri)

For quick reference our production Terraform files are located at [Terraform Files](https://github.com/alexcoward/Project1Infrastructure/tree/master/terraform)

### Each folder contains the following files  
1. `main.tf` The main Terraform file  
2. `variables.tf` For user supplied variables  
3. `outputs.tf` For outputs that are needed / useful for the programmer running the Terraform file  

### Dependencies
1. AWS CLI installed and configured 
2. AWS credential file located at: `$HOME/.aws/credentials`  
3. IAM administrator access to make changes to the AWS infrastructure   
`
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*"
        }
    ]
}
`
4. Terraform installed locally

### General deployment strategy

For consistency it is generally preferred that you run the terraform tasks in the following order:
1. Deploy Terraform Backend
2. Deploy IAM
3. Deploy VPC
4. Deploy EC2
5. Deploy Lambda

### Running the Terraform files
1. Request access to terraform backend S3 bucket
2. Change directory into the folder you wish to deploy AWS resources with
3. Enter `terraform init`
4. Enter `terraform plan`
5. Enter `terraform apply`

### Website
Our website is located at the following URLs:  
[www.teamaerialcsun.gq](www.teamaerialcsun.gq)  
[www.teamaerialcsun.gq](teamaerialcsun.gq)
