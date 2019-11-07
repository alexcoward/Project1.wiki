### AWS IAM (users, groups, policies, etc)

1. Two users (the members of Team Aerial).
2. One group, project1, that the two users belong to.
3. One managed policy granting users permission for EC2 Instance Connect applied to the project1 group.

_Non Automated Process: Users must be manually issued programmatic access to account resources by `Alex C.` After being added to the group the user will be issued a AWS Access Key ID and an AWS Secret Key so they may connect to the AWS infrastructure, users may be granted access to the AWS console through a separate process if needed._

### AWS VPC (subnets, route tables, Internet Gateways, NAT instances, etc)

1. One virtual private cloud (VPC) located in Region US West Oregon. VPC CIDR : 172.31.0.0/16.
2. Three availability zones.
   - us-west-2a
   - us-west-2b
   - us-west-2c
3. Three public subnets and three private subnets. One public and one private subnet is within each zone to increase availability. Any instances in the public subnet can send outbound traffic directly to the Internet, whereas any instances in the private subnet can't. The Internet cannot establish connections to entities within the private subnet.
   - Public subnet 1, 172.31.0.0/19.
   - Public subnet 2, 172.31.32.0/19.
   - Public subnet 3, 172.64.64.0/19.
   - Private subnet 1, 172.31.128.0/19.
   - Private subnet 2, 172.31.160.0/19.
   - Private subnet 3, 172.31.192.0/19.
4. One network address translation (NAT) instance in Public subnet 1 associated with the NAT instance security group. It allows inbound/outbound http, https, ssh, and icmp traffic.
5. Two routing tables.
   - Public route table
   - Private route table 
6. One internet gateway. It provides a target in the VPC Public route tables for internet-routable traffic.

### Service infrastructure (EC2, Application Load Balancers (ALB), Route53, etc)

1. One bastion of jump instance in Public subnet 1 associated with the bastion instance security group. It allows inbound ssh traffic from Team Aerial's members and from CSUN. It allows all traffic out. This instance is additionally secured by Fail2ban which prevents brute-force attacks.
2. Two EC2 web server type t2.micro instances. Web server 1 is located in Private subnet 2. Web server 2 is located in Private subnet 3. This is for fault tolerance. They are associated with the server security group. It allows inbound http, https, ssh, and icmp traffic. All traffic is allowed for egress. 
3. One application load balancer (ALB) with session stickiness. It is associated with the server security group. It allows inbound http, https, ssh, and icmp traffic. All traffic is allowed for egress. The ALB functions in the Public Subnets of availability zones a and b. The targets are web servers 1 and 2.   
4. Two Elastic IP addresses. One associated with the NAT instance and one associated with the bastion of jump instance. 
5. AWS Route 53 service which connects user requests to infrastructure running in AWS.
6. AWS Certificate Manager (ACM) service to create and manage public SSL/TLS certificates.
7. AWS Lambda function triggered by CloudWatch Event. 
8. Amazon Simple Storage Service (Amazon S3) service bucket to store Terraform state remotely. Amazon DynamoDB table to support state locking and consistency checking.
9. Additionally it should be noted that the way this project is configured, there are **NO** ssh keys used. 

### Website
Our website is located at the following URLs:  
[www.teamaerialcsun.gq](www.teamaerialcsun.gq)  
[teamaerialcsun.gq](teamaerialcsun.gq)