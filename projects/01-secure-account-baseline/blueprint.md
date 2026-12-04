# Project Blueprint: Project 01 - Secure Account Baseline
 
## Document Info
 
| Field | Value |
|---|---|
| Project number and name | Project 01 - Secure Account Baseline |
| Status | Complete |
| Blueprint version | v1.0 |
| Start date / Target completion | 2026-11-24 / 2026-11-30 (actual 2026-12-03) |
| AWS Region | ap-southeast-2 (assigned by AWS) |
| Builds on | None |
| Related CCP exam domains | Security and Compliance; Billing, Pricing, and Support |
| GitHub folder | projects/01-secure-account-baseline/ |
 
---
 
## 1. Project Overview

**Summary:** This project sets up a newly created AWS account properly before any workloads are built in it. It protects the account from unauthorized access, keeps a record of who did what, and puts cost controls in place from day one so there are no surprise bills.

**Real-world use case:** When a company or team opens a new AWS account, a cloud engineer secures it and sets up cost alerts before anyone deploys applications. Doing this first is much easier than fixing an insecure or overspending account later.

**New skills this project introduces:**
- Protecting the owner identity (Builder ID) with MFA
- Applying least-privilege permissions
- Turning on account activity logging to track who did what
- Setting up budgets and cost alerts to catch spending early
- Testing security controls by confirming that blocked actions are actually blocked
 
---
 
## 2. Problem Statement

A newly created AWS account is owned by a single sign-in identity that has full administrator access to everything in it. On the classic setup this is the root user; on my account it is my AWS Builder ID. If that one login is only protected by a password, it is the weakest point of the whole account. By default, code and tools running inside the account can also reach every resource in it, so nothing limits what a script or app is allowed to do. Costs are visible in a dashboard with a month-end forecast, but nothing alerts me at limits I choose unless I set it up.

If the account is left this way, anyone who gets the owner's password can take full control: delete resources, lock me out, or launch expensive services that drain my credits. Once the account moves to a paid plan, those charges go straight to my card. Even without an attacker, a forgotten resource or an over-permissioned script can quietly use up credits or cause damage.

This affects almost all AWS users, whether a big company, a small team, or a developer using a personal account.

---
 
## 3. Project Objectives

**System objectives**
1. The owner identity (Builder ID) has MFA enabled.
2. A limited IAM identity (role or user) used for CLI or scripts can perform only its specific task, and any other action is denied.
3. An email alert is sent when monthly cost before credits nears or goes over my budget.
4. Account activity (who did what, and when) is recorded and can be reviewed.

**Learning objectives**
1. Understand how the Builder ID account model differs from the classic root user and IAM user model, and why the owner identity must be protected.
2. Determine whether a budget alert stops spending or only warns when the threshold is reached.
3. Understand why least privilege matters and what can go wrong without it.
4. Learn how to read the account's activity history and use it to investigate changes.

---
 
## 4. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | The system must require MFA when signing in with the owner identity (Builder ID). | Must |
| FR-2 | The system must allow the limited IAM identity to list EC2 instances (read-only). | Must |
| FR-3 | The system must deny the limited IAM identity any action outside its task, such as creating an S3 bucket. | Must |
| FR-4 | The system must email the owner when the cost before credits reaches 80% of a $5 monthly budget, or when the forecasted cost before credits goes over $5. | Must |
| FR-5 | The system must record management events (who, what, when) and keep them reviewable for at least 90 days. | Must |
 
---
## 5. Non-Functional Requirements

| ID | Category | Requirement | How it will be measured |
|---|---|---|---|
| NFR-1 | Cost | Net project cost stays at $0, and credit usage stays under $1. | Free Tier page credit balance at start ($120.00) vs end |
| NFR-2 | Security | No long-term access keys are created for the limited IAM identity. It uses temporary credentials only. | IAM console shows no access keys |

---

## 6. Project Scope and Limitations

