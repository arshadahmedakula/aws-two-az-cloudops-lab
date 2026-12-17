# Architecture and Networking

## Region and VPC

The lab was deployed in AWS Asia Pacific (Mumbai), `ap-south-1`.

-   VPC name: `cloudops-lab-vpc-vpc`
-   VPC CIDR: `10.0.0.0/16`
-   Availability Zones: `ap-south-1a`, `ap-south-1b`
-   Subnet count: four (one public and one private subnet per AZ)

The exact subnet CIDR blocks should be copied from the final Subnets
console view before publishing. Do not infer subnet CIDRs from an EC2
private IP address.

## Subnet inventory

  ------------------------------------------------------------------------------------------------------
  Logical subnet    AZ                Subnet name visible in console                   CIDR
  ----------------- ----------------- ------------------------------------------------ -----------------
  Public A          `ap-south-1a`     `cloudops-lab-vpc-subnet-public1-ap-south-1a`    Verify in console

  Private A         `ap-south-1a`     `cloudops-lab-vpc-subnet-private1-ap-south-1a`   Verify in console

  Public B          `ap-south-1b`     `cloudops-lab-vpc-subnet-public2-ap-south-1b`    Verify in console

  Private B         `ap-south-1b`     `cloudops-lab-vpc-subnet-private2-ap-south-1b`   Verify in console
  ------------------------------------------------------------------------------------------------------

## Internet Gateway and NAT

The public subnets use an Internet Gateway route for internet
connectivity. A public NAT Gateway named `cloudops-lab-nat-1a` was
created in the public subnet in AZ `ap-south-1a`.

-   NAT Gateway ID shown in the console: `[NAT Gateway ID redacted]`
-   Connectivity type: Public
-   Displayed public IPv4: `[NAT public IPv4 redacted]`
-   The NAT Gateway reached the Available state.

The private route tables were configured with: - `10.0.0.0/16` →
`local` - `0.0.0.0/0` → NAT Gateway

The screenshots show: - `cloudops-lab-vpc-rtb-private1-ap-south-1a` -
`cloudops-lab-vpc-rtb-private2-ap-south-1b`

The second route table screenshot shows NAT target
`[NAT Gateway ID redacted]`. Re-check both route tables in the live console
before publishing the final route matrix.

## Traffic boundaries

-   Internet clients connect to the public ALB.
-   The ALB forwards requests to private EC2 targets on TCP `8080`.
-   Private instances use the NAT Gateway for outbound internet access
    when required.
-   Private EC2 instances do not need public IP addresses for
    ALB-originated application traffic.
-   SSM Agent initiates outbound connectivity to Systems Manager
    endpoints; Session Manager does not require an inbound SSH rule on
    the application instances.

## Security Groups

The intended application-tier rule is:

  Direction   Protocol     Port Source
  ----------- ---------- ------ --------------------
  Inbound     TCP          8080 ALB Security Group

Do not replace the ALB Security Group source with `0.0.0.0/0` merely to
make direct private-IP tests succeed. The direct curl attempts between
the two application instances failed, which is expected when the
application Security Group only trusts the ALB Security Group.

Before publishing, capture the ALB Security Group inbound rule (listener
port `80`) and the application Security Group inbound rule (target port
`8080`) from the console. Record outbound rules only after checking the
final live configuration.

## Subnet CIDR verification

Open **VPC → Subnets**, select each subnet, and record its IPv4 CIDR.
Add the verified values to the table above. The VPC CIDR `10.0.0.0/16`
is confirmed; the individual subnet CIDRs are not readable in the
available evidence.
