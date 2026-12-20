# Step 5: Stop and Start Lambda functions

## Goal
Stop and start dev EC2 servers tagged AutoManage=True automatically, so they don't cost money when idle.

## Theory
- Lambda runs code without a server; you pay per run.
- boto3 is the Python AWS library. The code finds instances by tag, then stops or starts them.
- Both functions use role ec2-scheduler-lambda-role (Step 4), so they only touch tagged servers.
- The repo is a copy on my laptop. Lambda runs in AWS, so the file content is copied into each function once.

## What I did
1. Created Lambda `ec2-stop-scheduler` (Mumbai, Python 3.12, existing role ec2-scheduler-lambda-role).
2. Copied the trainer's ec2_stop.py from VS Code into lambda_function.py (no code changes), clicked Deploy.
3. Set timeout 3s -> 30s (Configuration > General configuration).
4. Test event {} -> response StoppedInstances: [i-...]. Verified with aws ec2 describe-instances: state stopped.
5. Created a second Lambda `ec2-start-scheduler` the same way, using ec2_Start.py.
6. Deployed, timeout 30s, test event {} -> StartedInstances: [i-...]. Verified state running.
7. Accidentally deleted ec2_stop.py in VS Code, recovered with `git restore ec2_stop.py`.

## Code logic
- stop: filter tag:AutoManage=True, keep state running, ec2.stop_instances.
- start: filter tag:AutoManage=True, keep state stopped, ec2.start_instances.

## Learned
- Click Deploy before Test.
- Default 3s timeout is too short; 30s works.
- Two single-purpose Lambdas are easier to schedule and debug.

## Next
Step 6: EventBridge Scheduler (IST): stop 7 PM, start 8 AM.
