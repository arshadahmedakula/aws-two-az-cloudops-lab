# Evidence Checklist

Use this checklist before pushing screenshots to a public GitHub
repository. Prefer screenshots that prove a configuration or a
successful test, rather than many near-duplicates.

## Screenshot groups

### 01 --- VPC and subnets

-   [ ] VPC details showing `cloudops-lab-vpc-vpc` and `10.0.0.0/16`
-   [ ] Four subnets list with AZs and exact CIDRs
-   [ ] Subnet detail pages with public IPv4 auto-assignment settings if
    relevant

### 02 --- Routing and NAT

-   [ ] Internet Gateway attached to the VPC
-   [ ] Public route table with default route to Internet Gateway
-   [ ] Private AZ 1A route table with default route to NAT Gateway
-   [ ] Private AZ 1B route table with default route to NAT Gateway
-   [ ] NAT Gateway details showing Available

### 03 --- EC2 and Auto Scaling

-   [ ] EC2 instances list showing both instances, private IPs, AZs, and
    running state
-   [ ] Instance details showing no public IPv4 addresses
-   [ ] Launch template summary
-   [ ] Auto Scaling Group summary and desired/min/max capacity
-   [ ] Scaling policy details

### 04 --- IAM and SSM

-   [ ] IAM role Permissions tab with `AmazonSSMManagedInstanceCore`
-   [ ] Trust relationship JSON showing EC2 service principal
-   [ ] EC2 instance summary showing attached role
-   [ ] `snap services amazon-ssm-agent` output
-   [ ] SSM page showing Ping Online and Session Manager Connected
-   [ ] Successful Session Manager shell

### 05 --- Nginx and target health

-   [ ] `systemctl status nginx` showing active (running)
-   [ ] `curl http://localhost:8080` on each instance
-   [ ] Target group details showing HTTP:8080
-   [ ] Target group Targets tab showing two Healthy targets

### 06 --- Load balancer validation

-   [ ] ALB details showing internet-facing scheme and HTTP:80 listener
-   [ ] Listener forwarding rule to `cloudops-lab-tg`
-   [ ] Safari/browser response showing AZ 1A content
-   [ ] Safari/browser response showing AZ 1B content

### 07 --- Troubleshooting

-   [ ] SSM `systemctl` unit-not-found symptom
-   [ ] Snap agent active output
-   [ ] SSM credential error (redact account identifiers)
-   [ ] Agent log showing successful instance-profile credentials
-   [ ] Final SSM Online / Connected state
-   [ ] Nginx missing-unit symptom and final running state
-   [ ] Direct private-IP timeout plus note explaining the Security
    Group boundary

## Redaction before publishing

Redact: - AWS account IDs and account aliases - Public IP addresses and
DNS names if you do not want the lab endpoint exposed - Private IPs,
instance IDs, ENI IDs, subnet IDs, Security Group IDs, and role ARNs
where disclosure is unnecessary - Session IDs, terminal usernames, email
addresses, personal notifications, and browser profile details - Any
access keys, secret keys, passwords, private key material, or session
tokens

Never commit: - `.pem` private keys - `~/.aws/credentials` - `.env`
files containing secrets - AWS session tokens - downloaded credential
files

## Naming convention

Use clear, ordered names such as:

``` text
01-vpc-overview.png
02-subnets-two-az.png
03-public-route-table.png
04-private-route-table-az-1a.png
05-private-route-table-az-1b.png
06-nat-gateway-available.png
07-ec2-private-instances.png
08-iam-ssm-role-policy.png
09-ssm-session-connected.png
10-nginx-running-az-1a.png
11-nginx-running-az-1b.png
12-target-group-two-healthy.png
13-alb-response-az-1a.png
14-alb-response-az-1b.png
```
