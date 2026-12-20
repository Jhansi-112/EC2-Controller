# Step 3: Launch a tagged practice EC2 server

## Goal
Create a small dev server that the stop/start automation can find using the tag AutoManage=True.

## What I did
1. Reviewed existing servers first (3 old stopped t3.micro, no AutoManage tag) and left them untouched.
2. Found the latest Amazon Linux 2023 image:
   `AMI=$(aws ssm get-parameter --region ap-south-1 --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query Parameter.Value --output text)`
3. Launched the instance:
   `aws ec2 run-instances --region ap-south-1 --image-id $AMI --instance-type t3.micro --count 1 --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=8,VolumeType=gp3}' --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=finops-dev-test},{Key=AutoManage,Value=True},{Key=Env,Value=dev},{Key=Owner,Value=jhansi}]' --query "Instances[0].InstanceId" --output text`
4. Verified with describe-instances filtered by tag AutoManage=True: 1 instance, t3.micro, running.
5. Verified tags in the console (EC2 > Instance > Tags tab).

## Why these choices (FinOps)
- t3.micro: T family is for dev/test, burstable and cheap.
- gp3 disk: faster and cheaper than gp2.
- Tags (Name, Env, Owner, AutoManage): needed for cost tracking and so automation only touches the right servers.
- AutoManage=True: capital T, the Lambda filter is case-sensitive.
- Region ap-south-1 (Mumbai), same as the trainer's scripts.

## Result
Instance finops-dev-test is running with tags Name, Env=dev, Owner=jhansi, AutoManage=True.

## Next
Step 4: IAM role for the Lambda functions (describe, start, stop EC2).
