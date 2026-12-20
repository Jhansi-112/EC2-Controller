# Step 5: Stop and Start Lambda functions

## Goal
Stop and start dev EC2 servers tagged AutoManage=True automatically, so they don't cost money when idle.

## Theory
- Lambda runs code without a server; you pay per run.
- boto3 is the Python AWS library. The code finds instances by tag, then stops or starts them.
- Both functions use role ec2-scheduler-lambda-role (Step 4), so they only touch tagged servers.
- The repo is a copy on my laptop. Lambda runs in AWS, so the file content is copied into each function once.

## Commands used (with meaning)
- `cd ~/projects/EC2_Controller` : go to my repo folder.
- `cat ec2_stop.py` / `cat ec2_Start.py` : print the trainer's code in the terminal to read it.
- `git status` : show which files changed.
- `git restore ec2_stop.py` : bring back the file after I deleted its content by mistake.
- `aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:AutoManage,Values=True" --query "Reservations[].Instances[].[InstanceId,State.Name]" --output table` : list tagged servers and their state (stopped/pending/running).
- `git add`, `git commit -m`, `git push` : save my notes and upload them to GitHub.

## What I did (console steps)
1. Read the stop code with `cat ec2_stop.py` (region ap-south-1, filter tag AutoManage=True, state running, ec2.stop_instances).
2. Lambda > Create function: `ec2-stop-scheduler`, Python 3.12, Mumbai, existing role ec2-scheduler-lambda-role.
3. Copied the code of ec2_stop.py from VS Code into lambda_function.py (no changes), clicked Deploy.
4. Configuration > General configuration > Timeout 3s -> 30s.
5. Test tab, event {} -> response StoppedInstances: [i-...]. Verified with describe-instances: state stopped.
6. Read the start code with `cat ec2_Start.py` (same logic, state stopped, ec2.start_instances).
7. Created a separate Lambda `ec2-start-scheduler` the same way, deployed, timeout 30s.
8. Test event {} -> StartedInstances: [i-...]. Verified with describe-instances: state running.
9. Accidentally deleted ec2_stop.py content in VS Code and recovered it with `git restore ec2_stop.py`.

## Learned
- Click Deploy before Test.
- Default 3s timeout is too short; 30s works.
- Two single-purpose Lambdas are easier to schedule and debug.
- git restore brings back a file to the last committed version.

## Next
Step 6: EventBridge Scheduler (IST): stop 7 PM, start 8 AM.
