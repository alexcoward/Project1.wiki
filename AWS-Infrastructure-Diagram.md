### The infrastructure for Project1 includes the following
1. One virtual private cloud (VPC) located in Region US West Oregon.
2. Three availability zones.
   - us-west-2a
   - us-west-2b
   - us-west-2c
3. Three public subnets and three private subnets. One public and one private subnet is within each zone to increase availability. Any instances in the public subnet can send outbound traffic directly to the Internet, whereas any instances in the private subnet can't. The Internet cannot establish connections to entities within the private subnet.
   - Public subnet 1
   - Public subnet 2
   - Public subnet 3
   - Private subnet 1
   - Private subnet 2
   - Private subnet 3
4. One network address translation (NAT) instance in Public subnet 1 associated with the NAT instance security group. It allows inbound/outbound http, https, ssh, and icmp traffic. 
5. One bastion of jump instance in Public subnet 1 associated with the bastion instance security group. It allows inbound ssh traffic from Team Aerial's members and from CSUN. It allows ssh, dns, http, and https traffic out.
6. Two EC2 web server type t2.micro instances. Web server 1 is located in Private subnet 2. Web server 2 is located in Private subnet 3. This is for fault tolerance. They are associated with the server security group. It allows inbound http, https, ssh, and icmp traffic. All traffic is allowed for egress. 
7. One application load balancer (ALB). It is associated with the server security group. It allows inbound http, https, ssh, and icmp traffic. All traffic is allowed for egress. The ALB functions in the Public Subnets of availability zones a and b. The targets are web servers 1 and 2.   
8. Two routing tables.
   - Public route table
   - Private route table 
9. One internet gateway. It provides a target in the VPC Public route tables for internet-routable traffic. 
10. AWS Route 53 service which connects user requests to infrastructure running in AWS.
11. AWS Certificate Manager (ACM) service to create and manage public SSL/TLS certificates.
12. AWS Lambda function triggered by CloudWatch Event. 
13. Amazon Simple Storage Service (Amazon S3) service bucket to store Terraform state remotely. Amazon DynamoDB table to support state locking and consistency checking.

### The following diagram shows the components of the infrastructure for Project0:


![Project 1 AWS Architecture Diagram](https://github.com/alexcoward/Project1Infrastructure/blob/kindradev/ServiceDiagram/ServiceDiagram2.png)