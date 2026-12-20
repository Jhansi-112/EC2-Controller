# Step 8: Rightsizing and waste checks (read-only)

## Goal
Audit the AWS account for cost waste without changing anything, and confirm the right size for the dev server.

## Theory (trainer's rules)
- Rightsize when CPU stays under 20% or memory under 30%; target about 50-60% utilisation.
- Waste hides in: oversized instances, unattached EBS volumes, unused Elastic IPs, idle load balancers, NAT gateways, gp2 disks.
- Measure first, ask the app team about downtime, then resize in a maintenance window.

## Commands and results (region ap-south-1)
1. Servers and sizes:
   `aws ec2 describe-instances --region ap-south-1 --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name,Tags[?Key=='Name']|[0].Value]" --output table`
   Result: all t3.micro; finops-dev-test running.
2. Unattached volumes:
   `aws ec2 describe-volumes --region ap-south-1 --filters Name=status,Values=available --query "Volumes[].[VolumeId,Size,VolumeType,CreateTime]" --output table`
   Result: none.
3. Disk types:
   `aws ec2 describe-volumes --region ap-south-1 --query "Volumes[].[VolumeId,Size,VolumeType,State]" --output table`
   Result: all gp3, all in use.
4. Unused Elastic IPs:
   `aws ec2 describe-addresses --region ap-south-1 --query "Addresses[?AssociationId==null].[PublicIp,AllocationId]" --output table`
   Result: none.
5. Load balancers and NAT gateways:
   `aws elbv2 describe-load-balancers --region ap-south-1 --query "LoadBalancers[].[LoadBalancerName,Type,State.Code]" --output table`
   `aws ec2 describe-nat-gateways --region ap-south-1 --filter Name=state,Values=available --query "NatGateways[].[NatGatewayId,VpcId]" --output table`
   Result: none.
6. CPU of finops-dev-test (24h, hourly average):
   `aws cloudwatch get-metric-statistics --region ap-south-1 --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-02465faa07f837a20 --start-time $(date -u -d '24 hours ago' +%FT%TZ) --end-time $(date -u +%FT%TZ) --period 3600 --statistics Average --query "Datapoints[].[Timestamp,Average]" --output table`
   Result: 0.17% to 0.67%.

## Findings
- No unattached disks, Elastic IPs, load balancers or NAT gateways. All disks gp3.
- finops-dev-test CPU under 1%; t3.micro is already the smallest practical size, so no resize needed.
- Main saving = scheduling: off 13 h/day (7 PM to 8 AM), about 54% fewer running hours (EventBridge + Lambda, Steps 5-6).
- Other servers in the account have no AutoManage tag, so automation never touches them.

## Recommendations
1. Keep non-prod servers on the 7 PM stop / 8 AM start schedule.
2. Move larger Intel/AMD servers to Graviton (20-40% cheaper); use gp3 for all disks.
3. Tag every new dev server (Name, Env, Owner, AutoManage).
4. Add budgets and Cost Anomaly Detection alerts.

## Learned
- Rightsizing starts with measuring. Read-only audits are safe; deleting needs the owner's approval.

## Next
Step 9: cleanup and resume lines.