**In scope**
- MFA on the owner identity (Builder ID)
- One limited IAM role with a least-privilege policy, tested with allowed and denied actions
- One monthly cost budget with an email alert (credits excluded)
- Reviewing activity in CloudTrail Event history

**Out of scope (and why)**
- CloudTrail trail to S3 (longer log retention): adds a bucket and storage cost; 90 days of Event history is enough here
- GuardDuty, Security Hub, IAM Identity Center, Organizations: not available on the Builder ID free plan account
- Budget actions (automatically stopping resources): not needed for an account with no workloads yet

**Assumptions**
- Single Region (ap-southeast-2), all setup done manually in the console and CloudShell
- Account stays on the Free plan for the whole project

**Known limitations**
- The owner identity is also the daily admin identity. On a classic account, daily work would use a separate, less privileged admin.
- The budget alert email probably won't fire during the project because almost nothing is spent. Only its configuration can be verified.
- Event history keeps only 90 days of management events.

---

## 7. Proposed AWS Services and Their Responsibilities

| AWS Service / Component | Responsibility in this project | Why this choice (alternative considered) | Cost note |
|---|---|---|---|
| AWS Builder ID MFA | Protects the owner sign-in | Only owner identity on this account / root MFA on classic accounts | Free |
| IAM role + customer managed policy | Limited identity allowed only to list EC2 instances | Role gives temporary credentials / IAM user with access keys (long-term keys, riskier) | Free |
| AWS CloudShell | Where the role is assumed and the CLI tests are run | Already signed in, no local keys needed / local AWS CLI with access keys | Free |
| AWS Budgets | Emails the owner when cost before credits nears $5 | Built-in alerting on actual and forecasted cost / checking the Billing page manually | Free for budgets without actions |
| AWS CloudTrail Event history | Records who did what, and when | On by default, no setup / a trail to S3 (longer retention, small cost) | Free |

---

## 8. System Workflow and Communication Flow

N/A for network traffic: this project creates no VPC, instances, or open ports.

**Access flow**
1. Owner signs in to the console with Builder ID, password, and MFA.
2. Owner opens CloudShell and assumes the limited IAM role (temporary credentials).
3. As the role, `ec2:DescribeInstances` is allowed by the policy.
4. As the role, any other action (for example `s3:CreateBucket`) is denied because nothing allows it (implicit deny).
5. CloudTrail Event history records the role creation, the AssumeRole call, and the denied call.
6. AWS Budgets checks cost (credits excluded) and emails the owner if a threshold is reached.

**Admin / management access**
- Console with Builder ID + MFA, and CloudShell for CLI.
- Why: no access keys stored on my laptop or anywhere else.

---

## 9. Security Requirements

### 9.1 Identity and Access (IAM)
- [x] MFA enabled on the owner identity (Builder ID). If Builder ID signs in through Google or GitHub, that login has MFA too. (No root user on this account.)
- [x] Created: one IAM role and one customer managed policy for the limited identity.
- [x] Temporary credentials through role assumption, no stored access keys.
- [x] Least privilege: the policy allows only `ec2:DescribeInstances`. Resource is `*` because Describe actions don't support resource-level permissions. The role's trust policy allows only my own account to assume it.

### 9.2 Network Security
N/A: no network resources in this project.

### 9.3 Data Protection and Encryption
N/A: no data is stored.

### 9.4 Secrets Management
- [x] No access keys created. Account ID, ARNs, and email are redacted in every screenshot and in GitHub.
- [x] `.gitignore` covers credential files and `.env`.

### 9.5 Logging and Monitoring
- [x] CloudTrail Event history reviewed: Yes (default, 90 days)
- [x] Alerts: AWS Budgets email alert

### 9.6 Known Security Gaps
- Owner identity is also used daily. Production fix: a separate admin identity with MFA for daily work, owner kept for break-glass only.
- No trail to S3, so logs older than 90 days are lost. Production fix: an organization trail to a locked-down S3 bucket.

---

## 10. Cost Constraints and Considerations

