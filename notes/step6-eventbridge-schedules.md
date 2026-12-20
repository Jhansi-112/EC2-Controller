# Step 6: EventBridge Scheduler (automatic stop/start, IST)

## Goal
Run the stop and start Lambdas automatically so dev servers are off at night: stop 7 PM, start 8 AM (IST).

## Theory
- EventBridge Scheduler is a managed alarm clock; it invokes a target (here Lambda) on a schedule.
- Cron format: minute hour day-of-month month day-of-week year. `0 19 * * ? *` = 7:00 PM daily.
- Time zone must be set to Asia/Kolkata, otherwise the schedule runs in UTC.
- Savings: a dev server runs 11 h/day instead of 24 h, plus weekends if extended = roughly 50-65% less compute cost for that server.

## What I did (AWS console, Mumbai)
1. EventBridge Scheduler > Create schedule `ec2-stop-7pm-ist` (group default).
   - Recurring, cron-based, expression `0 19 * * ? *`, flexible time window Off, time zone Asia/Kolkata.
   - Target: AWS Lambda Invoke > ec2-stop-scheduler, payload {}.
   - State Enabled, action after completion NONE, default retry, new execution role created for the schedule.
2. Created `ec2-start-8am-ist` the same way:
   - Cron `0 8 * * ? *`, time zone Asia/Kolkata, target ec2-start-scheduler.
3. Verified in Schedules list: both Enabled, targets LAMBDA_Invoke.

## Learned
- Always set the time zone; the console shows Last modified in UTC.
- Each schedule gets an IAM role that lets only it invoke its Lambda.
- Two schedules, two small Lambdas = simple and easy to explain in interviews.

## Next
Step 7: GitHub Actions pipeline so developers can start/stop servers without AWS access.
