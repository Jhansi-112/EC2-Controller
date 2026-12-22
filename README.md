# FinOps: AWS Cloud Cost Optimization (EC2 Scheduler)

Automatically stop dev/test EC2 servers at night and start them in the morning, let developers start/stop servers from GitHub without AWS access, and audit the account for waste.

Based on a FinOps class and the trainer's repo (ankit20000/EC2_Controller). Region: ap-south-1 (Mumbai). Time zone: IST.

## 1. What is FinOps (theory)
- FinOps = getting the most value from cloud money. Goal: lower bill without hurting performance (not the lowest possible bill).
- Engineering, finance and business share ownership of the bill. A 10% saving is huge for big companies.
- Rightsizing: aim for 50-60% utilisation. Downsize if CPU stays under 20% or memory under 30%.
- Scheduling: non-prod servers off outside working hours. Off 7 PM to 8 AM = 13 h/day off = about 54% fewer running hours.
- Cheaper options: Graviton (AWS ARM chips, 20-40% cheaper), gp3 disks instead of gp2 (cheaper and faster), delete unused volumes/Elastic IPs, avoid NAT Gateway when not needed.
- Pricing models: On-Demand (pay per second), Savings Plans/Reserved (1-3 year commit, up to 72%), Spot (up to 90% off, can be taken back with 2 minutes notice; only for dev/stateless, never databases).
- Instance families: T (dev/test, burstable), M (balanced default), C (compute), R (memory), I/D (storage), G/P (GPU).
- App servers are CPU-heavy, DB servers are memory-heavy. Measure CPU, memory, network and disk before resizing.
- AWS tools: Cost Explorer, Budgets, Cost Anomaly Detection, Compute Optimizer, Trusted Advisor, Savings Plans.

## 2. Architecture
```
EventBridge Scheduler (IST)
   7 PM  ->  Lambda ec2-stop-scheduler  -> stops EC2 with tag AutoManage=True
   8 AM  ->  Lambda ec2-start-scheduler -> starts EC2 with tag AutoManage=True

Developer -> GitHub Actions (workflow_dispatch form)
          -> limited IAM user (stored as secrets) -> start/stop one EC2 by private IP + tag
```
- Lambdas use IAM role `ec2-scheduler-lambda-role` (least privilege: describe, plus start/stop only on tagged servers).
- GitHub uses a separate IAM user `github-actions-ec2-controller` with the same limited permissions.

