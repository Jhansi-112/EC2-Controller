# Step 2: Connect AWS CLI (IAM user + aws configure)

## Goal
Let my WSL terminal talk to my AWS account safely, without using the root account.

## What I did
1. Signed in to the AWS console, set region to Asia Pacific (Mumbai) ap-south-1.
2. IAM > Users > Create user: `jhansi-finops-cli` (no console access).
3. Attached policy AdministratorAccess directly (fine for a practice account; in a real company use least privilege).
4. Security credentials > Create access key > use case "Command Line Interface (CLI)". Saved the CSV safely (secret key is shown only once).
5. Ran `aws configure` and entered: access key, secret key, region `ap-south-1`, output `json`.
   - Keys are stored in ~/.aws/credentials, outside the git repo, so they are never pushed.
6. Verified identity: `aws sts get-caller-identity` returned arn ...:user/jhansi-finops-cli.
7. Listed existing servers:
   `aws ec2 describe-instances --region ap-south-1 --query "Reservations[].Instances[].InstanceId"`
   Found 3 old stopped t3.micro instances (build-server, github-runner-java, alloy-server) with no AutoManage tag. Left them untouched.

## Learned
- Never use root access keys; use an IAM user.
- Never commit or share access keys. If leaked: IAM > user > Security credentials > Make inactive > Delete.
- Always set the region explicitly (ap-south-1) so resources are not created in the wrong place.

## Next
Step 3: launch a tagged t3.micro (AutoManage=True) with gp3 disk.
