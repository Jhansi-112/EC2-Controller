# Step 1: Tools and own repo setup

## Goal
Get my laptop (WSL Ubuntu) ready for the FinOps EC2 scheduler project and keep my own copy of the trainer's repo.

## What I did
1. Installed tools: `sudo apt update && sudo apt install -y git unzip curl python3 python3-pip`
   - git = version control, curl/unzip = download and extract, python3 = Lambda scripts are Python.
2. Checked AWS CLI: `aws --version` gave aws-cli/2.43.2 (already installed; the zip download was incomplete, so I deleted it with `rm -f /tmp/awscliv2.zip`).
3. Set git identity:
   - `git config --global user.name "jhansi"`
   - `git config --global user.email "jhansibukke112@gmail.com"`
   - Verified with `git config --global --list`.
4. Cloned trainer repo: `git clone https://github.com/ankit20000/EC2_Controller.git`
   - Contains ec2_stop.py, ec2_Start.py (Lambda scripts) and .github/workflows (GitHub Actions pipeline).
5. Created my own private GitHub repo Jhansi-112/EC2-Controller (no README).
6. Re-pointed remotes:
   - `git remote rename origin upstream` (trainer's repo kept as upstream)
   - `git remote add origin https://github.com/Jhansi-112/EC2-Controller.git`
   - `git branch -M main`
7. First push failed: token had no `workflow` scope. Fixed by adding `workflow` to the Personal Access Token, then `git push -u origin main` worked.

## Learned
- A token needs `workflow` scope to push files under .github/workflows.
- `upstream` = trainer's repo, `origin` = my repo.

## Next
Step 2: IAM user + `aws configure`.
