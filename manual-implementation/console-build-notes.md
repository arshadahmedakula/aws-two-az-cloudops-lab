# Manual AWS Console Build Notes

This is a high-level record of the console implementation. Update any
field marked **verify** from the final AWS console state before treating
it as an exact runbook.

1.  Select AWS Region `ap-south-1` (Mumbai).
2.  Create VPC `cloudops-lab-vpc-vpc` with IPv4 CIDR `10.0.0.0/16`.
3.  Create public and private subnets in `ap-south-1a` and
    `ap-south-1b`.
4.  Attach an Internet Gateway to the VPC.
5.  Create a public route table with `10.0.0.0/16 → local` and
    `0.0.0.0/0 → Internet Gateway`; associate public subnets.
6.  Create NAT Gateway `cloudops-lab-nat-1a` in the public subnet in
    `ap-south-1a`, allocate/associate an Elastic IP, and wait until
    Available.
7.  Configure private route tables with `10.0.0.0/16 → local` and
    `0.0.0.0/0 → NAT Gateway`; associate each private subnet.
8.  Create Security Groups for the ALB and application instances.
    Restrict application inbound TCP `8080` to the ALB Security Group.
9.  Create IAM role `cloudops-lab-ssm-role`, trust EC2, and attach
    `AmazonSSMManagedInstanceCore`.
10. Create launch template `cloudops-lab-app-template` and Auto Scaling
    Group `cloudops-lab-asg` across the two private subnets. Verify the
    final capacity and scaling policy in the console.
11. Deploy two Ubuntu EC2 application instances in the private subnets.
12. Ensure the EC2 instances use the SSM instance profile. Confirm the
    SSM Agent is active and Session Manager shows Online / Connected.
13. Install Nginx on both instances, configure it to listen on port
    `8080`, and place AZ-identifying HTML content at
    `/var/www/html/index.html`.
14. Create target group `cloudops-lab-tg` using HTTP port `8080` and
    health check path `/`.
15. Create internet-facing ALB `cloudops-lab-alb` with HTTP listener
    port `80`, forwarding to `cloudops-lab-tg`.
16. Register the two application instances and verify both targets are
    Healthy.
17. Open the ALB DNS name in a browser and verify that the application
    page is returned.
18. Capture final evidence and review AWS costs before leaving resources
    running.

## Values to verify before publication

-   Exact four subnet CIDRs
-   Internet Gateway ID and public route table name
-   Both private route table IDs and NAT default routes
-   ALB Security Group and application Security Group names / rules
-   Both instance IDs, AZs, and private IPs
-   Launch template AMI, instance type, and user data
-   Auto Scaling Group min/desired/max and scaling policy
-   Target group health check thresholds and timing
-   ALB listener forwarding rule
