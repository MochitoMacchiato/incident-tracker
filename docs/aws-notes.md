# AWS Account Notes

## What is enabled?
-  **Root user MFA**: authenticator app. Verified with the CLI (AccountMFAEnabled = 1).
- **Billing alert settings**: `cloudWatch billing alerts` and `free tier alerts`. 

## Budget
- $10 monthly cost budget, alert at 80% of actual spend.

## Alarm
- Alarm name, `threshold ($10)`, region (us-east-1) and SNS topic name `billing-alarm`.
- No email address and no ARNs in the file.

## Free Plan
- Quoted from the AWS Free Tier page on [12/3/2026]: The `free tier` for grants a `$200 credit` where `$100` are given as you start, and you earn the remaining by `completing exploration activities`. This grant lasts for up to `6 months` or until credits run out, with no `unexpected charges`.
 
## IAM user and CLI (2026-12-03)
- Daily user: `incident-dev`, in group `incident-devs`, MFA on (authenticator app).
- Home region: `ap-southeast-2` (Sydney). Used for the CLI, ECR and all image URIs.
- Policy: ECR PowerUser (push/pull) plus a custom policy limited to creating and
  deleting two named repos. Chosen for least privilege. No EC2 yet.
- CLI check: `aws sts get-caller-identity` shows `user/incident-dev`, not root.
- Credentials live in `~/.aws/`, outside the repo. No keys or account ID in this file.