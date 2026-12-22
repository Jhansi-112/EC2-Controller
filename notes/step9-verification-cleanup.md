# Step 9 - Verify automation and clean up (22 Dec 2026)

## Goal
Prove the EC2 scheduler works without manual help, then stop the practice
resources so no cost is left running.

## 1. Verification (read-only)
- `aws sts get-caller-identity` showed user jhansi-finops-cli.
- CloudTrail lookup-events on instance i-02465faa07f837a20 showed:
  - StopInstances by ec2-stop-scheduler at 19:00 IST on 20 Dec and 21 Dec
  - StartInstances by ec2-start-scheduler at 08:00 IST on 21 Dec and 22 Dec
  - So the EventBridge Scheduler and Lambda automation ran daily on its own.
- Both schedules were ENABLED before cleanup.

## 2. Waste inventory (read-only)
- Lambda: only ec2-stop-scheduler and ec2-start-scheduler.
- EBS: 4 volumes, all in-use, none orphaned. Ours is an 8 GB gp3 volume.
- Elastic IPs: none. Budgets: none.
- Other servers (build-server, github-runner-java, alloy-server) belong to
  other projects and were not touched.

## 3. Cleanup actions (reversible)
- Stopped the instance: `aws ec2 stop-instances` -> stopped.
- Disabled both schedules (ec2-stop-7pm-ist, ec2-start-8am-ist) using
  `aws scheduler update-schedule --state DISABLED`.
- Final check: schedules DISABLED, instance stopped.
- Kept (nearly free): 2 Lambdas, IAM roles/users, GitHub Actions pipeline.
  Can re-enable the schedules any time for a demo.

## Cost impact
- Instance only runs 8:00-19:00 on schedule (about 11 h instead of 24 h
  per day, roughly 54% less compute), and is now fully stopped.
- Only the 8 GB gp3 volume still costs a small amount while stopped.

## Resume lines
- Built an automated EC2 start/stop scheduler (EventBridge Scheduler + Lambda
  + tag-based filtering) that cut non-prod compute hours by about 54%.
- Created a GitHub Actions workflow_dispatch pipeline so developers can start
  or stop tagged servers without direct AWS access, using a least-privilege
  IAM user.
- Audited the account for waste (orphaned EBS, idle IPs, oversized instances)
  with AWS CLI, and verified results through CloudTrail.
