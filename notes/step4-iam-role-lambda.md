# Step 4: IAM role for the Lambda functions

## Goal
Give the stop/start Lambdas only the permissions they need, so they can act only on servers tagged AutoManage=True.

## Why
A Lambda has no permissions by default. Without a role it cannot see or stop EC2. Least privilege means a bug or mistake cannot touch other servers (my 3 old servers have no AutoManage tag).

## What I did (AWS console)
1. IAM > Roles > Create role > Trusted entity: AWS service > Use case: Lambda.
2. Attached AWS managed policy AWSLambdaBasicExecutionRole (lets Lambda write logs to CloudWatch).
3. Named the role `ec2-scheduler-lambda-role` and created it.
4. Added an inline policy `ec2-start-stop-tagged`:
   - ec2:DescribeInstances on all resources (list calls cannot be filtered by tag).
   - ec2:StartInstances and ec2:StopInstances only when the resource tag AutoManage equals True.
5. Verified the Permissions tab shows 2 policies.

## Policy used
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "ListInstances", "Effect": "Allow", "Action": "ec2:DescribeInstances", "Resource": "*" },
    { "Sid": "StartStopOnlyTaggedInstances", "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"], "Resource": "*",
      "Condition": { "StringEquals": { "aws:ResourceTag/AutoManage": "True" } } }
  ]
}

## Learned
- Role = permissions given to an AWS service. Trust relationship = who may use the role (Lambda).
- Tag-based conditions make automation safe.

## Next
Step 5: create the stop Lambda from the trainer's ec2_stop.py and test it.
