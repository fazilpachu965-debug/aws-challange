# AWS Two-AZ Web Application

This repository contains a CloudFormation template for a small web application behind an internet-facing Application Load Balancer (ALB). Application instances run in private subnets across two Availability Zones. The app is intentionally stateless and serves a generated HTML page and a health endpoint.

## Architecture

```text
Internet
   |
   v
Application Load Balancer :80 (public subnets, two AZs)
   |
   v
Target group :80, health check GET /health
   |
   +---- EC2 / Apache (private subnet, AZ A)
   |
   +---- EC2 / Apache (private subnet, AZ B)

Private subnets -- default route --> one NAT Gateway --> Internet
```

## Presentation previews

These slides show the deployment overview, request path, subnet layout, and health/scaling behavior.

![Deployment overview](assets/aws-overview.png)

![Request flow](assets/aws-request-flow.png)

![VPC and subnet layout](assets/aws-network-layout.png)

![Health checks and scaling](assets/aws-health-and-scaling.png)

The template creates:

- One VPC (`10.0.0.0/16`), two public subnets, and two private subnets. Subnets use the first two Availability Zones available in the selected region.
- An Internet Gateway and public route table, plus one NAT Gateway and Elastic IP in public subnet A for private-subnet egress.
- An internet-facing ALB, HTTP listener on port 80, target group, and `/health` checks.
- Security groups and subnet network ACLs. The app security group permits HTTP only from the ALB security group; no SSH ingress is configured.
- An EC2 launch template and Auto Scaling group with minimum/desired capacity of 2 and maximum capacity of 4. Target tracking aims for 50% average CPU utilization.
- An EC2 IAM role and instance profile for Systems Manager Session Manager, plus a public test instance with no inbound security-group rules.

At boot, each app instance uses Amazon Linux 2023, installs Apache (`httpd`), and writes a page containing its instance ID and Availability Zone. It also writes `OK` to `/health`.

## Requirements

- AWS CLI v2 configured with credentials for the target account.
- Permissions to create the CloudFormation, EC2/VPC, Elastic Load Balancing, Auto Scaling, and IAM resources in the template. The deployment command requires `CAPABILITY_IAM`.
- For interactive shell access, the Session Manager plugin and permission to start Systems Manager sessions.

## Deploy

From the directory containing `aws-challenge.yaml`:

```bash
export AWS_REGION=ap-southeast-2
export STACK_NAME=aws-challenge

aws cloudformation validate-template \
  --template-body file://aws-challenge.yaml \
  --region "$AWS_REGION"

aws cloudformation create-stack \
  --stack-name "$STACK_NAME" \
  --template-body file://aws-challenge.yaml \
  --capabilities CAPABILITY_IAM \
  --region "$AWS_REGION"

aws cloudformation wait stack-create-complete \
  --stack-name "$STACK_NAME" \
  --region "$AWS_REGION"
```

The default instance type is `t3.micro`; `t2.micro` is also allowed. The AMI is resolved from the public Amazon Linux 2023 SSM parameter in the selected region.

View stack status and outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name "$STACK_NAME" \
  --region "$AWS_REGION" \
  --query 'Stacks[0].{Status:StackStatus,Outputs:Outputs}' \
  --output table
```

## Test the application

Get the ALB URL from the stack output, then request the homepage and health endpoint:

```bash
APP_URL="$(aws cloudformation describe-stacks \
  --stack-name "$STACK_NAME" \
  --region "$AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ApplicationURL'].OutputValue" \
  --output text)"

curl -i "$APP_URL/"
curl -i "$APP_URL/health"
```

Expected results are HTTP `200` for both requests. The homepage identifies the serving instance and AZ; `/health` returns `OK`.

### Test health-check replacement

Connect to an app instance (not the separate public test instance) using Session Manager. Find the Auto Scaling group and its instance IDs in the AWS Console, or use:

```bash
GROUP_NAME="$(aws cloudformation describe-stack-resource \
  --stack-name "$STACK_NAME" \
  --logical-resource-id AutoScalingGroup \
  --region "$AWS_REGION" \
  --query StackResourceDetail.PhysicalResourceId \
  --output text)"

aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names "$GROUP_NAME" \
  --region "$AWS_REGION" \
  --query 'AutoScalingGroups[0].Instances[*].[InstanceId,AvailabilityZone,LifecycleState,HealthStatus]' \
  --output table
```

Set `INSTANCE_ID` to one of the listed app instance IDs, then start a session:

```bash
INSTANCE_ID="replace-with-an-instance-id"
aws ssm start-session --target "$INSTANCE_ID" --region "$AWS_REGION"
```

In the remote shell, verify Apache and stop it on **one instance only**:

```bash
sudo systemctl is-active httpd
sudo systemctl stop httpd
sudo systemctl is-active httpd
```

From another terminal, keep checking `"$APP_URL/health"`. The ALB probes every 15 seconds and marks a target unhealthy after two failed checks. The remaining healthy target should continue serving requests. Because the Auto Scaling group uses ELB health checks and maintains a desired capacity of 2, it will replace an unhealthy instance; the replacement can take several minutes to become healthy. This test can terminate the instance and its Session Manager session. Do not stop Apache on both app instances.

## Security and availability notes

- The ALB accepts plain HTTP from the Internet on port 80. The template does not configure HTTPS, a TLS certificate, a custom domain, or a redirect.
- App instances have no direct Internet ingress and no SSH rule. Session Manager is the intended administrative access path.
- Security groups are stateful; network ACLs are stateless and define additional subnet-level rules.
- The ALB and app instances span two AZs, but the template has only one NAT Gateway in AZ A. Private-subnet outbound connectivity is therefore not fully AZ-redundant.
- Apache is installed during instance launch from external package repositories. Instance startup depends on outbound connectivity and repository availability.
- This is a demo web tier, not a complete production baseline. Consider HTTPS, logging and alarms, patching, least-privilege IAM, and additional resilience controls before production use.

## Costs and cleanup

The NAT Gateway, ALB, Elastic IP/public IPv4, EC2 instances, and data transfer can incur charges while the stack exists. The Auto Scaling group keeps at least two app instances, in addition to the public test instance.

Delete the stack when it is no longer needed:

```bash
aws cloudformation delete-stack \
  --stack-name "$STACK_NAME" \
  --region "$AWS_REGION"

aws cloudformation wait stack-delete-complete \
  --stack-name "$STACK_NAME" \
  --region "$AWS_REGION"
```

Stack deletion removes the resources managed by this template. Confirm the stack name and region before deleting.