### 10.1 Budget
| Field | Value |
|---|---|
| Account plan | Free plan |
| Credits remaining at project start | $120.00 (2026-11-29) |
| Maximum spend allowed for this project | $0 net, under $1 of credits |
| AWS Budgets alert configured | Yes: $5 monthly, alerts at 80% actual and 100% forecasted, credits excluded |

### 10.2 Cost Breakdown
All services in this project are free (IAM, CloudShell, Budgets without actions, CloudTrail Event history). Estimated cost: $0.

**Hidden-charge risk:** accidentally creating a resource during testing (for example, if the S3 deny test succeeds and a bucket is created). Check after testing.

### 10.3 Cleanup Plan
| Order | Resource to delete | Verified deleted (date) |
|---|---|---|
| 1 | Any resource accidentally created during testing | None created (T-3 was denied) |
| 2 | Limited IAM role (detach the policy first) | 2026-12-03 |
| 3 | Customer managed policy | 2026-12-03 |

**Kept on purpose:** Builder ID MFA and the budget. They are the account baseline that later projects rely on.

- [x] Final credit balance recorded: $140.00 remaining, $0.00 used (started at $120.00; earned $20 for setting up a budget)

---

## 11. Proposed Architecture Diagram

Not needed before the build (no network in this project; Section 8 covers the flow). A simple flow diagram will be drawn after the build for the README.

| Field | Value |
|---|---|
| Diagram tool | [fill in after build] |
| Diagram version | [fill in after build] |
| Source file | [fill in after build] |

---

## 12. Implementation Milestones

| # | Milestone | Deliverable / evidence | Done when | Status |
|---|---|---|---|---|
| M1 | MFA on Builder ID | [t1-registered-devices.png](screenshots/t1-registered-devices.png), [t1-mfa-prompt.png](screenshots/t1-mfa-prompt.png) | Sign-in asks for a passkey | Done |
| M2 | Limited IAM role and policy | [t2-get-caller-identity-ec2-readonly-role.png](screenshots/t2-get-caller-identity-ec2-readonly-role.png) | Role can be assumed from the local AWS CLI | Done |
| M3 | Allow and deny tests | [t2-describe-instances-allowed.png](screenshots/t2-describe-instances-allowed.png), [t3-create-bucket-denied.png](screenshots/t3-create-bucket-denied.png) | T-2 and T-3 pass | Done |
| M4 | Budget with email alert | [t4-budget-details.png](screenshots/t4-budget-details.png), [t4-budget-alerts.png](screenshots/t4-budget-alerts.png) | Budget shows thresholds, email, credits excluded | Done |
| M5 | Activity review | [t5-iam-events-us-east-1.png](screenshots/t5-iam-events-us-east-1.png), [t5-assumerole-sydney.png](screenshots/t5-assumerole-sydney.png), [t5-createbucket-accessdenied.png](screenshots/t5-createbucket-accessdenied.png) | Events from M2 and M3 are visible (IAM events in us-east-1) | Done |

---

## 13. Testing and Acceptance Criteria

| Test ID | Requirement | What is tested | Method | Expected result | Actual result | Pass / Fail |
|---|---|---|---|---|---|---|
| T-1 | FR-1 | MFA on owner sign-in | Sign out, sign back in with Builder ID | MFA code is required | Windows Hello asked for my passkey PIN ("Passkey for signin.aws") in an incognito sign-in | Pass |
| T-2 | FR-2 | Allowed action | As the role, run `aws ec2 describe-instances` | Succeeds (empty list is fine) | Succeeded, returned an empty list | Pass |
| T-3 | FR-3 | Denied action (negative test) | As the role, try `aws s3api create-bucket` | AccessDenied, no bucket created | `aws s3 mb` returned AccessDenied (implicit deny), no bucket created | Pass |
| T-4 | FR-4 | Budget alert setup | Open budget details | $5 budget, 80% actual and 100% forecasted alerts, my email, credits excluded | All settings match; email verified. Real alert didn't fire (cost before credits ~$0) | Pass |
| T-5 | FR-5 | Activity recorded | Filter Event history for CreateRole, AssumeRole, CreateBucket | Each shows who, what, when; CreateBucket shows AccessDenied | All found. IAM events in us-east-1, CreateBucket in ap-southeast-2 with AccessDenied | Pass |
| T-6 | NFR-2 | No long-term keys | Check the IAM console for access keys | None exist | `aws iam list-users` returned no users, so no long-term keys can exist | Pass |

