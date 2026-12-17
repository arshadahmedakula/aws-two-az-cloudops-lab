# AWS Two-AZ High-Availability CloudOps Lab

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Terraform](https://img.shields.io/badge/IaC-Terraform-purple)
![Linux](https://img.shields.io/badge/OS-Linux-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## Project Overview

This project focuses on designing and implementing a highly available AWS infrastructure across two Availability Zones (AZs).

The infrastructure will first be provisioned manually using the AWS Management Console to develop a strong understanding of AWS networking, compute, security, and high-availability concepts.

The same infrastructure will subsequently be recreated using Terraform and integrated with GitHub Actions for CI/CD automation.

## Project Objectives

- Design a custom VPC across two Availability Zones.
- Implement public and private subnet architecture.
- Deploy an internet-facing Application Load Balancer.
- Host application instances in private subnets.
- Configure an Auto Scaling Group across two Availability Zones.
- Implement secure administrative access using Bastion Host and AWS Systems Manager (SSM).
- Configure outbound internet connectivity through a NAT Gateway.
- Implement least-privilege Security Group rules.
- Automate infrastructure provisioning using Terraform.
- Explore CI/CD automation using GitHub Actions.

## Architecture

**Planned architecture:**

- 1 VPC
- 2 Availability Zones
- 2 Public Subnets
- 2 Private Subnets
- 1 Internet Gateway
- 1 NAT Gateway
- 1 Internet-facing Application Load Balancer
- 1 Bastion Host
- 1 Auto Scaling Group
- 2 initial private EC2 application instances

### Network Design

**Public Subnets**
- Application Load Balancer
- Bastion Host in AZ-1
- NAT Gateway in AZ-1

**Private Subnets**
- Application EC2 instances
- One Auto Scaling Group distributed across both AZs
- Application listening on TCP port 8080

## Traffic Flow

### Application Traffic

1. Users access the application through the internet.
2. Requests reach the Application Load Balancer on HTTP port 80 or HTTPS port 443.
3. The ALB forwards requests to healthy private EC2 instances on TCP port 8080.
4. Application instances process incoming requests.

### Administrative Access

**Bastion Host**
- SSH access from an authorized administrator IP.
- SSH connectivity from the Bastion Host to a private EC2 instance.

**AWS Systems Manager**
- Session Manager access to a private EC2 instance.
- SSM Agent communicates with AWS Systems Manager over outbound HTTPS port 443.
- NAT Gateway provides outbound connectivity.

## Security Design

| Security Group | Inbound Rule | Source |
|---|---|---|
| ALB-SG | TCP 80, 443 | Internet |
| Bastion-SG | TCP 22 | Administrator IP |
| Private-EC2-SG | TCP 8080 | ALB-SG |
| Private-EC2-SG | TCP 22 | Bastion-SG |

SSM access will use an appropriate IAM instance profile. No inbound SSH rule is required for SSM.

## AWS Services

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| EC2 | Compute resources |
| Application Load Balancer | Traffic distribution |
| Auto Scaling Group | Automatic capacity management |
| NAT Gateway | Outbound internet connectivity |
| Internet Gateway | Public internet connectivity |
| Security Groups | Traffic control |
| IAM | Identity and access management |
| Systems Manager | Secure instance management |

## Implementation Roadmap

### Phase 1: Manual AWS Implementation

- [ ] Create VPC.
- [ ] Create public and private subnets.
- [ ] Configure Internet Gateway.
- [ ] Configure route tables.
- [ ] Create NAT Gateway.
- [ ] Configure Security Groups.
- [ ] Deploy Bastion Host.
- [ ] Configure SSM access.
- [ ] Create Launch Template.
- [ ] Configure Auto Scaling Group.
- [ ] Deploy Application Load Balancer.
- [ ] Deploy application on port 8080.
- [ ] Test connectivity and health checks.
- [ ] Document implementation with screenshots.

### Phase 2: Terraform Automation

- [ ] Configure AWS provider.
- [ ] Recreate networking infrastructure.
- [ ] Provision compute resources.
- [ ] Configure ALB and Auto Scaling.
- [ ] Organize reusable Terraform modules.
- [ ] Configure variables and outputs.
- [ ] Validate Terraform configuration.

### Phase 3: GitHub Actions CI/CD

- [ ] Create GitHub Actions workflow.
- [ ] Automate Terraform formatting.
- [ ] Automate Terraform validation.
- [ ] Configure Terraform plan.
- [ ] Implement controlled infrastructure deployment.

## Repository Structure

```text
aws-two-az-cloudops-lab/
├── README.md
├── architecture/
├── documentation/
├── screenshots/
├── manual-implementation/
├── terraform/
└── .gitignore
```

## Cost Considerations

This project uses AWS resources that may incur charges, including EC2, NAT Gateway, Application Load Balancer, and data transfer.

A single NAT Gateway is intentionally selected to reduce lab costs. This introduces an Availability Zone dependency for outbound connectivity.

Resources will be monitored and removed when no longer required.

## Learning Outcomes

- AWS networking and VPC architecture
- Public and private subnet routing
- Security Groups and access control
- Bastion Host and SSH connectivity
- AWS Systems Manager
- Load balancing and health checks
- Auto Scaling and high availability
- Infrastructure as Code
- Git and GitHub version control
- CI/CD automation

## Project Status

Currently preparing the manual AWS implementation.

Architecture diagrams, implementation screenshots, configuration details, testing results, and Terraform code will be added as the project progresses.

---

**Author:** Arshad Ahmed

**Focus Areas:** AWS | CloudOps | DevOps | Terraform | Linux | CI/CD