### Our Ansible playbook is designed to do the following on two remote Ubuntu 16 LTS servers located in a private subnet (accessible by private IP): 

1. Install and configure Apache2 and enable Apache2 modules needed for Artifactory
2. Install the Open Java Development Kit 11
3. Install EC2 Instance Connect
4. Install and configure Artifactory [Artifactory Install Info](https://www.jfrog.com/confluence/display/RTF/Installing+on+Linux+Solaris+or+Mac+OS)

### Our Ansible playbook is designed to do the following on one remote Ubuntu 16 LTS bastion server located in the public domain (accessible as localhost/127.0.0.1):

1. Install and configure Fail2Ban to prevent brute force attacks on the bastion server

### Running the Ansible playbook in place

_The Ansible playbook is designed to **only** be run from a computer that has been whitelisted to connect via mssh to the bastion_ 

1. Clone the Project1Infrastructure repo
`git clone https://github.com/alexcoward/Project1Infrastructure.git`
2. 



