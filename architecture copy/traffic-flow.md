# Architecture Traffic Flow

``` text
                         Internet clients
                                |
                                | HTTP :80
                                v
                  Internet-facing Application
                       Load Balancer (ALB)
                                |
                    forwards to target group
                     cloudops-lab-tg :8080
                         /             \
                        /               \
                       v                 v
              Private EC2 in AZ 1A  Private EC2 in AZ 1B
                 Nginx :8080           Nginx :8080
                 AZ-specific page      AZ-specific page
                       |                 |
                       +--------+--------+
                                |
                   Private subnet default route
                                |
                         NAT Gateway
                       in public subnet
                         (outbound only)
                                |
                           Internet Gateway
```

## Administrative access

``` text
Administrator
    |
    v
AWS Console / Systems Manager
    |
    v
Session Manager
    |
    v
SSM Agent on private EC2
    |
    v
EC2 instance profile credentials (IAM role)
```

Session Manager uses the instance's outbound connectivity and IAM
permissions. It does not require an inbound SSH rule on the private
application instances.

## Security boundary

The application instances accept TCP `8080` from the ALB Security Group.
The ALB is the intended application ingress path. Direct private-IP curl
from one application instance to the other was not permitted by that
rule and timed out.
