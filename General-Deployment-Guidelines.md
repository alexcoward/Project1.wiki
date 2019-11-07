### Project1 Deployment

We recommend the following deployment strategy:

1. Clone the Project1Infrastructure repository  
`git clone https://github.com/alexcoward/Project1Infrastructure.git`
2. Use Terraform to deploy the AWS Infrastructure [Terraform Deployment Guide](https://github.com/alexcoward/Project1/wiki/Terraform-Documentation#running-the-terraform-files)
3. Use Ansible to deploy the Artifactory Application and setup Fail2Ban on the bastion host [Ansible Deployment Guide](https://github.com/alexcoward/Project1/wiki/Ansible-Playbook-Documentation#running-the-ansible-playbook-in-place)
4. Visit website: [teamaerialcsun.gq](teamaerialcsun.gq)