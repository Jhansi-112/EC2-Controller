# Step 7: GitHub Actions pipeline (self-service start/stop)

## Goal
Let developers start or stop a dev server from GitHub with a button, without giving them AWS access.

## Theory
- workflow_dispatch = a manual run with an input form.
- The pipeline logs in to AWS using GitHub secrets (encrypted, never in code).
- Least privilege: GitHub uses its own IAM user that can only start/stop servers tagged AutoManage=True. It does not use my admin CLI keys.
- Developers need only repo/Actions access, not AWS credentials.

## Pipeline file (trainer's, unchanged)
`.github/workflows/ec2_control_tag_ip.yml`
- Inputs: action (start/stop), private_ip, tag_key, tag_value.
- Step 1: aws-actions/configure-aws-credentials with secrets AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY, region ap-south-1.
- Step 2: find the instance ID with `aws ec2 describe-instances`, filtered by private IP and tag.
- Step 3: `aws ec2 start-instances` or `aws ec2 stop-instances`.
- Read it with: `cat .github/workflows/ec2_control_tag_ip.yml`

## What I did
1. AWS IAM > Policies > created `github-ec2-start-stop-tagged`:
   DescribeInstances on all; StartInstances/StopInstances only where tag AutoManage=True.
2. IAM > Users > created `github-actions-ec2-controller` (no console access) with that policy.
3. Created an access key for it (use case: Third-party service).
4. GitHub repo > Settings > Secrets and variables > Actions > added AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY.
5. Checked the server and its private IP:
   `aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:AutoManage,Values=True" --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress,State.Name]" --output table`
   Output: i-02465faa07f837a20 | 172.31.1.142 | running
6. Actions > EC2 Start/Stop > Run workflow: action=stop, private_ip=172.31.1.142, tag_key=AutoManage, tag_value=True.
   Run #1: Success (19s). Same describe-instances command: stopped.
7. Ran again with action=start (same other inputs).
   Run #2: Success (19s). Same describe-instances command: running.

## Results
- Run #1 (stop): green tick, server stopped.
- Run #2 (start): green tick, server running.
- Yellow warning "Node.js 20 is deprecated" in the run: harmless, it comes from the old aws-actions/configure-aws-credentials@v2 version.

## Learned
- Separate IAM users per purpose: laptop CLI user vs GitHub pipeline user.
- Never put access keys in code or chat; only in GitHub secrets.
- A stopped server keeps its private IP, so the pipeline can find it to start it again.

## Interview story
"I scheduled non-prod servers with Lambda and EventBridge and built a self-service start/stop pipeline in GitHub Actions with a least-privilege IAM user, so developers never need AWS access."

## Next
Step 8: rightsizing and waste checks.