**Acceptance criteria**
- [x] T-1 to T-6 pass
- [x] Security gaps in 9.6 are documented
- [x] Credit usage stays under $1
- [x] Cleanup done and verified
- [x] Design Change Log is up to date

---

## 14. Risks and Potential Failure Points

| Risk | Type | Likelihood | Impact | Mitigation or accepted? | Detection |
|---|---|---|---|---|---|
| Losing the MFA device locks me out of the account | Operational | L | H | Two passkeys stored in different places (Windows Hello and Google Password Manager) plus a recovery email | Can't sign in |
| Policy too broad (for example `ec2:*`) | Security | M | M | Review the policy JSON before attaching; T-3 negative test | T-3 succeeds when it shouldn't |
| Budget alert never fires | Cost | M | L | Credits excluded; verify settings in T-4 | Cost before credits goes over $4 but no email arrives |
| Account ID or email leaks in screenshots | Security | M | M | Redact before committing | Review every screenshot before push |

---

## 15. Future Improvements
Skipped for Project 01 (lite approach).

---

## Appendix A: Design Change Log

| Date | Section affected | Planned | Actual | Reason for change | Impact | Diagram updated? |
|---|---|---|---|---|---|---|
| 2026-11-27 | Document Info, 1-3, 6 | Classic setup with root user and IAM admin user | Builder ID account, no root user | Waited on Support about keeping credits if I activated the classic setup. No reply, and the docs showed activation wouldn't give root on this account anyway. Stayed on Builder ID. | Scope changed to fit what Builder ID supports | No |
| 2026-11-30 | 7, 8, 6 | CloudShell for CLI tests | AWS CLI v2 on my laptop | CloudShell was blocked ("account verification in progress") | Used `aws login` with Builder ID; no access keys stored | No |
| 2026-11-30 | 9.1 | Trust policy allows my own account | Trust policy allows only the `AccountFullAccessRole` role ARN | Least privilege. Trusting the whole account lets any identity with sts:AssumeRole use the role | Narrower trust | No |
| 2026-12-01 | 13 (T-3) | `aws s3api create-bucket` | `aws s3 mb` | Simpler command; both call CreateBucket, so the test is the same | None | No |
| 2026-12-03 | 9.1, 13 (T-1) | Authenticator app + passkey backup; T-1 expects an MFA code | Two passkeys (Windows Hello + Google Password Manager) + recovery email, no app | An account is only as strong as its weakest registered method. An app code can be phished; passkeys can't | T-1 asks for a passkey, not a code | No |
| 2026-12-03 | 13 (T-1) | Prove MFA with CloudTrail `mfaAuthenticated: "true"` | Builder ID screenshots (Windows Hello prompt, registered devices) | Builder ID MFA happens outside the account, so CloudTrail doesn't record it | CloudTrail can't prove FR-1 | No |
| 2026-12-03 | 3, 4 (FR-4), 7 | "credit usage" | "cost before credits" | "Credit usage" was unclear. The budget tracks cost before credits, with the credit line excluded | Wording only | No |
| 2026-12-03 | 5 (NFR-2), 13 (T-6) | Check the IAM console for access keys | `aws iam list-users` in the CLI | Long-term keys only exist on IAM users and the root user. No IAM users and no root user means no long-term keys | None | No |

## Appendix B: Architecture Review Record

| Review round | Date | Blueprint version | Critical issues | Recommended improvements | Outcome |
|---|---|---|---|---|---|