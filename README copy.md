# AWS Two-AZ High-Availability CloudOps Lab

> A hands-on AWS networking, compute, access-management, and
> load-balancing lab deployed in the Mumbai Region (`ap-south-1`).

## Project summary

This project demonstrates a highly available web application foundation
across two Availability Zones. The application instances run in private
subnets and are reached through an internet-facing Application Load
Balancer (ALB). Private-instance administration was validated with AWS
Systems Manager Session Manager, while Nginx served a small
AZ-identifying web page on port `8080`.

The first implementation was built manually in the AWS Management
Console to understand each resource and traffic path. Terraform and
CI/CD are planned follow-on phases; they must not be described as
completed until the infrastructure has actually been recreated and
tested from code.

## Architecture at a glance

-   Region: `ap-south-1` (Asia Pacific -- Mumbai)
-   VPC: `cloudops-lab-vpc-vpc`
-   VPC IPv4 CIDR: `10.0.0.0/16`
-   Availability Zones: `ap-south-1a` and `ap-south-1b`
-   Four subnets: public and private in each AZ
-   Internet Gateway for public-subnet internet routing
-   Public NAT Gateway: `cloudops-lab-nat-1a`
-   Private EC2 application instances, associated with an Auto Scaling
    Group
-   Application Load Balancer: `cloudops-lab-alb`
-   Target group: `cloudops-lab-tg`, HTTP on port `8080`
-   IAM role: `cloudops-lab-ssm-role`
-   Nginx web server on each application instance
-   Session Manager used for browser-based administrative access

See
[`documentation/architecture-and-networking.md`](documentation/architecture-and-networking.md)
and [`architecture/traffic-flow.md`](architecture/traffic-flow.md).

## Verified implementation evidence

The screenshots captured during the lab show:

-   VPC and four subnets created in two Availability Zones.
-   Private route tables configured with a default route to the NAT
    Gateway.
-   NAT Gateway `[NAT Gateway ID redacted]` in the public subnet in
    `ap-south-1a`; its displayed public IPv4 address was
    `[NAT public IPv4 redacted]`.
-   Private EC2 instances with private addresses `[private IP redacted; AZ 1A]` and
    `[private IP redacted; AZ 1B]`.
-   Target group `cloudops-lab-tg` configured for HTTP port `8080`.
-   Two registered targets shown as **Healthy** (zero unhealthy) in the
    target-group console.
-   IAM role `cloudops-lab-ssm-role` with the AWS-managed
    `AmazonSSMManagedInstanceCore` policy and an EC2 trust relationship.
-   SSM Agent `3.3.4793.0` shown Online and Session Manager shown
    Connected for instance `[instance ID redacted; AZ 1B]`.
-   Nginx running on the private instance at `[private IP redacted; AZ 1B]`, serving
    `Hello from Private EC2 - SSM Access`.
-   Nginx on the other private instance serving
    `Hello from Private EC2 - AZ 1A`.
-   The ALB DNS name opened in Safari and returned the AZ 1A page.

**Validation still to capture:** a separate ALB response from the AZ 1B
instance, plus final evidence of the exact Security Group rules and
final Auto Scaling Group settings. Two healthy targets prove
health-check success, but do not alone prove that both backends have
been observed serving client requests.

## Repository map

``` text
.
├── README.md
├── architecture/
│   └── traffic-flow.md
├── documentation/
│   ├── architecture-and-networking.md
│   ├── compute-and-auto-scaling.md
│   ├── iam-and-session-manager.md
│   ├── nginx-and-load-balancer.md
│   ├── troubleshooting.md
│   └── evidence-checklist.md
├── manual-implementation/
│   └── console-build-notes.md
├── screenshots/
│   └── [redacted evidence grouped by topic]
└── terraform/
    └── [reserved for the later IaC implementation]
```

## Key design decisions

1.  **Private application instances:** instances do not need public IPv4
    addresses for inbound application access.
2.  **ALB as the public entry point:** client requests arrive at the
    ALB, which forwards them to registered private targets.
3.  **Least-privilege application ingress:** application instances
    should accept TCP `8080` from the ALB Security Group, not from the
    entire internet. Direct instance-to-instance curl attempts to port
    `8080` failed under this restriction; this is consistent with the
    intended security boundary.
4.  **NAT for outbound access:** private-subnet default routes use the
    NAT Gateway for outbound internet access, such as package downloads.
    NAT is not an inbound access mechanism.
5.  **SSM for administration:** Session Manager provides managed shell
    access without opening inbound SSH to the application instances or
    distributing private SSH keys to them.

## Technology

-   Amazon VPC, EC2, Application Load Balancer, Auto Scaling, NAT
    Gateway
-   IAM and AWS Systems Manager Session Manager
-   Ubuntu Linux and Nginx
-   Git and GitHub
-   Terraform / GitHub Actions: planned follow-on work, not part of the
    verified manual deployment

## Important security note

Screenshots and examples must be reviewed before publishing. Redact AWS
account IDs, public IP addresses, private IP addresses if you prefer not
to disclose them, instance IDs, session IDs, personal notifications,
usernames, and any credentials. Never commit `.pem` private keys, AWS
access keys, session tokens, or local credential files.

## Cost and cleanup

A NAT Gateway incurs hourly and data-processing charges while it exists.
ALBs, EC2 instances, EBS volumes, public IPv4 addresses, and other
resources may also incur charges. After evidence collection, review the
live AWS resources and delete the lab resources in dependency-aware
order if the lab is no longer needed. Do not rely on this README as a
live inventory.

## Status

-   [x] Manual two-AZ network and compute lab deployed
-   [x] Private application instances created
-   [x] SSM access validated on at least one instance
-   [x] Nginx configured on port `8080`
-   [x] ALB target group shows two healthy targets
-   [x] ALB response observed in Safari
-   [ ] Capture and document AZ 1B response through the ALB
-   [ ] Capture final Security Group rules and Auto Scaling settings
-   [ ] Final screenshot redaction and repository review
-   [ ] Terraform recreation
-   [ ] CI/CD automation
