# Terraform + Ansible — Azure VM Homelab

A hands-on DevOps lab that provisions a Linux virtual machine on Microsoft Azure using Terraform and configures it with Ansible. The repository demonstrates Infrastructure as Code (IaC), cloud networking and configuration management.

## Architecture

```text
Azure
└── Resource Group (rg-homelab-devops)
    ├── Virtual Network (10.0.0.0/16)
    │   └── Subnet (10.0.2.0/24)
    ├── Public IP (static)
    ├── Network Security Group
    │   ├── SSH (port 22)
    │   └── HTTP (port 80)
    ├── Network Interface
    └── Ubuntu 22.04 LTS VM (Standard_D2s_v3)
```

After provisioning, Ansible configures the VM using these roles:

| Role | Purpose |
| --- | --- |
| `common` | Update packages and install essential utilities (git, curl, wget, htop, unzip). |
| `docker` | Install Docker CE and add the user to the docker group. |
| `nginx` | Install Nginx and create a welcome page. |

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.0
- [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/) >= 2.12
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), authenticated with `az login`
- An Azure subscription with appropriate permissions and an SSH key pair (`~/.ssh/id_rsa` and `~/.ssh/id_rsa.pub` by default).

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Luckers1/Terraform-Azure.git
cd Terraform-Azure
```

### 2. Configure Terraform variables

```bash
cp terraform.tfvars.example terraform.tfvars
```

Edit the local variables file with your own settings. Do not commit credentials or real environment configuration.

### 3. Review and provision Azure resources

```bash
terraform init
terraform plan
terraform apply
```

Review the plan before applying it; provisioning resources can incur Azure charges. The Terraform outputs include the VM's public IP.

### 4. Configure the Ansible inventory

```bash
cp ansible/inventory.ini.example ansible/inventory.ini
```

Replace the placeholder IP with the public IP from the Terraform output and verify SSH access.

### 5. Run Ansible

```bash
cd ansible
ansible-playbook -i inventory.ini playbook.yml
```

### 6. Clean up

```bash
cd ..
terraform destroy
```

Review the destruction plan, confirm only if the resources are no longer needed, and check for any remaining billable resources.

## Repository structure

```text
.
├── main.tf                      # Azure networking, security and VM resources
├── variables.tf                 # Input variables
├── outputs.tf                   # Public IP and VM ID
├── terraform.tfvars.example     # Example variables without real data
├── .gitignore                    # Local state, variables and inventory exclusions
└── ansible/
    ├── playbook.yml              # Main playbook
    ├── inventory.ini.example     # Example inventory
    ├── group_vars/
    │   └── all.yml               # Global variables
    └── roles/
        ├── common/tasks/main.yml
        ├── docker/tasks/main.yml
        └── nginx/
            ├── tasks/main.yml
            └── handlers/main.yml
```

## Technology stack

- Terraform (AzureRM provider ~> 4.0)
- Ansible
- Microsoft Azure
- Ubuntu 22.04 LTS
- Docker CE and Nginx

## Security and scope

- Keep SSH private keys, actual IP addresses, local variables, and Terraform state out of Git. For production, use a secure [remote state backend](https://developer.hashicorp.com/terraform/language/state/remote), such as Azure Storage or HCP Terraform.
- The NSG allows SSH and HTTP. Restrict source ranges and use appropriate security controls before considering public deployment.
- This is a learning lab, not a production-ready reference architecture. The documentation describes the repository configuration; a current cloud deployment is not claimed.
