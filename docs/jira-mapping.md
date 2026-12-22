# Jira mapping

Back to the [main README](../README.md).

**Epic:** `FinOps - AWS Cloud Cost Optimization`
**Summary:** Reduce AWS cost by scheduling non-prod EC2 and rightsizing
**Description:** Automate stop/start of dev EC2 using Lambda and EventBridge, add a GitHub Actions pipeline for self-service start/stop, and document rightsizing, Graviton and gp3 savings.

Board columns used for every task: **To Do > In Progress > In Review > Done**, with a short comment on each move and the commit link added at In Review.

| Task | Notes file | Subtasks | Acceptance criteria |
|---|---|---|---|
| **Step 1** - Set up tools and own repo for EC2 scheduler project | `notes/step1-setup.md` | Install git, curl, unzip, Python; verify AWS CLI; configure git name and email; clone trainer repo; create private GitHub repo and push; write and push Step 1 notes | `aws --version` works; repo visible on GitHub with `.github`, `ec2_Start.py`, `ec2_stop.py`, notes committed |
| **Step 2** - Create IAM user and connect AWS CLI | `notes/step2-aws-cli-setup.md` | Create IAM user and attach policy; create access key and store it safely; run `aws configure`; verify with `aws sts get-caller-identity`; list existing EC2 instances; write and push notes | `get-caller-identity` shows the IAM user; existing instances reviewed; no keys in GitHub; notes pushed |
| **Step 3** - Launch tagged t3.micro dev server for scheduler | `notes/step3-launch-tagged-ec2.md` | Review existing instances (do not touch); find latest Amazon Linux AMI; launch t3.micro with gp3 and tags; verify with CLI and console; write and push notes | One running t3.micro tagged `AutoManage=True`; volume gp3; old servers unchanged; notes pushed |
| **Step 4** - Create IAM role for EC2 scheduler Lambdas | `notes/step4-iam-role-lambda.md` | Create role with Lambda as trusted service; attach `AWSLambdaBasicExecutionRole`; add inline policy `ec2-start-stop-tagged`; verify 2 policies; write and push notes | Role exists with both policies; start/stop restricted by `AutoManage` tag; notes pushed |
| **Step 5** - Create stop and start Lambda functions | `notes/step5-stop-start-lambdas.md` | Read trainer code; create stop Lambda, paste code, Deploy, timeout 30 s; test stop and verify server stopped (CLI); create start Lambda, deploy, timeout 30 s; test start and verify server running (CLI); write and push notes | Both tests succeed; server stops and starts; old servers untouched; notes pushed |
| **Step 6** - Schedule EC2 stop (7 PM) and start (8 AM) with EventBridge Scheduler | `notes/step6-eventbridge-schedules.md` | Create stop schedule (7 PM IST); create start schedule (8 AM IST); verify both Enabled with correct targets and time zone; write and push notes | Both schedules enabled; cron `0 19 * * ? *` / `0 8 * * ? *`; time zone Asia/Kolkata; notes pushed |
| **Step 7** - Self-service EC2 start/stop with GitHub Actions | `notes/step7-github-actions-pipeline.md` | Read workflow file; create IAM policy `github-ec2-start-stop-tagged`; create IAM user `github-actions-ec2-controller` and key; add AWS secrets in GitHub; get private IP with `describe-instances`; run pipeline `action=stop`, verify `stopped`; run `action=start`, verify `running`; write and push notes | Both runs green; server stops and starts; no keys in code; notes pushed |
| **Step 8** - Rightsizing and cloud waste audit | `notes/step8-rightsizing-waste-check.md` | List instances and sizes; check volumes and disk types; check Elastic IPs, load balancers, NAT gateways; check CPU of `finops-dev-test`; write findings and recommendations; push notes | All checks run; findings documented; nothing deleted; notes pushed |
| **Step 9** - Verify scheduler automation and clean up practice resources | `notes/step9-verification-cleanup.md` | Verify 7 PM stop and 8 AM start with CloudTrail; audit account for waste (Lambdas, EBS, Elastic IPs, budgets); stop the practice instance; disable the EventBridge schedules; write notes, update README, push | CloudTrail shows daily `StopInstances` at 19:00 IST and `StartInstances` at 08:00 IST by the scheduler roles; no orphaned volumes or Elastic IPs; instance stopped and both schedules DISABLED; notes and README pushed |

## Example board comments

* **To Do:** "Task created, nothing started."
* **In Progress:** "Created both Lambdas, deployed trainer code, set timeout 30s."
* **In Review:** "Tests succeeded and verified via CLI. Notes pushed. Commit link: (link)."
* **Done:** "Acceptance criteria met. Step 5 complete."

## Where to add screenshots in Jira

Attach the matching images from `docs/images/` to each task (for example `step06-3-both-schedules-enabled.png` on Step 6, `step09-1-cloudtrail-proof-1.png` on Step 9). Reviewers then see the evidence next to the acceptance criteria.
