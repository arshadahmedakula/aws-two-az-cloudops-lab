# Nginx, Target Group, and Application Load Balancer

## Nginx installation

Nginx was installed on both private Ubuntu instances. The package
installation was performed from the Session Manager shell after updating
package metadata.

Typical commands:

``` bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

An initial attempt to enable Nginx before the package installation
completed returned `Unit nginx.service does not exist`. After Nginx was
installed, the service was enabled and shown as `active (running)`.

## Nginx listener

The default Nginx site was changed from port `80` to port `8080`, for
both IPv4 and IPv6 listeners, then restarted:

``` bash
sudo sed -i \
  's/listen 80 default_server;/listen 8080 default_server;/; s/listen \[::\]:80 default_server;/listen [::]:8080 default_server;/' \
  /etc/nginx/sites-available/default

sudo systemctl restart nginx
sudo systemctl status nginx
```

Local test:

``` bash
curl http://localhost:8080
```

The local response confirmed the page was served by Nginx.

## AZ-specific page content

Application A used:

``` html
<h1>Hello from Private EC2 - AZ 1A</h1>
```

Application B used:

``` html
<h1>Hello from Private EC2 - SSM Access</h1>
```

The second label describes the access method used during setup; before
final publication, consider changing it to `AZ 1B` so both backend pages
clearly identify their Availability Zone. If changed, capture the new
response and update the evidence.

Example write command:

``` bash
echo '<h1>Hello from Private EC2 - AZ 1A</h1>' | sudo tee /var/www/html/index.html
```

Replace the text with the correct AZ label on the other instance.

## Target group

-   Name: `cloudops-lab-tg`
-   Target type: Instance
-   Protocol: HTTP
-   Port: `8080`
-   Protocol version: HTTP/1.1
-   Health check path: `/` (recorded in project setup)
-   The console showed 2 total targets, 2 Healthy, 0 Unhealthy.

Recorded health-check settings from project history: - Healthy
threshold: 2 - Unhealthy threshold: 2 - Timeout: 5 seconds - Interval:
15 seconds

Verify these values in the live target group Health checks tab before
publishing.

## Application Load Balancer

-   Name: `cloudops-lab-alb`
-   Scheme: Internet-facing
-   Listener: HTTP port `80`
-   Target group: `cloudops-lab-tg`
-   Registered application targets listen on port `8080`.

The ALB DNS name was opened in Safari and returned:

``` html
Hello from Private EC2 - AZ 1A
```

This validates the public client → ALB → private target path for at
least one backend.

## Why direct private-IP curl failed

From one private instance, a direct request to the other instance's
private IP on port `8080` timed out. This is consistent with the
application Security Group allowing inbound `8080` only from the ALB
Security Group.

The correct path is:

``` text
Client → Internet-facing ALB :80 → Private EC2 target :8080
```

The direct path:

``` text
Private EC2 A → Private EC2 B :8080
```

is not allowed by the intended Security Group policy. Do not weaken the
rule just to make this test pass.

## Final validation still required

1.  Make the two HTML pages clearly identify AZ 1A and AZ 1B.
2.  Request the ALB DNS name multiple times using fresh requests.
3.  Capture evidence that each AZ-specific page can be returned through
    the ALB.
4.  Confirm both target health statuses remain Healthy.
