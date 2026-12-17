# IAM and Systems Manager Session Manager

## EC2 instance role

IAM role: `cloudops-lab-ssm-role`

The role trust relationship allows the EC2 service (`ec2.amazonaws.com`)
to assume the role using `sts:AssumeRole`.

The IAM Permissions screenshot shows one AWS-managed policy attached:

-   `AmazonSSMManagedInstanceCore`

The role summary also shows an instance profile ARN associated with the
role. The role was attached to the EC2 instance profile so the SSM Agent
could obtain temporary AWS credentials from EC2 instance metadata.

## Why SSM initially failed

The initial SSM console view showed: - Session Manager connection
status: Not connected. - SSM Agent version: blank. - Error text
indicating that no valid credentials could be retrieved for the EC2
identity. - `AccessDeniedException` / instance management role not
configured for the account.

On the instance, `sudo systemctl status amazon-ssm-agent` returned:

``` text
Unit amazon-ssm-agent.service could not be found.
```

This did not prove the agent was absent. The Ubuntu image had the Snap
package installed instead of a systemd service registered under that
exact unit name.

## Agent discovery and startup

Commands used:

``` bash
snap version
sudo snap install amazon-ssm-agent --classic
sudo snap start amazon-ssm-agent
sudo snap services amazon-ssm-agent
```

The install command reported that `amazon-ssm-agent` was already
installed. Starting it returned `Started.` The service listing showed:

``` text
amazon-ssm-agent.amazon-ssm-agent   enabled   active
```

The correct service-management interface for this installation was Snap.

## Credential issue and resolution

Agent logs initially reported that it could not retrieve EC2
instance-role credentials (`no EC2 instance role found`) and could not
call the Systems Manager instance-role token API. The key correction was
to ensure the EC2 instance had the `cloudops-lab-ssm-role` instance
profile attached, with `AmazonSSMManagedInstanceCore` permissions and
the EC2 trust relationship.

After the instance profile was correctly attached and credentials became
available, the agent log showed messages equivalent to:

``` text
EC2RoleProvider Successfully connected with instance profile role credentials
CredentialRefresher Credentials ready
```

The AWS console subsequently showed: - Ping status: Online - Session
Manager connection status: Connected - SSM Agent version: `3.3.4793.0`

## How to validate SSM

On the EC2 instance:

``` bash
sudo snap services amazon-ssm-agent
```

In the AWS Console: 1. Open **Systems Manager → Fleet Manager** or **EC2
→ Instances → Connect**. 2. Select the intended instance. 3. Choose
**Session Manager**. 4. Confirm Ping status is Online and connection
status is Connected. 5. Start a session.

No inbound SSH port is required for Session Manager when the instance
has the required role and outbound connectivity to Systems Manager
endpoints.

## Endpoint curl note

A bare `curl -I` request to an AWS Systems Manager endpoint can return
HTTP `400` because the API request is not signed and is not a valid
Systems Manager API operation. That response alone is not proof that the
network path is broken. The successful Agent credential logs and green
Session Manager status are stronger end-to-end validation.

## Evidence to include

-   IAM role Permissions tab showing `AmazonSSMManagedInstanceCore`.
-   IAM role Trust relationships tab showing EC2 as the trusted service.
-   EC2 instance summary showing the attached IAM role.
-   Snap service output showing the agent active.
-   SSM console showing Online / Connected.
-   Successful Session Manager shell.
