# Ansible-Terraform-OS-Hardening-AWS

Automate OS hardening on AWS EC2 instances using Ansible and Terraform for production-grade security compliance.

## Project Overview

**Ansible-Terraform-OS-Hardening-AWS** integrates Infrastructure as Code (IaC) with configuration automation to enhance security compliance on AWS-managed EC2 instances. Terraform provisions the AWS infrastructure, and Ansible applies hardened OS configurations following industry security standards.

## Repository Structure

```
.
├── terraform/                 # Terraform configuration for AWS infrastructure
│   ├── main.tf               # Main AWS resource definitions
│   ├── variables.tf          # Input variables for AWS resources
│   ├── outputs.tf            # Output values from Terraform
│   └── terraform.tfvars      # Variable values (example)
├── ansible/                  # Ansible playbooks and roles
│   ├── playbook-os-hardening.yml
│   ├── roles/                # Ansible roles for hardening
│   └── group_vars/           # Group-level variable definitions
├── inventory/                # Ansible inventory configuration
│   └── aws_ec2.yml          # AWS EC2 dynamic inventory plugin
├── docs/                     # Documentation and architecture diagrams
└── README.md                 # This file
```

## Features

- ✅ Automated provisioning of AWS EC2 instances using Terraform
- ✅ Automated OS hardening applied via Ansible playbooks
- ✅ Dynamic AWS EC2 inventory integration with Ansible
- ✅ CIS benchmark compliance enforcement
- ✅ SSH security configuration lockdown
- ✅ Password policy enforcement
- ✅ Service hardening and removal of unused services
- ✅ Firewall and SELinux configuration
- ✅ System audit and logging setup
- ✅ Multi-environment support (dev, staging, production)

## Prerequisites

Before you begin, ensure you have the following installed and configured:

