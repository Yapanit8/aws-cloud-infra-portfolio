# Project 01: Secure Account Baseline

Before building anything in AWS, I secured my account: passkey MFA on my sign-in, a least-privilege IAM role tested from the AWS CLI, a cost budget with email alerts, and CloudTrail to check who did what.

**Status:** Complete. All tests passed. The test role and policy were deleted on 2026-12-03. MFA and the budget were kept on purpose.

- Plan: [blueprint.md](blueprint.md)
- Full steps, errors and fixes: [implementation-log.md](implementation-log.md)

## What I Built

My account uses AWS Builder ID sign-in, not the classic root user setup. When I sign in, I'm a session of `AccountFullAccessRole`, a role AWS created. I built a test role on top of it:

```text
Builder ID sign-in (passkey MFA)
  > AccountFullAccessRole   (trusted only by account-access.amazonaws.com)
    > ec2-readonly-role     (trusted only by AccountFullAccessRole)
      > ec2:DescribeInstances only
```

| Service | What I used it for |
|---|---|
| AWS Builder ID | Sign-in with two passkeys (Windows Hello and Google Password Manager) plus a recovery email |
| IAM + STS | `ec2-readonly-role` with one allowed action, assumed for temporary credentials |
| AWS Budgets | $5 monthly cost budget, credits excluded. Emails at 80% actual and 100% forecasted |
| CloudTrail Event history | Checking which identity made each call and whether it was denied |
| AWS CLI v2 | Run from my laptop, since CloudShell was blocked on my account |

## Results

| Test | Result |
|---|---|
| T-1 Sign-in asks for a passkey | Pass |
| T-2 Role can list EC2 instances | Pass |
| T-3 Role is denied creating an S3 bucket (implicit deny) | Pass |
| T-4 Budget alerts set up, email verified | Pass (not triggered, since cost is about $0) |
| T-5 CloudTrail shows the denied call and which role made it | Pass |
| T-6 No long-term access keys (`aws iam list-users` is empty) | Pass |

## What I Learned

- **I took the wrong sign-up path without realizing it.** I expected to create a new AWS account and get the same classic setup we used in AWS re/Start: a root user, the same Management Console, then an IAM user for daily work. Instead, I signed up with the default option (email, Google, GitHub, Apple or Amazon), which creates an account owned by an AWS Builder ID, with no root user. The classic setup is under "Continue with advanced features," which I didn't pick. I stayed on Builder ID and built this project around it. The reason is in the [blueprint's Design Change Log](blueprint.md#appendix-a-design-change-log). Lesson: read the sign-up page carefully, even for something as basic as creating an account. (See [aws-signup-options.png](screenshots/aws-signup-options.png))
- My Builder ID is not a user in my account. It's an assumed role, and its MFA is set up on Builder ID, not in IAM.
- `assume-role` only returns credentials. Setting them as environment variables is what switches the CLI to the role.
- CloudTrail records an event in the Region of the endpoint called. IAM is global, so its events were in `us-east-1`, not Sydney.
- An account is only as strong as its weakest MFA method, so I used two passkeys and skipped the authenticator app.
- A budget alert only warns. It doesn't stop spending. That would need Budget actions.
- Credits are a negative line on the bill. If they're included, the budget stays at $0 and never alerts.

## Mistakes I Made

- Put the session ARN in the trust policy instead of the role ARN (`role/managed/AccountFullAccessRole`).
- Cleared the terminal before copying the temporary credentials. The secret key is shown only once.
- Looked for IAM events in Sydney instead of `us-east-1`.
- "Built-in authenticator" in Chrome saved my laptop passkey to Google Password Manager, not my laptop. I re-registered it in Edge to store it in Windows Hello.
- Predicted CloudTrail would show `mfaAuthenticated: "true"`. It showed `false`, because Builder ID doesn't pass MFA status to the account.
- Tried to delete the role before detaching its policy and got `DeleteConflict`.

The full list is in the [implementation log](implementation-log.md#mistakes-and-lessons).

## Security and Cost

**Cost:** $0.00. No credits used. My credits went from $120 to $140, because I earned $20 for setting up a budget.

**Known gaps (accepted for a personal lab):**
- Daily work runs through `AccountFullAccessRole`, which has full access.
- Only CloudTrail Event history (90 days), no trail to S3.
- The account can't see Builder ID MFA, so `aws:MultiFactorAuthPresent` conditions won't work.

## What I'd Do Next

- Send a CloudTrail trail to a locked-down S3 bucket for longer retention.
- Use a separate, less privileged role for daily CLI work through a CLI profile with `role_arn`, instead of using `AccountFullAccessRole` and copying credentials into environment variables.