## 3. Repo contents
- `ec2_stop.py` and `ec2_Start.py`: trainer's Lambda code (Python, boto3), unchanged.
- `.github/workflows/ec2_control_tag_ip.yml`: trainer's GitHub Actions pipeline, unchanged.
- `notes/`: step-by-step notes for each step (and the trainer's original README).

## 4. Step-by-step: what I did

### Step 0: Budget (safety net)
AWS Console > Billing > Budgets > Create budget > Monthly cost budget, name `practice-budget`, amount $10, add email alert.
Why: practice should never give a surprise bill.

### Step 1: Tools and my own repo (WSL Ubuntu)
Commands and why:
```
sudo apt update && sudo apt install -y git unzip curl python3 python3-pip   # tools: git, download/extract, Python for Lambda code
aws --version                       # output: aws-cli/2.43.2 ... (AWS CLI already installed)
git config --global user.name "jhansi"
git config --global user.email "<my-email>"
git config --global --list          # output: user.name=jhansi, user.email=<my-email>
mkdir -p ~/projects && cd ~/projects
git clone https://github.com/ankit20000/EC2_Controller.git   # download trainer's repo
cd EC2_Controller && ls -a          # output: .git .github README.md ec2_Start.py ec2_stop.py
```
Created a private GitHub repo `EC2-Controller` (no README), then pointed git to it:
```
git remote rename origin upstream   # trainer's repo is now "upstream"
git remote add origin https://github.com/Jhansi-112/EC2-Controller.git   # my repo is "origin"
git branch -M main
git push -u origin main
```
Result: code pushed (after fixing a token problem, see Troubleshooting). Opened the project in VS Code with `code .`.

### Step 2: Connect the AWS CLI (IAM user + aws configure)
Why: the terminal needs its own AWS login; never use root keys.
Console steps:
1. IAM > Users > Create user `jhansi-finops-cli`, no console access.
2. Attach policy `AdministratorAccess` (practice account only; in a company use least privilege).
3. Security credentials > Create access key > use case "Command Line Interface (CLI)". Saved the CSV.
Terminal:
```
aws configure
# AWS Access Key ID: <key>
# AWS Secret Access Key: <secret>
# Default region name: ap-south-1
# Default output format: json
aws sts get-caller-identity
```
Output: JSON with `"Arn": "arn:aws:iam::<account>:user/jhansi-finops-cli"`.
```
aws ec2 describe-instances --region ap-south-1 --query "Reservations[].Instances[].InstanceId"
```
Output: 3 instance IDs (old servers from other projects, all stopped, no AutoManage tag). I left them untouched.
Keys are stored in `~/.aws/credentials`, outside the repo, so git never sees them.

### Step 3: Launch a tagged practice server
Why: a small dev server for the automation to stop/start. Tags let the automation find only the right servers.
```
AMI=$(aws ssm get-parameter --region ap-south-1 --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query Parameter.Value --output text)
echo $AMI                           # output: ami-0960c2f9139091f16
aws ec2 run-instances --region ap-south-1 --image-id $AMI --instance-type t3.micro --count 1 \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=8,VolumeType=gp3}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=finops-dev-test},{Key=AutoManage,Value=True},{Key=Env,Value=dev},{Key=Owner,Value=jhansi}]' \
  --query "Instances[0].InstanceId" --output text
# output: i-02465faa07f837a20
aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:AutoManage,Values=True" \
  --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name,Tags[?Key=='Name']|[0].Value]" --output table
# output: i-02465faa07f837a20 | t3.micro | running | finops-dev-test
```
Verified in the console (EC2 > Instance > Tags): Name=finops-dev-test, Env=dev, Owner=jhansi, AutoManage=True. Disk type gp3.
Design choices: t3 family for dev/test, gp3 instead of gp2, tag value `True` with capital T because the Lambda filter is case-sensitive.

### Step 4: IAM role for the Lambda functions
Why: a Lambda has no AWS permissions by default. This role lets it list servers and stop/start only servers tagged AutoManage=True (least privilege).
Console:
1. IAM > Roles > Create role > Trusted entity: AWS service > Use case: Lambda.
2. Attach managed policy `AWSLambdaBasicExecutionRole` (lets Lambda write logs).
3. Role name `ec2-scheduler-lambda-role` > Create role.
4. Open the role > Add permissions > Create inline policy > JSON, name `ec2-start-stop-tagged`:
```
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
Verified: Permissions tab shows 2 policies (AWSLambdaBasicExecutionRole AWS managed, ec2-start-stop-tagged inline).
`DescribeInstances` must allow all resources because AWS cannot filter a list call by tag.

### Step 5: Stop and Start Lambda functions
Read the trainer's code first:
```
cat ec2_stop.py
cat ec2_Start.py
```
What the code does (boto3, region ap-south-1, filter tag:AutoManage=True):
- ec2_stop.py: keeps instances in state `running`, calls `ec2.stop_instances`.
- ec2_Start.py: keeps instances in state `stopped`, calls `ec2.start_instances`.
The repo on my laptop is only a copy and Lambda runs in AWS, so I copied the file content into each function once (no code changes).

Stop Lambda:
1. Lambda console (region Mumbai) > Create function > Author from scratch.
2. Name `ec2-stop-scheduler`, runtime Python 3.12, execution role: existing `ec2-scheduler-lambda-role`.
3. Code tab > replaced the sample code with ec2_stop.py > clicked **Deploy**.
4. Configuration > General configuration > Edit > Timeout 3 s -> 30 s.
5. Test tab > event `test1` with `{}` > Test.
Output:
```
{"StoppedInstances": ["i-02465faa07f837a20"]}
```
Log: `Stopping instances: ['i-02465faa07f837a20']`, duration about 4.4 s (the default 3 s timeout would have failed).
Verified with `describe-instances`: state `stopped`.

Start Lambda: created a separate function `ec2-start-scheduler` the same way (Python 3.12, same role, ec2_Start.py, Deploy, timeout 30 s, test `{}`).
Output:
```
{"StartedInstances": ["i-02465faa07f837a20"]}
```
Log: `Starting instances: ['i-02465faa07f837a20']`. Verified: state `running`.
Why two Lambdas: one job each, easier to schedule and debug.

### Step 6: EventBridge Scheduler (automatic stop 7 PM, start 8 AM IST)
Why: the Lambdas only run when I press Test. EventBridge Scheduler is the alarm clock that triggers them.
Console: EventBridge Scheduler > Create schedule.
- Schedule 1: name `ec2-stop-7pm-ist`, group default, Recurring > Cron-based, expression `0 19 * * ? *` (minute hour day-of-month month day-of-week year = 7:00 PM daily), flexible time window Off, time zone **Asia/Kolkata**. Target: AWS Lambda > Invoke > `ec2-stop-scheduler`, payload `{}`. Schedule state Enabled, action after completion NONE, default retry policy, create a new execution role for the schedule.
- Schedule 2: name `ec2-start-8am-ist`, cron `0 8 * * ? *`, same settings, target `ec2-start-scheduler`.
Verified: Schedules list shows both as Enabled, target type LAMBDA_Invoke.
The console shows "Last modified" in UTC. The schedules themselves run in IST because the time zone was set at creation.

### Step 7: GitHub Actions pipeline for developers
Why: developers sometimes need a server at night or when I'm on leave. They get a button in GitHub, never AWS access.
The trainer's pipeline `.github/workflows/ec2_control_tag_ip.yml` was used unchanged (`cat .github/workflows/ec2_control_tag_ip.yml`):
- Trigger: `workflow_dispatch` with inputs `action` (start/stop), `private_ip`, `tag_key`, `tag_value`.
- Step 1: `aws-actions/configure-aws-credentials` with secrets `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, region ap-south-1.
- Step 2: find the instance ID by private IP and tag with `aws ec2 describe-instances --filters ...`.
- Step 3: `aws ec2 start-instances` or `stop-instances`.
Setup:
1. IAM > Policies > Create policy `github-ec2-start-stop-tagged` (DescribeInstances on all; Start/Stop only where aws:ResourceTag/AutoManage = True; same idea as Step 4).
2. IAM > Users > Create user `github-actions-ec2-controller` (no console access), attach that policy.
3. Create an access key for it (use case: Third-party service, because GitHub Actions is an outside service).
4. GitHub repo > Settings > Secrets and variables > Actions > New repository secret: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`.
5. Get the server's private IP:
```
aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:AutoManage,Values=True" \
  --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress,State.Name]" --output table
# output: i-02465faa07f837a20 | 172.31.1.142 | running
```
6. Actions > EC2 Start/Stop > Run workflow with action=stop, private_ip=172.31.1.142, tag_key=AutoManage, tag_value=True.
   Run #1: Success (19 s). The same describe-instances command then showed `stopped`.
7. Run workflow again with action=start (same other inputs).
   Run #2: Success (19 s). describe-instances showed `running`.
Why a separate IAM user for GitHub: my CLI user is admin and its keys live on my laptop. GitHub gets only a limited user, so a leak can only start/stop tagged servers.

### Step 8: Rightsizing and waste checks (read-only, nothing deleted)
Why: FinOps audits look at the whole account. Waste hides in oversized servers, unattached EBS volumes, unused Elastic IPs, idle load balancers and NAT gateways, and gp2 disks.
```
# servers and sizes
aws ec2 describe-instances --region ap-south-1 --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name,Tags[?Key=='Name']|[0].Value]" --output table
# unattached volumes (cost money for nothing)
aws ec2 describe-volumes --region ap-south-1 --filters Name=status,Values=available --query "Volumes[].[VolumeId,Size,VolumeType,CreateTime]" --output table
# all volumes and types
aws ec2 describe-volumes --region ap-south-1 --query "Volumes[].[VolumeId,Size,VolumeType,State]" --output table
# unused Elastic IPs
aws ec2 describe-addresses --region ap-south-1 --query "Addresses[?AssociationId==null].[PublicIp,AllocationId]" --output table
# load balancers and NAT gateways
aws elbv2 describe-load-balancers --region ap-south-1 --query "LoadBalancers[].[LoadBalancerName,Type,State.Code]" --output table
aws ec2 describe-nat-gateways --region ap-south-1 --filter Name=state,Values=available --query "NatGateways[].[NatGatewayId,VpcId]" --output table
# CPU of the dev server, last 24 hours, hourly average
aws cloudwatch get-metric-statistics --region ap-south-1 --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-02465faa07f837a20 --start-time $(date -u -d '24 hours ago' +%FT%TZ) --end-time $(date -u +%FT%TZ) --period 3600 --statistics Average --query "Datapoints[].[Timestamp,Average]" --output table
```
Results:
- Servers: all t3.micro; finops-dev-test running, the other servers in the account stopped.
- Unattached volumes: none. Volumes: 8, 8, 8 and 20 GB, all gp3, all in use.
- Unused Elastic IPs: none. Load balancers: none. NAT gateways: none.
- CPU of finops-dev-test: hourly averages between 0.17% and 0.67%.
Findings: no waste found; CPU is far below 20%, but t3.micro is already the smallest practical size, so no resize. The real saving is scheduling (Steps 5-6). In a real company, an m5.2xlarge at 12% CPU would move to m5.xlarge and save about $140 per month per server.

## 5. Errors and troubleshooting
| Problem | Cause | Fix |
|---|---|---|
| `unzip: End-of-central-directory signature not found` for awscliv2.zip | The download was incomplete (only a 6 KB file) | AWS CLI was already installed (`aws --version` worked), so I removed the zip: `rm -f /tmp/awscliv2.zip` |
| Wrong git user.name set at first | Typed a different name | `git config --global user.name "jhansi"` again (it overwrites); checked with `git config --global --list` |
| `remote rejected ... refusing to allow a Personal Access Token to create or update workflow ... without workflow scope` on `git push` | The GitHub token had no `workflow` permission, and the repo contains `.github/workflows` | GitHub > Settings > Developer settings > Personal access tokens: ticked `workflow` (and `repo`), then ran `git push -u origin main` again |
| Accidentally deleted the content of ec2_stop.py in VS Code | Editing mistake | `git restore ec2_stop.py`, then `cat ec2_stop.py` to confirm the code was back |
| Lambda page empty after Step 4 | A role is not a function; functions are created in Step 5 | Created the functions in Step 5 and selected the existing role |
| Lambda editor showed "Hello from Lambda!" | Default sample code | Replaced it with the trainer's code |
| Code panel said "Undeployed" | Forgot to click Deploy | Clicked Deploy, then tested |
| Lambda could time out | Default timeout is 3 s; the run took about 4.5 s | Configuration > General configuration > Timeout 30 s |
| Needed a separate Lambda for start | Each function has one job | Created `ec2-start-scheduler` separately |
| EventBridge "Last modified" shows UTC | Console display only | Schedules run in Asia/Kolkata (time zone set at creation) |
| GitHub run warning: "Node.js 20 is deprecated" | Old `configure-aws-credentials@v2` action version | Harmless; can be upgraded later |
| Existing old servers in the account | Created in other projects | Left untouched; they have no AutoManage tag, so automation never affects them |

## 6. Security practices
- Never use the root account or root keys. Separate IAM users: my laptop CLI user vs the GitHub pipeline user.
- The pipeline user and the Lambda role are least privilege: start/stop only on servers tagged AutoManage=True.
- Keys live only in `~/.aws/credentials` and in GitHub secrets. Never in code, notes, screenshots or chat. If a key leaks: IAM > user > Security credentials > Make inactive > Delete.
- Old servers have no AutoManage tag, so they can never be stopped by this automation.
- Read-only audit first; deleting resources needs the owner's approval.

## 7. Results
- The dev server runs 11 h/day instead of 24 h (off 7 PM to 8 AM), about 54% fewer running hours.
- Developers can start/stop servers with one GitHub button; no AWS access is shared.
- Account audit: no unattached volumes, unused Elastic IPs, load balancers or NAT gateways; all disks are gp3.

## 8. Interview talking points
- "I scheduled non-prod EC2 with EventBridge Scheduler and Lambda (stop 7 PM, start 8 AM IST) using a tag-based approach."
- "I built a self-service start/stop pipeline in GitHub Actions with a least-privilege IAM user, so developers never need AWS access."
- "I audited the account for waste and documented rightsizing (CPU < 20%), Graviton and gp3 recommendations."
- Why tags: automation only touches servers tagged AutoManage=True.
- Why two Lambdas: one job each, easier to schedule and debug.
- Why a separate IAM user for GitHub: a leak can only start/stop tagged servers, not control the whole account.

## 9. Resume lines (examples)
- Cut non-production AWS EC2 runtime by about 54% by automating stop/start with EventBridge Scheduler and Lambda (Python/boto3), driven by tags and least-privilege IAM.
- Built a GitHub Actions self-service pipeline for EC2 start/stop using a scoped IAM user, removing the need to share AWS access with developers.
- Audited AWS spend for waste (unattached EBS, idle IPs/load balancers/NAT, gp2 to gp3, Graviton) and documented rightsizing recommendations.

## 10. Clean up (to avoid charges)
Planned in Step 9: disable the EventBridge schedules, stop the dev server, and delete practice resources that are no longer needed.

## Step 9 - Verification and cleanup
The scheduler was verified through CloudTrail (stop at 19:00 IST, start at
08:00 IST, daily). Practice resources were then stopped and the schedules
disabled. See notes/step9-verification-cleanup.md for details.
