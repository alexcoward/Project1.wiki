### Dependencies

1. AWS CLI configured on your local computer
2. AWS ec2-instance-connect installed on local computer
3. Proper IAM permissions to push a public key via aws ec2-instance-connect
4. Whitelisted public IP address to access the bastion server
5. AWS deployment is in `us-west-2`

### The Ansible playbook is designed to do the following on two remote Ubuntu 16 LTS servers located in a private subnet (accessible by private IP): 

1. Install and configure Apache2 and enable Apache2 modules needed for Artifactory
2. Install the Open Java Development Kit 11
3. Install EC2 Instance Connect
4. Install and configure Artifactory [Artifactory Install Info](https://www.jfrog.com/confluence/display/RTF/Installing+on+Linux+Solaris+or+Mac+OS)

### The Ansible playbook is designed to do the following on one remote Ubuntu 16 LTS bastion server located in the public domain (accessible as localhost/127.0.0.1):

1. Install and configure Fail2Ban to prevent brute force attacks on the bastion server
2. Setup the AWS CLI with your IAM username and password

### Running the Ansible playbook in place

_The Ansible playbook is designed to **only** be run from a computer that has been whitelisted to connect via mssh to the bastion_ 

1. Clone the Project1Infrastructure repo  
`git clone https://github.com/alexcoward/Project1Infrastructure.git`
2. *Copy the file `Project1Infrastructure/ansible/execute_playbook.sh` to your desktop to avoid sharing secrets with the world  
3. Enter the following variables into the script  
`ID1` 
`DNS1`
`AZ1`
`ID2`
`DNS2`
`AZ2`
`DEFAULT_ACCESS_KEY`
`DEFAULT_SECRET_KEY`
4. Modify the hosts file in place with the private IP addresses of both servers  
`server1 ansible_host=PRIVATE.IP.ADDRESS`
5. Push or pull the modified host file into master branch  
6. Run the Ansible playbook in place with the following command  
`mssh ubuntu@[INSTANCE ID OF BASTION] "bash -s" < ~/Desktop/execute_playbook.sh`