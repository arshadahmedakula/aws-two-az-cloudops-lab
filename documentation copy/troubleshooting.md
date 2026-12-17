# Troubleshooting Journal

This file records real issues encountered during the manual deployment.
Keeping the symptoms, diagnosis, fix, and verification is useful
portfolio evidence.

## 1. SSM Agent service not found

**Symptom**

``` text
sudo systemctl status amazon-ssm-agent
Unit amazon-ssm-agent.service could not be found.
```

**Diagnosis**

The agent was installed as a Snap package. It was not exposed under the
expected systemd unit name.

**Fix**

``` bash
sudo snap install amazon-ssm-agent --classic
sudo snap start amazon-ssm-agent
sudo snap services amazon-ssm-agent
```

The install reported that the Snap was already installed; the Snap
service was started and shown active.

**Verification**

`sudo snap services amazon-ssm-agent` showed the SSM Agent service
enabled and active.

## 2. SSM Agent could not obtain EC2 role credentials

**Symptom**

Agent logs included: - `no EC2 instance role found` - failed EC2
metadata request - inability to call the Systems Manager instance role
token API - `AccessDeniedException` and no valid credentials for EC2
identity

**Diagnosis**

The SSM Agent process was running, but it did not yet have usable
credentials from an EC2 instance profile.

**Fix**

Attach the intended instance profile using IAM role
`cloudops-lab-ssm-role`, with: - EC2 service trust relationship
(`ec2.amazonaws.com`) - AWS-managed `AmazonSSMManagedInstanceCore`
policy

**Verification**

Agent logs later reported successful connection with instance-profile
role credentials and `Credentials ready`. The EC2 Connect page changed
to Ping Online and Session Manager Connected.

## 3. Nginx unit did not exist

**Symptom**

``` text
Failed to enable unit: Unit nginx.service does not exist
```

**Diagnosis**

Nginx had not yet been installed; package metadata had been refreshed,
but the service unit was not present.

**Fix**

``` bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

**Verification**

Nginx showed `active (running)`.

## 4. Direct private-IP request timed out

**Symptom**

A private instance ran:

``` bash
curl http://<other-private-ip>:8080
```

and received a connection timeout.

**Diagnosis**

The application Security Group was intentionally restricted to accept
inbound TCP `8080` from the ALB Security Group. A request from the peer
EC2 instance did not match that source rule.

**Resolution**

No change was required for the intended architecture. The ALB is the
authorized entry point to the application targets. Validate through the
ALB DNS name instead.

## 5. Unsigned curl request to Systems Manager endpoint returned HTTP 400

**Symptom**

A simple `curl -I` request to an SSM regional endpoint returned
`HTTP/1.1 400 Bad Request`.

**Diagnosis**

The request was not a properly signed AWS API request. A generic HEAD
request is not a valid end-to-end SSM Agent health test.

**Resolution**

Use the Agent logs, IAM instance profile, and Systems Manager console
status for validation. The final console showed Online / Connected.

## Lessons learned

-   A running agent still needs valid IAM credentials.
-   Package installation method determines how a service is managed.
-   A healthy target is different from unrestricted instance-to-instance
    connectivity.
-   Security Group restrictions should be tested against the intended
    traffic path.
-   A successful browser response through the ALB is end-to-end evidence
    for the public application path.
