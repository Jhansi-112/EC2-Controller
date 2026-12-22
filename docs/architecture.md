# Architecture: FinOps EC2 Scheduler

Back to the [main README](../README.md).

![Architecture flow](images/architecture-flow.png)

## Components

| Component | Name | Role in the flow |
|---|---|---|
| EventBridge Scheduler | `ec2-stop-7pm-ist` (`0 19 * * ? *`), `ec2-start-8am-ist` (`0 8 * * ? *`), time zone `Asia/Kolkata` | Triggers the Lambdas on a daily schedule |
| Lambda | `ec2-stop-scheduler`, `ec2-start-scheduler` (Python 3.12, boto3, 128 MB, timeout 30 s) | Finds instances tagged `AutoManage=True` and stops (state `running`) or starts (state `stopped`) them |
| IAM role | `ec2-scheduler-lambda-role` = `AWSLambdaBasicExecutionRole` + inline `ec2-start-stop-tagged` | Lets Lambda write logs and start/stop **only** tagged instances |
| EventBridge execution roles | created automatically per schedule | Allow each schedule to invoke only its own Lambda |
| EC2 | `finops-dev-test` (`i-02465faa07f837a20`), t3.micro, gp3 8 GB, private IP `172.31.1.142` | The workload being scheduled. Tags: `Name`, `Env=dev`, `Owner=jhansi`, `AutoManage=True` |
| GitHub Actions | workflow `EC2 Start/Stop` (`workflow_dispatch`) | Self-service start/stop for developers |
| IAM user | `github-actions-ec2-controller` + policy `github-ec2-start-stop-tagged` | Credentials used by the pipeline (stored as repo secrets); same tag-conditioned permissions |
| IAM user | `jhansi-finops-cli` | My own admin login for the AWS CLI on my laptop only |
| CloudTrail / CloudWatch | default event history, Lambda log groups, EC2 CPU metric | Audit (who stopped/started) and observability |

## Flow 1: automatic schedule

1. At **19:00 IST** EventBridge Scheduler invokes `ec2-stop-scheduler` with payload `{}`.
2. Lambda assumes `ec2-scheduler-lambda-role`.
3. `describe_instances` with filter `tag:AutoManage=True` returns candidate servers; those in state `running` are collected.
4. `stop_instances` is called. IAM allows it only because the tag condition matches.
5. At **08:00 IST** the same happens with `ec2-start-scheduler` for servers in state `stopped`.
6. CloudTrail records `StopInstances` / `StartInstances` with the Lambda as the actor.

## Flow 2: self-service pipeline

1. A developer opens **GitHub > Actions > EC2 Start/Stop > Run workflow** and fills `action`, `private_ip`, `tag_key`, `tag_value`.
2. The job logs in to AWS with the repository secrets of `github-actions-ec2-controller`.
3. It finds the instance ID where **private IP and tag both match** (otherwise it fails with "No instance found").
4. It runs `aws ec2 start-instances` or `stop-instances`.
5. The developer never sees or receives AWS credentials.

## Security model

* **Opt-in by tag:** no tag, no automation. Three older servers in the account have no tag and are never touched.
* **Least privilege twice:** both the Lambda role and the GitHub user are limited to `Start/Stop` on tagged instances plus `DescribeInstances`.
* **Blast radius:** a leaked GitHub key can only start/stop tagged dev servers. Admin keys exist only in `~/.aws/credentials` on the laptop.
* **Audit:** CloudTrail distinguishes `ec2-start-scheduler`, `ec2-stop-scheduler`, `github-actions-ec2-controller` and `jhansi-finops-cli`.
* **Secrets handling:** keys only in GitHub encrypted secrets and the local AWS config; never in code, notes or screenshots.

## Key numbers

| Metric | Value |
|---|---|
| Running hours before | 24 h/day |
| Running hours after | 11 h/day (08:00 to 19:00 IST) |
| Saving | 13 / 24 = about 54% |
| Lambda test duration | about 4.4 s (hence timeout 30 s) |
| Pipeline run time | #1 stop 22 s, #2 start 19 s |
| Dev server CPU | 0.17% to 0.67% (already smallest practical size) |

## Alternatives considered

| Option | Why not (for now) |
|---|---|
| EC2 Instance Scheduler solution from AWS | More moving parts than needed for one tag and two schedules; good to adopt at scale |
| One Lambda with a payload `{ "action": "stop" }` | Possible, but two functions are simpler to test and read |
| Auto Scaling schedules | Needs an Auto Scaling group; not suitable for a single standalone dev server |
| Sharing AWS access with developers | Violates least privilege; the pipeline gives the same capability safely |
| Savings Plans / Reserved Instances | Right for always-on production; scheduling is the cheapest first win for non-prod |
