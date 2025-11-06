# Ansible-Terraform-OS-Hardening (AWS)

This repository demonstrates an end-to-end workflow for provisioning AWS EC2 Instances with Terraform and then applying OS hardening using Ansible. Instead of using an inventory plugin, we generate the Ansible inventory dynamically using a Jinja2 template based on Terraform outputs. The solution also details how SSH connections are securely established using key-based authentication while following best practices for secrets management.

**Important:**
- Never commit private keys (or any sensitive data) to version control.
- Use environment-managed secrets and tools like `ssh-copy-id` to securely populate your remote EC2's authorized keys.
- When running in CI/CD or automated environments, use a secrets manager or CI/CD secrets mechanism rather than storing keys in plain text.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Step 1: Provision AWS EC2 Instances with Terraform](#step-1-provision-aws-ec2-instances-with-terraform)
- [Step 2: Generate Dynamic Inventory via Templating](#step-2-generate-dynamic-inventory-via-templating)
- [Step 3: OS Hardening with Ansible](#step-3-os-hardening-with-ansible)
- [SSH Connection Details in Ansible](#ssh-connection-details-in-ansible)
- [Running the Workflow](#running-the-workflow)
- [Best Practices](#best-practices)
- [Additional Resources](#additional-resources)

## Overview

This solution is divided into three major stages:

1. **Provisioning AWS EC2 Instances with Terraform:**  
   Terraform creates the required AWS resources (VPC, subnet, internet gateway, security group, elastic IP, and a Linux EC2 instance) and outputs the EC2 public IP address.

2. **Dynamic Inventory Generation via Templating:**  
   A Jinja2 template is used to generate an Ansible hosts file from a JSON file containing Terraform outputs. This file is later used by Ansible as its inventory.

3. **OS Hardening with Ansible:**  
   Ansible connects over SSH (using secure key-based authentication) and applies OS hardening measures (e.g., updating packages, disabling root SSH login).

## Prerequisites

- **Terraform:** Version 0.12+
- **Ansible:** Version 2.9+
- **Python & Jinja2:** Python should be installed, along with the Jinja2 package if you plan to use the Python templating script.
- **AWS CLI (Optional):** For authentication and additional resource management.
- **SSH Key Pairs:** Create your SSH key pair locally. DO NOT store the private key in GitHub. Instead, manage it securely with environment variables, an SSH agent, or secrets management in your CI/CD system.

## Project Structure

A suggested directory layout for this solution is:

```
project/
├── terraform/
│   ├── main.tf
│   ├── outputs.tf
│   └── variables.tf
├── ansible/
│   ├── playbooks/
│   │   └── os_hardening.yml
│   ├── inventories/
│   │   ├── inventory_template.j2  # Jinja2 template for hosts file
│   │   └── hosts                  # Generated static inventory file
│   ├── vm_outputs.json             # (Will be created after terraform output)
│   └── ansible.cfg
├── scripts/
│   └── generate_inventory.py      # Python helper for templating
└── README.md
```

## Step 1: Provision AWS EC2 Instances with Terraform

Terraform is used to provision your AWS EC2 instances and supporting resources. A simplified example is shown below.

### Example `terraform/main.tf`:

```hcl
provider "aws" {
  region = var.region
}

resource "aws_vpc" "example" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "vpc-example"
  }
}

resource "aws_subnet" "example" {
  vpc_id                  = aws_vpc.example.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "${var.region}a"
  map_public_ip_on_launch = true

  tags = {
    Name = "subnet-example"
  }
}

resource "aws_internet_gateway" "example" {
  vpc_id = aws_vpc.example.id

  tags = {
    Name = "igw-example"
  }
}

resource "aws_route_table" "example" {
  vpc_id = aws_vpc.example.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.example.id
  }

  tags = {
    Name = "rt-example"
  }
}

resource "aws_route_table_association" "example" {
  subnet_id      = aws_subnet.example.id
  route_table_id = aws_route_table.example.id
}

resource "aws_security_group" "example" {
  name        = "sg-example"
  description = "Security group for example EC2 instance"
  vpc_id      = aws_vpc.example.id

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "sg-example"
  }
}

resource "aws_key_pair" "example" {
  key_name   = "example-key"
  public_key = file(var.public_key_path)
}

resource "aws_instance" "example" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  key_name               = aws_key_pair.example.key_name
  vpc_security_group_ids = [aws_security_group.example.id]
  subnet_id              = aws_subnet.example.id

  tags = {
    Name = "ec2-example"
  }
}

resource "aws_eip" "example" {
  instance = aws_instance.example.id
  domain   = "vpc"

  tags = {
    Name = "eip-example"
  }
}
```

### Example `terraform/outputs.tf`:

```hcl
output "ec2_public_ip" {
  description = "The public IP of the AWS EC2 instance"
  value       = aws_eip.example.public_ip
}
```

After running `terraform apply`, export the outputs to a JSON file for use by Ansible:

```bash
cd terraform
terraform output -json > ../ansible/vm_outputs.json
```

## Step 2: Generate Dynamic Inventory via Templating

Using the Terraform outputs, a Jinja2 template generates an Ansible hosts file.

### Example `ansible/inventories/inventory_template.j2`:

```jinja2
{% set vm_data = lookup('file', '../ansible/vm_outputs.json') | from_json %}
[aws_ec2]
{{ vm_data.ec2_public_ip.value }}
```

You can render this template using a Python script.

### Example `scripts/generate_inventory.py`:

```python
#!/usr/bin/env python3
import json
from jinja2 import Environment, FileSystemLoader

# Load the Terraform outputs
with open('../ansible/vm_outputs.json') as f:
    data = json.load(f)

# Set up the Jinja2 environment for the inventories directory
env = Environment(loader=FileSystemLoader('../ansible/inventories'))
template = env.get_template('inventory_template.j2')

# Render the dynamic inventory with Terraform data
inventory_content = template.render(ec2_public_ip=data["ec2_public_ip"])

# Write the generated inventory to the hosts file
with open('../ansible/inventories/hosts', 'w') as f:
    f.write(inventory_content)
```

Run the script to generate the `hosts` file:

```bash
cd scripts
python3 generate_inventory.py
```

The generated `hosts` file (located in `ansible/inventories/hosts`) lists the AWS EC2 public IP under the `aws_ec2` group and is used by Ansible for targeting hosts.

## Step 3: OS Hardening with Ansible

After generating the updated inventory, use Ansible to perform OS hardening on your AWS EC2 instances.

### Example `ansible/playbooks/os_hardening.yml`:

```yaml
---
- name: OS Hardening on AWS EC2
  hosts: aws_ec2
  become: yes
  tasks:
    - name: Update system packages (Ubuntu/Debian)
      apt:
        update_cache: yes
        upgrade: dist
      when: ansible_os_family == "Debian"

    - name: Disable root SSH login
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin'
        line: 'PermitRootLogin no'
      notify: Restart SSH Service

  handlers:
    - name: Restart SSH Service
      service:
        name: ssh
        state: restarted
```

## SSH Connection Details in Ansible

Ansible connects to the AWS EC2 instance(s) over SSH using key-based authentication. Here's how this is set up securely:

### 1. SSH Key Pair Generation and Distribution:

#### Generate Your Key Pair Locally:
Use the `ssh-keygen` utility on your local machine to generate your key pair.

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

This creates a private key (e.g., `~/.ssh/id_rsa`) and a public key (e.g., `~/.ssh/id_rsa.pub`). **Never store the private key in your repository.**

#### Distribute the Public Key:
Use `ssh-copy-id` to copy your public key to the remote AWS EC2 instance. This method appends your public key to the `~/.ssh/authorized_keys` on the EC2 instance so that key-based login is permitted.

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub ec2-user@<ec2_public_ip>
```

This command ensures that the remote EC2 instance recognizes your public key without storing sensitive keys in GitHub.

### 2. Using Secrets and Environment Variables:

#### CI/CD Pipelines and Secrets:
When automating deployments in your CI/CD pipeline, do not hard-code your private key. Instead, store it as a secret in your CI/CD system or use a secure secrets manager. At runtime, the CI/CD pipeline can inject the private key into the environment.

#### SSH Agent:
Alternatively, add your private key to an SSH agent on your management system. The agent holds the key in memory, preventing the need to reference the key file directly in your configuration.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```

### 3. Ansible Configuration Without Hard-Coded Keys:

In the `ansible/ansible.cfg` file, avoid hardcoding the private key path if possible. If your environment supplies the key via an SSH agent or CI/CD secrets, simply specify the remote user. You may optionally reference a key file (ensuring that it's kept secure and not checked into GitHub) during local testing.

#### Example `ansible/ansible.cfg`:

```ini
[defaults]
# Use the generated inventory file
inventory = inventories/hosts
remote_user = ec2-user

# For local testing only; in production, rely on an SSH agent or secrets injection.
private_key_file = ~/.ssh/my_aws_private_key.pem
host_key_checking = False

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

For production deployments, you can remove (or override) `private_key_file` if the SSH agent is properly configured.

With this setup, Ansible connects securely over SSH using the credentials installed on your AWS EC2 instance via `ssh-copy-id` and the secrets managed outside of your code repository.

## Running the Workflow

1. **Provision AWS EC2 Instances with Terraform:**

   ```bash
   cd terraform
   terraform init
   terraform apply -auto-approve
   ```

2. **Export Terraform Outputs:**

   ```bash
   terraform output -json > ../ansible/vm_outputs.json
   ```

3. **Generate the Ansible Inventory:**

   ```bash
   cd scripts
   python3 generate_inventory.py
   ```

4. **(Optional) Wait for EC2 Readiness:**

   Allow enough time (or use a playbook with the `wait_for` module) to ensure that the remote EC2 instances are accepting SSH connections.

   ```bash
   sleep 120  # Wait for 2 minutes for EC2 initialization
   ```

5. **Run the OS Hardening Playbook with Ansible:**

   ```bash
   cd ../ansible
   ansible-playbook playbooks/os_hardening.yml -vvvv
   ```

Ansible will connect via SSH using your secure key-based authentication (with keys distributed by `ssh-copy-id` or managed via environment secrets) and apply the OS hardening tasks.

## Best Practices

- **Secure Secrets:**  
  Never commit private keys or sensitive configuration to version control. Use SSH agents, environment variable–based secrets, or CI/CD secrets management.

- **Dynamic Inventory via Templating:**  
  Automatically generate your hosts file from Terraform outputs to avoid stale data.

- **Idempotence:**  
  Write your playbook tasks so that they can be re-run without causing unwanted changes.

- **Separation of Concerns:**  
  Keep the infrastructure provisioning (Terraform) separate from configuration management (Ansible).

- **Verbose Logging:**  
  Use increased verbosity (`-vvvv`) during troubleshooting.

- **Wait for EC2 Readiness:**  
  Ensure that EC2 instances are fully booted and accepting SSH connections before running configuration tasks.

## Additional Resources

- **Terraform Documentation:**  
  [Terraform by HashiCorp](https://www.terraform.io/docs)

- **AWS Provider for Terraform:**  
  [AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

- **Ansible Documentation:**  
  [Ansible Docs](https://docs.ansible.com)

- **Jinja2 Templating:**  
  [Jinja2 Documentation](https://jinja.palletsprojects.com)

- **Ansible Vault:**  
  [Ansible Vault Guide](https://docs.ansible.com/ansible/latest/user_guide/vault.html)

- **SSH Best Practices:**  
  Read about secure SSH key management and using `ssh-copy-id` from man pages and online resources.

---

This workflow demonstrates how to integrate AWS EC2 provisioning (via Terraform) with robust OS hardening (via Ansible) while ensuring secure SSH connectivity without exposing private keys in version control. With dynamic inventory templating and secrets managed outside the repository, you establish a scalable, secure automation pipeline.

**Happy provisioning and hardening!**
