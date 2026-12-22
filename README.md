# FinOps: AWS EC2 Cost-Optimization Scheduler

> **Stop paying for dev servers that nobody is using.** A tag-driven EC2 stop/start scheduler built with **EventBridge Scheduler + Lambda (Python/boto3)**, plus a **self-service GitHub Actions pipeline** so developers can start or stop servers **without ever getting AWS access**.

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20Lambda%20%7C%20EventBridge%20%7C%20IAM%20%7C%20CloudTrail-FF9900?logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12%20%2F%20boto3-3776AB?logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![WSL](https://img.shields.io/badge/Workstation-WSL%20Ubuntu%20%2B%20VS%20Code-E95420?logo=ubuntu&logoColor=white)
![Jira](https://img.shields.io/badge/Tracking-Jira%20Epic%20%2B%20Subtasks-0052CC?logo=jira&logoColor=white)
![FinOps](https://img.shields.io/badge/Focus-FinOps%20%2F%20Cost%20Optimization-2E7D32)
![Status](https://img.shields.io/badge/Status-Verified%20in%20CloudTrail-success)

**Region:** `ap-south-1` (Mumbai) | **Schedule:** stop 7 PM IST, start 8 AM IST | **Saving:** about **54% fewer running hours** per dev server (11 h instead of 24 h)

---

## Table of contents

1. [Project summary and business problem](#1-project-summary-and-business-problem)
2. [Results at a glance](#2-results-at-a-glance)
3. [Tools and why I used each one](#3-tools-and-why-i-used-each-one)
4. [Architecture](#4-architecture)
5. [Design decisions](#5-design-decisions)
6. [Step-by-step build with exact commands](#6-step-by-step-build-with-exact-commands)
7. [The code (Lambda + pipeline)](#7-the-code)
8. [Errors I hit and how I fixed them](#8-errors-i-hit-and-how-i-fixed-them)
9. [Proof it works](#9-proof-it-works)
10. [Cost-saving math](#10-cost-saving-math)
11. [Runbook](#11-runbook)
12. [Risks and next improvements](#12-risks-and-next-improvements)
13. [Jira mapping](#13-jira-mapping)
14. [How to reproduce it yourself and clean up safely](#14-how-to-reproduce-it-yourself-and-clean-up-safely)
15. [Repository layout and credits](#15-repository-layout-and-credits)

---

## 1. Project summary and business problem

**Problem.** Development and test servers usually run 24 hours a day, but developers only use them during working hours. In a cloud bill this is pure waste: an instance that is idle at night still costs money for every hour it is running. FinOps is the practice of getting the most value from every cloud dollar without hurting performance.

**Solution.** I built a small automation that:

1. **Finds** every EC2 instance tagged `AutoManage=True` (so only servers that opted in are touched).
2. **Stops** them every day at **7:00 PM IST** and **starts** them at **8:00 AM IST** using **EventBridge Scheduler** triggering two small **Lambda** functions.
3. Gives developers a **button** (GitHub Actions `workflow_dispatch`) to start or stop a server outside working hours, **without giving them AWS credentials**.
4. Is **least-privilege** (the automation can only start/stop tagged instances), **auditable** (CloudTrail shows who did what) and **reversible** (schedules can be disabled in one command).

**Scope.** This is a hands-on practice project built on my own AWS account while following a FinOps / cost-optimization course. The reference code (two Lambda scripts and the workflow file) comes from the course repository; everything around it, including the IAM design, tagging, scheduling, testing, verification through CloudTrail, the waste audit, troubleshooting and documentation, is my own work. See [Credits](#15-repository-layout-and-credits).

---

## 2. Results at a glance

| What | Result |
|---|---|
| Dev server running hours | **24 h down to 11 h per day** (8 AM to 7 PM) |
| Running-hour saving | **13 / 24 = about 54%** |
| Automation proof | CloudTrail shows scheduler roles stopping the server at 19:00 IST (20 and 21 Dec 2026) and starting it at 08:00 IST (21 and 22 Dec 2026) with nobody touching it |
| Self-service pipeline | 2 green GitHub Actions runs: #1 stop (22 s) and #2 start (19 s), verified with the AWS CLI |
| Security | Lambda role and GitHub IAM user can start/stop **only** instances tagged `AutoManage=True`; admin keys never leave my laptop |
| Waste audit | No orphaned EBS volumes, no unused Elastic IPs, no idle load balancers or NAT gateways, all disks are gp3, CPU of the dev server under 1% |
| Cleanup | Server stopped and both schedules **disabled** after the demo, so no further cost |

![Running hours before and after](docs/images/savings-8am-7pm-vs-24h.png)

---

## 3. Tools and why I used each one

| Tool | Purpose in this project | Why this and not something else |
|---|---|---|
| **WSL Ubuntu + VS Code** | Linux terminal and editor on a Windows laptop | Same shell as real DevOps work; VS Code opens the repo inside WSL |
| **Git + GitHub** | Version control, private repo `Jhansi-112/EC2-Controller`, hosts the pipeline | Everything is code, reviewable and reproducible |
| **AWS CLI v2** | Create, inspect and verify resources from the terminal | Fast, scriptable, and every command can be pasted into docs |
| **IAM (users, role, policies)** | Permissions for me, for Lambda and for GitHub | Least privilege: each actor gets only what it needs |
| **EC2 (t3.micro, gp3)** | The dev server being scheduled | T family is for dev/test; gp3 is cheaper and faster than gp2 |
| **Tags** | `Name`, `Env`, `Owner`, `AutoManage=True` | Cost allocation and safe targeting of automation |
| **AWS Lambda (Python 3.12, boto3)** | Two tiny functions: stop and start | Pay only per run (almost zero), no server to manage |
| **EventBridge Scheduler** | Cron triggers in IST for the Lambdas | Managed "alarm clock" with time-zone support |
| **GitHub Actions** | Self-service start/stop for developers | Devs get a button, not AWS keys |
| **CloudTrail** | Audit trail of every start/stop | Proof of automation and accountability |
| **CloudWatch** | Lambda logs and CPU metrics | Rightsizing starts with measuring |
| **Jira** | Epic and subtasks per step | Work is planned and tracked like in a company |

---

## 4. Architecture

![Architecture flow](docs/images/architecture-flow.png)

```mermaid
flowchart LR
  subgraph AUTO["Path 1 - Automatic schedule (no human)"]
    EB["EventBridge Scheduler<br/>ec2-stop-7pm-ist (0 19 * * ? *)<br/>ec2-start-8am-ist (0 8 * * ? *)<br/>time zone Asia/Kolkata"]
    LS["Lambda ec2-stop-scheduler"]
    LT["Lambda ec2-start-scheduler"]
    ROLE["IAM role ec2-scheduler-lambda-role<br/>Start/Stop only if AutoManage=True"]
    EB -- "7 PM" --> LS
    EB -- "8 AM" --> LT
    LS -. assumes .-> ROLE
    LT -. assumes .-> ROLE
  end
  subgraph SELF["Path 2 - Self-service pipeline"]
    DEV["Developer clicks Run workflow"]
    GH["GitHub Actions<br/>EC2 Start/Stop (workflow_dispatch)"]
    USR["IAM user github-actions-ec2-controller<br/>policy github-ec2-start-stop-tagged"]
    DEV --> GH -- "secrets" --> USR
  end
  EC2["EC2 finops-dev-test<br/>t3.micro, gp3<br/>Tags: Env=dev, Owner=jhansi, AutoManage=True"]
  ROLE -- "Describe + Start/Stop" --> EC2
  USR -- "Describe + Start/Stop" --> EC2
  EC2 --> CT["CloudTrail audit + CloudWatch logs/metrics"]
```

More detail: [docs/architecture.md](docs/architecture.md).

---

## 5. Design decisions

| Decision | Why |
|---|---|
| **Tag `AutoManage=True` as the switch** | Only servers that opt in are touched. My 3 older servers have no tag, so automation can never stop them. Note: `True` is case-sensitive in the script. |
| **Two single-purpose Lambdas (stop, start)** | Simple to schedule, test and explain; a bug in one cannot break the other |
| **IAM role scoped by tag condition** | `StartInstances`/`StopInstances` allowed only when `aws:ResourceTag/AutoManage` equals `True`. `DescribeInstances` cannot be filtered by tag, so it is allowed on `*` |
| **Separate IAM user for GitHub** | If a GitHub secret leaks, the blast radius is "start/stop tagged dev servers", not "my whole AWS account". My admin CLI keys stay on my laptop only |
| **EventBridge Scheduler with `Asia/Kolkata`** | Without the time zone the cron would run in UTC (5.5 hours off) |
| **Timeout 30 s instead of the default 3 s** | The test run took about 4.4 s, so the default would have failed |
| **Read-only audit before any cleanup** | Never delete something you do not own; older servers belong to other projects |
| **Reversible cleanup (disable, not delete)** | Schedules disabled and server stopped; can be re-enabled for a demo |

![Least privilege policy](docs/images/iam-least-privilege-policy.png)

---

## 6. Step-by-step build with exact commands

> Commands run in **WSL Ubuntu** inside VS Code, in `~/projects/EC2_Controller`. Console steps are done in the AWS console in region **Asia Pacific (Mumbai) ap-south-1**. Replace placeholders such as `YOUR_GITHUB_USERNAME`. **Never paste access keys into chat, code, notes or screenshots.**

### Step 1 - Tools and my own repo

Install tools, check the AWS CLI, set my git identity, clone the course repo and push it to my own private repo.

```bash
sudo apt update && sudo apt install -y git unzip curl python3 python3-pip
aws --version                       # aws-cli/2.43.2 ...

git config --global user.name "jhansi"
git config --global user.email "you@example.com"
git config --global --list

mkdir -p ~/projects && cd ~/projects
git clone https://github.com/ankit20000/EC2_Controller.git
cd EC2_Controller && ls -a          # .git .github README.md ec2_Start.py ec2_stop.py

# My own private repo (created on github.com, no README/.gitignore/license)
git remote rename origin upstream   # upstream = course repo
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/EC2-Controller.git
git branch -M main
git push -u origin main             # username + Personal Access Token (repo + workflow scopes)
code .                              # open in VS Code
```

![Install tools](docs/images/step01-1-install-tools-apt.png)
![AWS CLI error and clone](docs/images/step01-2-aws-cli-zip-error-and-git-clone.png)

The first push was **rejected** (token without `workflow` scope). Fix is in [Errors](#8-errors-i-hit-and-how-i-fixed-them).

![Push rejected then fixed](docs/images/step01-3-push-rejected-workflow-scope-then-fixed.png)

### Step 2 - IAM user and `aws configure`

The terminal needs its own login. I created a dedicated user instead of using root keys.

1. Console > **IAM > Users > Create user** `jhansi-finops-cli` (no console access).
2. Attach `AdministratorAccess` (fine for a practice account; a real company would use least privilege).
3. **Security credentials > Create access key > Command Line Interface (CLI)**. Download the CSV once and keep it safe.

```bash
aws configure
# AWS Access Key ID:      (paste)
# AWS Secret Access Key:  (paste)
# Default region name:    ap-south-1
# Default output format:  json

aws sts get-caller-identity         # shows .../user/jhansi-finops-cli
aws ec2 describe-instances --region ap-south-1 --query "Reservations[].Instances[].InstanceId"
```

Keys are stored in `~/.aws/credentials`, outside the repo, so git never sees them.

![IAM user](docs/images/step02-iam-user-jhansi-finops-cli.png)

### Step 3 - Launch a tagged dev server

```bash
# Latest Amazon Linux 2023 AMI
AMI=$(aws ssm get-parameter --region ap-south-1 \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)
echo $AMI

# Launch t3.micro with a gp3 disk and tags
aws ec2 run-instances --region ap-south-1 --image-id $AMI --instance-type t3.micro --count 1 \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=8,VolumeType=gp3}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=finops-dev-test},{Key=AutoManage,Value=True},{Key=Env,Value=dev},{Key=Owner,Value=jhansi}]' \
  --query "Instances[0].InstanceId" --output text

# Verify
aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:AutoManage,Values=True" \
  --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name,Tags[?Key=='Name']|[0].Value]" \
  --output table
```

Result: `i-02465faa07f837a20 | t3.micro | running | finops-dev-test`.

**Tagging strategy**

| Tag | Value | Purpose |
|---|---|---|
| `Name` | `finops-dev-test` | Human-readable name |
| `Env` | `dev` | Environment, for cost reports |
| `Owner` | `jhansi` | Accountability |
| `AutoManage` | `True` | Opt-in switch for the scheduler and pipeline (case-sensitive) |

![Launch via CLI](docs/images/step03-launch-tagged-instance-cli.png)
![Instance running](docs/images/step03-ec2-instance-running.png)
![Tags](docs/images/step03-ec2-tags-automanage.png)

### Step 4 - IAM role for the Lambdas (least privilege)

A Lambda has no permissions by default, so it needs a role.

1. **IAM > Roles > Create role**: trusted entity **AWS service**, use case **Lambda**.
2. Attach the AWS-managed policy `AWSLambdaBasicExecutionRole` (lets Lambda write logs).
3. Name it `ec2-scheduler-lambda-role`.
4. Open the role > **Add permissions > Create inline policy > JSON**, paste the policy below, name it `ec2-start-stop-tagged`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "ListInstances", "Effect": "Allow", "Action": "ec2:DescribeInstances", "Resource": "*" },
    { "Sid": "StartStopOnlyTaggedInstances", "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"], "Resource": "*",
      "Condition": { "StringEquals": { "aws:ResourceTag/AutoManage": "True" } } }
  ]
}
```

Check: the Permissions tab lists **2 policies**. Optional: Trust relationships shows `lambda.amazonaws.com`. (Policy file: [policies/lambda-role-inline-ec2-start-stop-tagged.json](policies/lambda-role-inline-ec2-start-stop-tagged.json).)

![Role with two policies](docs/images/step04-iam-role-two-policies.png)

### Step 5 - The stop and start Lambdas

Create the function (console, region Mumbai): **Lambda > Create function > Author from scratch**.

| Setting | Stop function | Start function |
|---|---|---|
| Name | `ec2-stop-scheduler` | `ec2-start-scheduler` |
| Runtime | Python 3.12 | Python 3.12 |
| Execution role | existing role `ec2-scheduler-lambda-role` | same |
| Code | contents of `ec2_stop.py` | contents of `ec2_Start.py` |

For each function:

1. Replace the sample code in `lambda_function.py` with the repo file (see [The code](#7-the-code)).
2. Click **Deploy** (**before** testing; "Undeployed" means the old code is still live).
3. **Configuration > General configuration > Edit > Timeout = 30 sec**.
4. **Test** tab > event `{}` > Save > Test.

Expected: stop test returns `{"StoppedInstances": ["i-02465faa07f837a20"]}`; start test returns `{"StartedInstances": ["i-02465faa07f837a20"]}`. Running a test a second time returns an empty list and logs "No instances to stop/start".

```bash
aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:AutoManage,Values=True" \
  --query "Reservations[].Instances[].[InstanceId,State.Name]" --output table
```

![Stop code deployed](docs/images/step05-1-stop-lambda-code-deployed.png)
![Timeout 30s](docs/images/step05-2-stop-lambda-timeout-30s.png)
![Stop test succeeded](docs/images/step05-3-stop-lambda-test-succeeded.png)
![Stop log](docs/images/step05-4-stop-lambda-log-output.png)
![Start deployed](docs/images/step05-6-start-lambda-deployed.png)
![Start test succeeded](docs/images/step05-7-start-lambda-test-succeeded.png)
![Two functions](docs/images/step05-8-two-lambda-functions.png)

### Step 6 - EventBridge Scheduler (7 PM stop, 8 AM start, IST)

Lambdas only run when triggered; EventBridge Scheduler is the alarm clock. **EventBridge Scheduler > Create schedule** (twice):

| Field | Stop schedule | Start schedule |
|---|---|---|
| Name | `ec2-stop-7pm-ist` | `ec2-start-8am-ist` |
| Pattern | Recurring, cron-based | Recurring, cron-based |
| Cron | `0 19 * * ? *` | `0 8 * * ? *` |
| Flexible time window | Off | Off |
| **Time zone** | **Asia/Kolkata** | **Asia/Kolkata** |
| Target | AWS Lambda **Invoke** > `ec2-stop-scheduler` | AWS Lambda **Invoke** > `ec2-start-scheduler` |
| Payload | `{}` | `{}` |
| State / after completion | Enabled / NONE | Enabled / NONE |
| Execution role | Create new role for this schedule | Create new role for this schedule |

Cron fields: `minute hour day-of-month month day-of-week year`. The console column "Last modified" shows UTC; the schedules themselves run in IST.

![Stop schedule review](docs/images/step06-1-eventbridge-stop-schedule-review.png)
![Start schedule review](docs/images/step06-2-eventbridge-start-schedule-review.png)
![Both enabled](docs/images/step06-3-both-schedules-enabled.png)

### Step 7 - Self-service GitHub Actions pipeline

Developers open **GitHub > Actions > EC2 Start/Stop > Run workflow**, pick `start` or `stop` and click run. They never receive AWS credentials. The workflow file is the course file, unchanged.

**7A. IAM policy** `github-ec2-start-stop-tagged` (same least-privilege JSON as Step 4, see [policies/](policies/github-user-policy-github-ec2-start-stop-tagged.json)).
**7B. IAM user** `github-actions-ec2-controller` (no console access), attach that policy, create an access key (use case *Third-party service*; GitHub is a third-party service, the key itself is identical to a CLI key).
**7C. GitHub secrets**: repo > Settings > Secrets and variables > Actions > New repository secret: `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` (names must match the workflow exactly).
**7D. Get the server's private IP:**

```bash
aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:AutoManage,Values=True" \
  --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress,State.Name]" --output table
# i-02465faa07f837a20 | 172.31.1.142 | running
```

**7E. Run the workflow** with inputs `action=stop`, `private_ip=172.31.1.142`, `tag_key=AutoManage`, `tag_value=True`. Then check with the command from 7D (state must become `stopped`).
**7F. Run again with `action=start`** and check again (`running`).

![GitHub IAM policy](docs/images/step07-1-github-iam-policy-created.png)
![GitHub IAM user](docs/images/step07-2-github-actions-iam-user.png)
![Run workflow form](docs/images/step07-3-run-workflow-form.png)
![Run 1 stop](docs/images/step07-4-pipeline-run-1-stop-success.png)
![Before and after stop](docs/images/step07-5-verify-before-after-stop.png)
![Run 2 start](docs/images/step07-6-pipeline-run-2-start-success.png)
![running, stopped, running](docs/images/step07-7-verify-running-stopped-running.png)

The yellow "Node.js 20 is deprecated" annotation is only GitHub warning that `aws-actions/configure-aws-credentials@v2` should be upgraded; it does not fail the run.

### Step 8 - Rightsizing and waste audit (read-only)

Rule from the course: **measure first, then resize**. Rightsize when CPU stays under 20% or memory under 30%. These commands only look; nothing is deleted.

```bash
# 8A servers and sizes
aws ec2 describe-instances --region ap-south-1 --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name,Tags[?Key=='Name']|[0].Value]" --output table
# 8B unattached EBS volumes (these cost money for nothing)
aws ec2 describe-volumes --region ap-south-1 --filters Name=status,Values=available --query "Volumes[].[VolumeId,Size,VolumeType,CreateTime]" --output table
# 8C disk types (gp2 should become gp3)
aws ec2 describe-volumes --region ap-south-1 --query "Volumes[].[VolumeId,Size,VolumeType,State]" --output table
# 8D unused Elastic IPs
aws ec2 describe-addresses --region ap-south-1 --query "Addresses[?AssociationId==null].[PublicIp,AllocationId]" --output table
# 8E idle load balancers / NAT gateways
aws elbv2 describe-load-balancers --region ap-south-1 --query "LoadBalancers[].[LoadBalancerName,Type,State.Code]" --output table
aws ec2 describe-nat-gateways --region ap-south-1 --filter Name=state,Values=available --query "NatGateways[].[NatGatewayId,VpcId]" --output table
# 8F CPU of the dev server, last 24 h
aws cloudwatch get-metric-statistics --region ap-south-1 --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-02465faa07f837a20 \
  --start-time $(date -u -d '24 hours ago' +%FT%TZ) --end-time $(date -u +%FT%TZ) \
  --period 3600 --statistics Average --query "Datapoints[].[Timestamp,Average]" --output table
```

**Findings:** no unattached disks, no unused Elastic IPs, no load balancers or NAT gateways, all disks gp3. CPU of `finops-dev-test` was 0.17% to 0.67%, so `t3.micro` is already the right (smallest) size and **scheduling is the real saving**. The other servers in the account belong to other projects, were only inspected, and are not tagged, so automation never touches them.

![Instances and volumes](docs/images/step08-1-waste-audit-instances-volumes.png)
![CPU](docs/images/step08-2-cpu-utilization.png)

### Step 9 - Verify the automation and clean up

```bash
aws sts get-caller-identity
aws ec2 describe-instances --region ap-south-1 --instance-ids i-02465faa07f837a20 \
  --query "Reservations[].Instances[].[State.Name,LaunchTime,Tags[?Key=='Name']|[0].Value]" --output table

# Who stopped/started it? (CloudTrail)
aws cloudtrail lookup-events --region ap-south-1 \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-02465faa07f837a20 \
  --max-results 20 --query "Events[].[EventTime,EventName,Username]" --output table

aws scheduler list-schedules --region ap-south-1 --query "Schedules[].[Name,State]" --output table

# Inventory of what exists (read-only)
aws lambda list-functions --region ap-south-1 --query "Functions[].FunctionName" --output table
aws ec2 describe-volumes --region ap-south-1 --query "Volumes[].[VolumeId,State,Size,Attachments[0].InstanceId]" --output table
aws ec2 describe-addresses --region ap-south-1 --query "Addresses[].[PublicIp,InstanceId]" --output table
aws budgets describe-budgets --account-id <YOUR_ACCOUNT_ID> --query "Budgets[].[BudgetName,BudgetLimit.Amount]" --output table
```

**Cleanup chosen (reversible):** stop the server and **disable** both schedules, keep everything else (Lambdas, roles and pipeline cost about nothing).

```bash
aws ec2 stop-instances --region ap-south-1 --instance-ids i-02465faa07f837a20 \
  --query "StoppingInstances[].CurrentState.Name" --output text

sudo apt install -y jq
for N in ec2-stop-7pm-ist ec2-start-8am-ist; do
  aws scheduler get-schedule --name $N --region ap-south-1 --output json > /tmp/$N.json
  aws scheduler update-schedule --name $N --region ap-south-1 --state DISABLED \
    --schedule-expression "$(jq -r .ScheduleExpression /tmp/$N.json)" \
    --schedule-expression-timezone "$(jq -r .ScheduleExpressionTimezone /tmp/$N.json)" \
    --flexible-time-window "$(jq -c .FlexibleTimeWindow /tmp/$N.json)" \
    --target "$(jq -c .Target /tmp/$N.json)"
done
```

(`update-schedule` replaces the whole schedule, so the other fields are copied back from `get-schedule`.)

![Inventory](docs/images/step09-3-resource-inventory.png)
![Disabled and stopped](docs/images/step09-4-schedules-disabled-instance-stopped.png)

---

## 7. The code

The three files below are the reference files from the course repository. I **did not modify** them; I reviewed them line by line, deployed them and proved they work.

### `ec2_stop.py` (Lambda: ec2-stop-scheduler)

```python
import boto3

def lambda_handler(event, context):
    ec2 = boto3.client('ec2', region_name='ap-south-1')
    filters = [{
        'Name': 'tag:AutoManage',
        'Values': ['True']
    }]

    response = ec2.describe_instances(Filters=filters)
    instances_to_stop = [
        instance['InstanceId']
        for reservation in response['Reservations']
        for instance in reservation['Instances']
        if instance['State']['Name'] == 'running'
    ]

    if instances_to_stop:
        print(f"Stopping instances: {instances_to_stop}")
        ec2.stop_instances(InstanceIds=instances_to_stop)
    else:
        print("No instances to stop.")

    return {
        'StoppedInstances': instances_to_stop
    }
```

**How it works, line by line:** `boto3` is the AWS SDK; `lambda_handler` is what Lambda calls; the client is pinned to `ap-south-1` and uses the **role's** permissions (no keys in code); the filter selects `AutoManage=True`; the list comprehension keeps only instances whose state is `running`; if the list is not empty they are stopped, otherwise it logs "No instances to stop."; the return value is what you see in the Test response.

### `ec2_Start.py` (Lambda: ec2-start-scheduler)

Same logic in the opposite direction: it picks instances in state `stopped` and calls `ec2.start_instances(...)`, returning `{'StartedInstances': [...]}`.

```python
import boto3

def lambda_handler(event, context):
    ec2 = boto3.client('ec2', region_name='ap-south-1')  # Change region as needed

    # Filter EC2 instances with tag Schedule=Start
    filters = [{
        'Name': 'tag:AutoManage',
        'Values': ['True']
    }]

    # Get instances that are currently stopped
    response = ec2.describe_instances(Filters=filters)
    instances_to_start = [
        instance['InstanceId']
        for reservation in response['Reservations']
        for instance in reservation['Instances']
        if instance['State']['Name'] == 'stopped'
    ]

    # Start the instances
    if instances_to_start:
        print(f"Starting instances: {instances_to_start}")
        ec2.start_instances(InstanceIds=instances_to_start)
    else:
        print("No instances to start.")

    return {
        'StartedInstances': instances_to_start
    }
```

### `.github/workflows/ec2_control_tag_ip.yml` (GitHub Actions pipeline)

```yaml
name: EC2 Start/Stop

on:
  workflow_dispatch:
    inputs:
      action:
        description: 'Action to perform (start or stop)'
        required: true
        default: 'stop'
      private_ip:
        description: 'Private IP address of the EC2 instance'
        required: true
      tag_key:
        description: 'Tag key (e.g., Schedule)'
        required: true
      tag_value:
        description: 'Tag value (e.g., Start or Stop)'
        required: true

jobs:
  ec2_control:
    runs-on: ubuntu-latest

    steps:
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ap-south-1

    - name: Get EC2 instance ID by IP and Tag
      id: get_instance
      run: |
        INSTANCE_ID=$(aws ec2 describe-instances \
          --filters "Name=private-ip-address,Values=${{ github.event.inputs.private_ip }}" \
                    "Name=tag:${{ github.event.inputs.tag_key }},Values=${{ github.event.inputs.tag_value }}" \
          --query "Reservations[*].Instances[*].InstanceId" \
          --output text)

        if [ -z "$INSTANCE_ID" ]; then
          echo "No instance found with the given IP and tag."
          exit 1
        fi

        echo "Found EC2 instance: $INSTANCE_ID"
        echo "instance_id=$INSTANCE_ID" >> $GITHUB_OUTPUT

    - name: Start or Stop EC2 instance
      run: |
        INSTANCE_ID="${{ steps.get_instance.outputs.instance_id }}"
        ACTION="${{ github.event.inputs.action }}"

        if [ "$ACTION" == "start" ]; then
          aws ec2 start-instances --instance-ids "$INSTANCE_ID"
        elif [ "$ACTION" == "stop" ]; then
          aws ec2 stop-instances --instance-ids "$INSTANCE_ID"
        else
          echo "Invalid action: $ACTION"
          exit 1
        fi
```

*(The page shows a shortened copy: the original file also has a few extra `echo` log lines with emoji. Always use the real file from the repo.)*

**How it works:** the form inputs identify the server by **private IP + tag** (a safety double-check: both must match); the first step logs in with the repo secrets; the second finds the instance ID (fails clearly if nothing matches); the third starts or stops it.

---

## 8. Errors I hit and how I fixed them

| # | Where | Symptom | Cause | Fix |
|---|---|---|---|---|
| 1 | Step 1, AWS CLI | `unzip: End-of-central-directory signature not found` on `awscliv2.zip` (6 KB file) | The download was incomplete | Not needed: `aws --version` already showed `aws-cli/2.43.2`. Deleted the bad file: `rm -f /tmp/awscliv2.zip` |
| 2 | Step 1, first `git push` | `refusing to allow a Personal Access Token to create or update workflow ... without workflow scope` | My GitHub token had only `repo` scope; GitHub blocks pushes touching `.github/workflows/` unless the token has `workflow` | GitHub > Settings > Developer settings > Tokens (classic): tick **repo + workflow**. Since a new token was made, cleared the cached login with `rm -f ~/.git-credentials`, then `git push -u origin main` and pasted the new token as the password. (One attempt with the wrong password value failed with `Invalid username or token`; entering the new token as the password fixed it.) |
| 3 | Step 5, VS Code | I accidentally deleted the contents of `ec2_stop.py` | Editing mistake | `git status` then `git restore ec2_stop.py` brought back the last committed version; `cat ec2_stop.py` confirmed it. Tip: `Ctrl+Z` also works while the file is open |
| 4 | Step 5, Lambda | Test did not use my code; console showed **DEPLOY: Undeployed** | Pasting code only edits a draft | Click **Deploy** (wait for "Successfully updated") **before** Test |
| 5 | Step 5, Lambda | Default timeout is 3 s, but the run took about 4.4 s | Lambda default limits | Configuration > General configuration > Timeout **30 sec** |
| 6 | Step 6 notes | Notes said "about 64%" saving | Wrong arithmetic in the first write-up | Corrected: running hours go from 24 to 11, so 13/24 = **about 54%** |
| 7 | Step 7 | Yellow warning "Node.js 20 is deprecated" | The old `configure-aws-credentials@v2` action | Harmless. Future fix: upgrade the action version (see improvements) |

![Git restore](docs/images/step05-5-git-restore-deleted-file.png)

---

## 9. Proof it works

**CloudTrail shows the schedulers acting on their own.** `StopInstances` by `ec2-stop-scheduler` at 13:30 UTC (19:00 IST) on 20 and 21 Dec, and `StartInstances` by `ec2-start-scheduler` at 02:30 UTC (08:00 IST) on 21 and 22 Dec. My own earlier manual/pipeline actions appear under `github-actions-ec2-controller` and `jhansi-finops-cli`, so every actor is distinguishable.

![CloudTrail proof](docs/images/step09-1-cloudtrail-proof-1.png)
![CloudTrail and schedules enabled](docs/images/step09-2-cloudtrail-proof-2-schedules-enabled.png)

| Evidence | Where |
|---|---|
| Tags on the server | `step03-ec2-tags-automanage.png` |
| Least-privilege condition | `iam-least-privilege-policy.png` |
| Lambda test results | `step05-3`, `step05-7` |
| Schedules enabled, IST | `step06-3` |
| Green pipeline runs #1 and #2 | `step07-4`, `step07-6` |
| Daily stop/start by scheduler roles | `step09-1` |

---

## 10. Cost-saving math

* **Before:** the dev server runs 24 h/day.
* **After:** it runs 8 AM to 7 PM = **11 h/day**, so it is off 13 h/day.
* **Saving in running hours:** 13 / 24 = **54.2%** (compute only).
* **Illustrative example** using the course's sizing example (an `m5.2xlarge` at about **$0.384/h** On-Demand): always on is about 24 x 30 x 0.384 = **$276/month**; scheduled is 11 x 30 x 0.384 = **$127/month**, a saving of about **$149 per server per month**. Across 20 such servers that is about **$2,900/month**. This is arithmetic on a published example, not a measured bill: my real server is a `t3.micro`, where the saving is small in dollars but identical in percentage.
* Weekends off (Mon to Fri only) would take running hours from 77 per week (11 x 7) down to 55 (11 x 5), about **67% fewer than 168 h per week**.
* Note: a stopped instance stops compute charges, but its **EBS volume (8 GB gp3) still costs a small amount**.

![Savings chart](docs/images/savings-8am-7pm-vs-24h.png)

---

## 11. Runbook

| Situation | Action |
|---|---|
| Is the automation healthy? | `aws scheduler list-schedules --region ap-south-1 --query "Schedules[].[Name,State]" --output table` (expect `ENABLED`), then CloudTrail `lookup-events` for the instance |
| A dev needs the server after 7 PM or on leave | GitHub > Actions > **EC2 Start/Stop** > Run workflow (`action=start`, private IP, `AutoManage`, `True`). No AWS access needed |
| Server did not stop at 7 PM | Check the schedule is `ENABLED` and time zone is `Asia/Kolkata`; check the Lambda's CloudWatch logs; confirm the instance has the exact tag `AutoManage=True` (case-sensitive) and the role policy is attached |
| Lambda times out | Raise the timeout (30 s used here) |
| `AccessDenied` in Lambda | Role must be `ec2-scheduler-lambda-role` with the inline policy; instance must carry the tag |
| Pause everything | Disable both schedules (command in Step 9). Re-enable with `--state ENABLED` |
| Add another server | Add the tags (`AutoManage=True`, `Env`, `Owner`, `Name`); no code change needed |
| Pipeline fails with "No instance found" | The private IP or the tag key/value does not match the instance |
| Rotate GitHub keys | IAM > user `github-actions-ec2-controller` > Security credentials: create new key, update both repo secrets, make the old key inactive, then delete it |

---

## 12. Risks and next improvements

| Risk today | Improvement |
|---|---|
| Long-lived IAM access keys stored as GitHub secrets | Replace with **GitHub OIDC** and an assumable IAM role (no stored keys) |
| Weekends still on | Cron `0 8 ? * MON-FRI *` / `0 19 ? * MON-FRI *`, or a start on Monday only |
| Region and tag are hard-coded in the scripts | Read them from Lambda environment variables |
| Only a default zero-spend budget exists | Add a proper monthly **AWS Budget** with alerts and **Cost Anomaly Detection** |
| Resources created by hand in the console | Rebuild with **Terraform** (IAM, Lambdas, schedules) so it is repeatable and reviewable |
| Larger Intel/AMD servers | Evaluate **Graviton** (typically 20 to 40% cheaper) and confirm gp3 everywhere |
| No failure alert when a Lambda fails | CloudWatch alarm on Lambda `Errors` to SNS/email |
| Workflow uses an old action version | Upgrade `aws-actions/configure-aws-credentials` (clears the Node.js warning) |
| Admin policy on my CLI user | Replace with a scoped policy or SSO for real environments |
| Instances that must not be stopped by mistake | Keep the opt-in tag model; never tag production |

---

## 13. Jira mapping

One **Epic**, **FinOps - AWS Cloud Cost Optimization**, with one Task per step. Each Task has subtasks, acceptance criteria and board comments (To Do, In Progress, In Review, Done).

| Jira Task | Repo notes | Highlights |
|---|---|---|
| Step 1 - Set up tools and own repo | `notes/step1-setup.md` | WSL tools, clone, push, token scope fix |
| Step 2 - Create IAM user and connect AWS CLI | `notes/step2-aws-cli-setup.md` | `jhansi-finops-cli`, `aws configure`, sts check |
| Step 3 - Launch tagged t3.micro dev server | `notes/step3-launch-tagged-ec2.md` | gp3, 4 tags |
| Step 4 - Create IAM role for scheduler Lambdas | `notes/step4-iam-role-lambda.md` | least privilege |
| Step 5 - Create stop and start Lambda functions | `notes/step5-stop-start-lambdas.md` | deploy, 30 s timeout, tests |
| Step 6 - Schedule stop 7 PM and start 8 AM | `notes/step6-eventbridge-schedules.md` | cron, Asia/Kolkata |
| Step 7 - Self-service start/stop with GitHub Actions | `notes/step7-github-actions-pipeline.md` | separate IAM user, secrets, 2 runs |
| Step 8 - Rightsizing and waste audit | `notes/step8-rightsizing-waste-check.md` | read-only checks |
| Step 9 - Verify scheduler and clean up | `notes/step9-verification-cleanup.md` | CloudTrail proof, disable schedules |

Full subtasks and acceptance criteria: [docs/jira-mapping.md](docs/jira-mapping.md).

---

## 14. How to reproduce it yourself and clean up safely

**Prerequisites:** an AWS account (free tier is enough), a GitHub account, Windows with WSL Ubuntu (or any Linux/macOS terminal), VS Code. Use a **practice account** and a **budget alert**.

1. Follow [Step 1](#step-1---tools-and-my-own-repo) to [Step 7](#step-7---self-service-github-actions-pipeline) in order. Use your own names for the repo, user and tags.
2. Get the three course files from `https://github.com/ankit20000/EC2_Controller` (or copy them from the [code section](#7-the-code)).
3. Test by running the Lambdas manually first, then create the schedules, then the pipeline.
4. Watch the first scheduled stop in CloudTrail the next day.

**Cleanup (only delete things you created; check every ID first).** Replace the IDs with yours.

```bash
# 1. Pause schedules (reversible) - see Step 9 for the update-schedule loop
# 2. Stop the server (reversible)
aws ec2 stop-instances --region ap-south-1 --instance-ids <INSTANCE_ID>

# Full teardown (NOT reversible):
for N in ec2-stop-7pm-ist ec2-start-8am-ist; do aws scheduler delete-schedule --name $N --region ap-south-1; done
aws lambda delete-function --region ap-south-1 --function-name ec2-stop-scheduler
aws lambda delete-function --region ap-south-1 --function-name ec2-start-scheduler
aws ec2 terminate-instances --region ap-south-1 --instance-ids <INSTANCE_ID>   # also deletes its root volume
# IAM (console or CLI): delete the schedule execution roles, ec2-scheduler-lambda-role,
# user github-actions-ec2-controller (delete its access keys first), policy github-ec2-start-stop-tagged
# GitHub: delete the two repo secrets
```

**Safety rules:** never commit or share access keys (they live in `~/.aws/credentials` and in GitHub secrets only). If a key leaks: IAM > user > Security credentials > **Make inactive**, then **Delete**. Never touch resources that belong to other projects.

---

## 15. Repository layout and credits

```
.
├── README.md                    <- this page
├── ec2_stop.py                  <- Lambda: stop tagged instances (course reference code, unchanged)
├── ec2_Start.py                 <- Lambda: start tagged instances (course reference code, unchanged)
├── .github/workflows/ec2_control_tag_ip.yml   <- self-service pipeline (course reference code, unchanged)
├── policies/                    <- the two least-privilege IAM policies (JSON)
├── notes/                       <- my step-by-step notes, one file per step
└── docs/
    ├── architecture.md
    ├── jira-mapping.md
    └── images/                  <- annotated screenshots and diagrams
```

**Credits and honesty note.** `ec2_stop.py`, `ec2_Start.py` and the workflow file come from the trainer's reference repository [ankit20000/EC2_Controller](https://github.com/ankit20000/EC2_Controller) (kept as the `upstream` remote). I deployed and tested them in my own AWS account, designed the least-privilege IAM, tagging and scheduling around them, created a separate limited IAM identity for GitHub, verified results in CloudTrail, performed the waste audit, documented errors and fixes, and tracked the work in Jira.

This was built in a **personal practice AWS account** as part of a FinOps course. Screenshots may show the practice account number; it is not a credential. No access keys or tokens appear anywhere in this repository.
