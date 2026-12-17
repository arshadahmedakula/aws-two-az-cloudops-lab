# Compute and Auto Scaling

## Application instances

Two Ubuntu EC2 instances were deployed in private subnets in separate
Availability Zones.

  -------------------------------------------------------------------------------------
  Logical target Private IPv4    Availability    Instance type  Instance ID
                 shown           Zone                           
  -------------- --------------- --------------- -------------- -----------------------
  Application A  `[private IP redacted; AZ 1A]`   `ap-south-1a`   `t3.micro`     Verify final ID

  Application B  `[private IP redacted; AZ 1B]`   `ap-south-1b`   `t3.micro`     `[instance ID redacted; AZ 1B]`
  -------------------------------------------------------------------------------------

The console screenshot for instance `[instance ID redacted; AZ 1B]` shows private
IPv4 `[private IP redacted; AZ 1B]`, no public IPv4 address, and instance type
`t3.micro`.

The second instance ID visible in the target-group evidence is
`[instance ID redacted; AZ 1A]`; verify its AZ and private IP in the EC2 console
before final publication.

## Launch template and Auto Scaling Group

Project history records: - Launch template:
`cloudops-lab-app-template` - Auto Scaling Group: `cloudops-lab-asg` -
Desired capacity: 2 - Minimum capacity: 2 - Maximum capacity: 4 - Target
tracking CPU utilization: 50%

Treat these as recorded configuration values, not proof that a scaling
event was tested. Capture the final ASG details and scaling policy page.
If the final console values differ, update this document to match the
live configuration.

## What was validated

-   Two targets were registered with the target group.
-   The target group showed 2 Healthy and 0 Unhealthy.
-   Both instances were able to run Nginx and serve local HTTP
    responses.

## What is not yet demonstrated

-   A controlled scale-out event from 2 to 3 or more instances.
-   A scale-in event.
-   An AZ failure / failover exercise.
-   Persistent application deployment through a launch-template
    user-data script.

Do not claim these as tested until evidence has been collected.