- **Terraform** v1.3 or higher
  - Installation: [Terraform Installation Guide](https://learn.hashicorp.com/tutorials/terraform/install-cli)
  
- **Ansible** v2.10 or higher
  - Installation: [Ansible Installation Guide](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)
  
- **AWS CLI** v2 configured with valid credentials
  - Setup: [AWS CLI Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html)
  
- **SSH key pair** created in AWS for EC2 access
  - Guide: [AWS Key Pairs Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
  
- **Python** 3.8 or higher (required for Ansible)
  
- **AWS IAM permissions** for EC2, VPC, and related services

## Quick Start

### Step 1: Clone the Repository

```bash
git clone https://github.com/AbhuSteyn/Ansible-Terraform-OS-Hardening.git
cd Ansible-Terraform-OS-Hardening
```

### Step 2: Configure AWS Credentials

Ensure your AWS credentials are configured:

```bash
aws configure
```

This will prompt for:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., us-east-1)
- Default output format (json)

### Step 3: Configure Terraform Variables

Navigate to the terraform directory and update `variables.tf` with your AWS environment specifics:

```bash
cd terraform
```

Edit `variables.tf`:

```hcl
variable "aws_region" {
  description = "AWS region for resource deployment"
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  default     = "t3.micro"
}

variable "instance_count" {
  description = "Number of EC2 instances to create"
  default     = 2
}

variable "key_name" {
  description = "AWS EC2 SSH key pair name"
  default     = "my-aws-key"
}

variable "ami_owner" {
  description = "AMI owner for Ubuntu images"
  default     = "099720109477"  # Canonical
}

variable "ami_name" {
  description = "AMI name pattern"
  default     = "ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*"
}

variable "environment" {
  description = "Environment name (dev, staging, prod)"
  default     = "dev"
}
```

### Step 4: Initialize and Deploy Terraform

```bash
terraform init
terraform plan
terraform apply
```

Review the plan output and confirm by typing `yes` when prompted.

**Output:** This will provision AWS EC2 instances with security groups and network configurations.

### Step 5: Configure Ansible AWS EC2 Inventory

Navigate to the inventory directory and verify the AWS EC2 plugin configuration:

```bash
cd ../inventory
```

Ensure `aws_ec2.yml` is configured correctly:

```yaml
---
plugin: aws_ec2
regions:
  - us-east-1
  - us-west-2
keyed_groups:
  - prefix: tag
    key: tags.Environment
  - prefix: tag
    key: tags.Name
  - key: placement.region
    prefix: aws_region
filters:
  instance-state-name: running
  tag:Environment: dev
compose:
  ansible_host: public_ip_address
```

Test inventory connectivity:

```bash
ansible-inventory -i aws_ec2.yml --list
```

### Step 6: Run Ansible OS Hardening Playbook

```bash
cd ../ansible
ansible-playbook -i ../inventory/aws_ec2.yml playbook-os-hardening.yml -u ubuntu
```

**Note:** The `-u ubuntu` flag specifies the default Ubuntu user for EC2 instances.

### Step 7: Verify Hardening

Connect to an EC2 instance and verify applied security controls:

```bash
# From inventory, get the instance IP
ansible -i ../inventory/aws_ec2.yml all -m debug -a "var=ansible_host" | head -20

# SSH into instance
ssh -i /path/to/key.pem ubuntu@<instance-ip>

# Verify hardening applied
sudo cat /etc/ssh/sshd_config | grep PermitRootLogin
sudo cat /etc/security/pwquality.conf
sudo systemctl status auditd
```

## OS Hardening Playbook Details

The Ansible playbook `playbook-os-hardening.yml` applies the following security controls:

### Security Roles Applied

#### 1. **CIS Benchmark Compliance**
Implements CIS Linux Benchmark recommendations including:
- Filesystem configuration
- Kernel hardening parameters
- Disable unnecessary services
- Remove unnecessary packages

#### 2. **SSH Hardening**
```bash
# Configuration applied:
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
X11Forwarding no
MaxAuthTries 3
MaxSessions 5
```

#### 3. **Password Policy Enforcement**
```bash
# Using PAM and pwquality:
minlen=14
dcredit=-1
ucredit=-1
ocredit=-1
lcredit=-1
difok=3
```

#### 4. **Service Hardening**
- Disable unnecessary services (avahi, cups, iscsi, etc.)
- Remove unnecessary packages
- Configure service permissions

#### 5. **Firewall Configuration**
```bash
# Configure UFW/iptables:
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
```

#### 6. **Audit and Logging**
- Configure auditd rules
- Enable system audit logging
- Set up centralized log forwarding
- Configure log rotation

#### 7. **Kernel Hardening**
```bash
# Sysctl parameters:
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
net.ipv4.conf.all.send_redirects = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1
```

#### 8. **SELinux Configuration** (if applicable)
- Set SELinux to enforcing mode
- Configure SELinux policies
- Monitor SELinux violations

## Customization

### Modify Terraform Configuration

Edit `terraform/main.tf` to customize:
- VPC and subnet IDs
- Security group rules
- Instance tags
- Auto-scaling policies
- Storage configurations

Example:

```hcl
resource "aws_instance" "hardened" {
  count           = var.instance_count
  ami             = data.aws_ami.ubuntu.id
  instance_type   = var.instance_type
  key_name        = var.key_name
  subnet_id       = aws_subnet.main.id
  security_groups = [aws_security_group.hardened.id]

  tags = {
    Name        = "hardened-instance-${count.index + 1}"
    Environment = var.environment
  }
}
```

### Modify Ansible Playbook

Edit `ansible/group_vars/all.yml` to customize hardening parameters:

```yaml
---
# SSH Configuration
ssh_max_auth_tries: 3
ssh_permit_root_login: false
ssh_password_auth: false

# Password Policy
password_min_length: 14
password_max_days: 90
password_min_days: 1
password_warn_days: 14

# Audit Configuration
enable_auditd: true
audit_rules_enabled: true

# Firewall
firewall_enabled: true
firewall_default_policy_incoming: deny
firewall_default_policy_outgoing: allow
```

### Add Custom Roles

Create new Ansible roles for additional hardening:

```bash
cd ansible/roles
ansible-galaxy init my-custom-role
```

## Troubleshooting

### Issue: Terraform Apply Fails with AWS Credential Error

**Solution:**
```bash
# Verify AWS credentials are configured
aws sts get-caller-identity

# If not configured, run:
aws configure

# Or set environment variables:
export AWS_ACCESS_KEY_ID="your-key-id"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="us-east-1"
```

### Issue: Ansible Cannot Connect to EC2 Instances

**Solution:**
```bash
# Verify inventory is populated
ansible-inventory -i inventory/aws_ec2.yml --list

# Test connectivity
ansible -i inventory/aws_ec2.yml all -m ping

# Check SSH key permissions
chmod 600 /path/to/key.pem

# Verify security group allows SSH (port 22)
aws ec2 describe-security-groups --group-ids sg-xxxxx
```

### Issue: Playbook Fails with Permission Denied

**Solution:**
```bash
# Run with sudo privileges
ansible-playbook -i inventory/aws_ec2.yml playbook-os-hardening.yml -u ubuntu --become

# Or set in ansible.cfg:
[privilege_escalation]
become=True
become_method=sudo
become_user=root
```

### Issue: Dynamic Inventory Not Working

**Solution:**
```bash
# Ensure boto3 is installed
pip install boto3 botocore

# Verify AWS credentials in environment
aws ec2 describe-instances --region us-east-1

# Check inventory plugin installation
ansible-galaxy collection install amazon.aws

# Test inventory with verbose output
ansible-inventory -i inventory/aws_ec2.yml --list -vvv
```

## Project Structure Explained

### Terraform Directory

```
terraform/
├── main.tf              # Core AWS resources (VPC, EC2, Security Groups)
├── variables.tf         # Input variable definitions
├── outputs.tf           # Output values (instance IPs, security group IDs)
├── terraform.tfvars     # Variable values file
└── .gitignore           # Ignore Terraform state files
```

### Ansible Directory

```
ansible/
├── playbook-os-hardening.yml    # Main hardening playbook
├── inventory/                   # Inventory files (not recommended, use aws_ec2.yml)
├── roles/                       # Reusable Ansible roles
│   ├── ssh-hardening/
│   ├── password-policy/
│   ├── service-hardening/
│   ├── firewall/
│   └── audit-logging/
├── group_vars/
│   └── all.yml                 # Variables for all hosts
├── host_vars/                  # Host-specific variables
└── ansible.cfg                 # Ansible configuration
```

## Best Practices

1. **State Management**: Keep Terraform state files in remote backend (S3 + DynamoDB)
   ```hcl
   terraform {
     backend "s3" {
       bucket         = "my-terraform-state"
       key            = "prod/terraform.tfstate"
       region         = "us-east-1"
       dynamodb_table = "terraform-locks"
     }
   }
   ```

2. **Idempotency**: Ansible playbooks are idempotent; run them multiple times safely

3. **Testing**: Test playbooks in dev/staging before production deployment

4. **Monitoring**: Enable CloudWatch monitoring and AWS Config for compliance

5. **Backups**: Enable EBS snapshots for instance recovery

6. **Documentation**: Maintain detailed documentation of all customizations

## Security Considerations

- Never commit AWS credentials or SSH keys to version control
- Use AWS IAM roles with least-privilege permissions
- Enable MFA for AWS account access
- Regularly update Terraform and Ansible versions
- Review security group rules periodically
- Enable AWS Config and CloudTrail for audit logging
- Implement AWS Secrets Manager for sensitive data

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/your-feature`
5. Submit a pull request

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Review existing documentation in the `docs/` folder
- Check Ansible and Terraform official documentation

## Related Resources

- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Ansible AWS Collection](https://docs.ansible.com/ansible/latest/collections/amazon/aws/index.html)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/)
- [AWS Security Best Practices](https://docs.aws.amazon.com/security/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)

---

**Last Updated:** November 2025  
**Maintained By:** Your Organization  
**Version:** 1.0.0
