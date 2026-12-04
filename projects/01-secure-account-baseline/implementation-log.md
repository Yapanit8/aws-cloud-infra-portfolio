1. I tried using CloudShell, but AWS blocked me from creating the environment. I deleted it and tried again, but got the same result. The error said my account verification was still in progress, which can take up to two days for new accounts, but my account was created months ago. So I switched to the AWS CLI on my laptop instead.
2. Installed the AWS CLI on my laptop by following the official AWS documentation.
3. After installing, I ran `aws login`. It asked for my AWS Region, so I entered my Region (ap-southeast-2) based on the Region info in my Builder ID account.
4. After that, a new window popped up where I could sign in directly. It showed the classic sign-in (IAM user and root user), but I could still choose the Builder ID path, which I did. After entering my credentials, I successfully connected my AWS account to my local AWS CLI.
5. Then I ran `aws sts get-caller-identity` to check which identity the CLI was using.
6. From the output, I learned that my Builder ID in the AWS CLI is only assuming the role `AccountFullAccessRole`, which was created by AWS.
7. I decided to use AccountFullAccessRole in the trust policy of the new role instead of the whole account, to follow the least privilege principle. By trusting only AccountFullAccessRole, only that role (which is me when I sign in with Builder ID) can assume the new role. If I trusted the whole account, any IAM user or role in the account could assume it, as long as its own permissions allow sts:AssumeRole. The trade-off is that I need to edit the trust policy whenever another identity needs access.
8. I ran aws iam get-role --role-name AccountFullAccessRole and checked its trust policy (AssumeRolePolicyDocument). The only principal it trusts is the AWS service account-access.amazonaws.com, which is the service that signs me in through Builder ID. This means no IAM user or role in my account can assume AccountFullAccessRole directly. The only way in is Builder ID sign-in > AccountFullAccessRole > the new role I'm creating.
9. Created trust policy json with the principal AccountFullAccessRole role.
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<ACCOUNT_ID>:role/managed/AccountFullAccessRole"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
10. Created an IAM role using the trust policy JSON.

Command used:
```bat
aws iam create-role --role-name ec2-readonly-role --assume-role-policy-document file://trust-policy.json --description "Read-only EC2 access for Project 01"
```

11. In creating the permission policy json for the ec2-readonly-role, I used this:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    }
  ]
}
```

The reason it is using `"Resource": "*"` is because actions that list or describe only accepts `"*"` and actions that do one specific thing (stop, start, delete, put) usually support a specific ARN in Resource.

12. Created a managed policy.

Command used:
```bat
aws iam create-policy --policy-name ec2-readonly-policy --policy-document file://permissions-policy.json
```

13. Attached the policy to `ec2-readonly-role`.

Command used:
```bat
aws iam attach-role-policy --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/ec2-readonly-policy --role-name ec2-readonly-role
```

The flow summarization for creating the role and attaching policy is this:
 - Write trust-policy.json  (WHO)
 - create-role  ← trust policy goes in here, at creation
 - Write permissions-policy.json  (WHAT)
 - create-policy  → turns the JSON into a customer managed policy in AWS
 - attach-role-policy  → connects that policy to the role

14. Assumed ec2-readonly-role with `aws sts assume-role`, which returned temporary credentials for the role session.

Command used:
```bat
aws sts assume-role ^
--role-arn "arn:aws:iam::<ACCOUNT_ID>:role/ec2-readonly-role" ^
--role-session-name "project01-assume-role"
```

15. Set those credentials as environment variables so the CLI would make requests as ec2-readonly-role.

Commands used:
```bat
set AWS_ACCESS_KEY_ID=REDACTED
set AWS_SECRET_ACCESS_KEY=REDACTED
set AWS_SESSION_TOKEN=REDACTED
```

 These only override the current session of the current command prompt and after closing it, it will go back to the actual logged in AWS account.

16. Test out the role if it is working properly by checking if it can list ec2 instances and deny other actions such as creating s3 bucket.
- The get-caller-identity showed assumed-role/ec2-readonly-role/project01-assume-role (See screenshot [t2-get-caller-identity-ec2-readonly-role.png](screenshots/t2-get-caller-identity-ec2-readonly-role.png))

  Command used:
  ```bat
  aws sts get-caller-identity
  ```

- List ec2 instance (See screenshot [t2-describe-instances-allowed.png](screenshots/t2-describe-instances-allowed.png))

  Command used:
  ```bat
  aws ec2 describe-instances
  ```

- Create s3 bucket (See screenshot [t3-create-bucket-denied.png](screenshots/t3-create-bucket-denied.png))

  Command used:
  ```bat
  aws s3 mb s3://karl-p01-deny-test-1201 --region ap-southeast-2
  ```

  Result: AccessDenied, "no identity-based policy allows," which means implicit deny.

17. Closed the window to go back to Builder ID. RoleLastUsed changed from {} to 2026-12-01T09:15:38Z (See screenshot [role-last-used-after-testing.png](screenshots/role-last-used-after-testing.png)).

18. Checked the CloudTrail Event history.
- I found the IAM events in us-east-1 (N. Virginia), while CreateBucket and my CLI AssumeRole were in ap-southeast-2 (Sydney). (See screenshots [t5-iam-events-us-east-1.png](screenshots/t5-iam-events-us-east-1.png), [t5-assumerole-sydney.png](screenshots/t5-assumerole-sydney.png), and [t5-createbucket-accessdenied.png](screenshots/t5-createbucket-accessdenied.png))
- I proved that CreateBucket was really denied by inspecting the event and finding errorCode: AccessDenied. (See screenshot [t5-createbucket-accessdenied.png](screenshots/t5-createbucket-accessdenied.png))
- I proved which identity made the CreateBucket by checking sessionContext > sessionIssuer.userName (ec2-readonly-role). (See screenshot [t5-createbucket-session-issuer.png](screenshots/t5-createbucket-session-issuer.png))

19. Looked for where to set up MFA for my Builder ID sign-in.
- Found it in AWS Settings (settings.aws.com) > Manage security and sign-in, which redirects to my Builder ID profile > Security.
- MFA is configured on the Builder ID, not in IAM, because the Builder ID is a separate AWS profile outside my account, and IAM only controls identities inside the account.

20. Chose which MFA methods to register. (See screenshot [fr1-mfa-device-types.png](screenshots/fr1-mfa-device-types.png))
- The screen gave me three options. "Built-in authenticator" (my laptop) and "Security key or other device" (a USB key or my phone) both create a passkey (FIDO2). "Authenticator app" uses 6-digit codes (TOTP).
- My first plan was an authenticator app as my main MFA and a passkey as backup. Then I learned AWS accepts any registered method at sign-in, so if my app code got phished, the passkey wouldn't stop the attacker. My account is only as strong as the weakest method I register.
- Final choice, two passkeys plus a recovery email, no app. My laptop passkey is stored in Windows Hello (device only), and my phone passkey is stored in Google Password Manager (synced to my Google account). Two passkeys give me a backup without adding phishing risk, since a fake site fails against both. Keeping them in different places also means one problem can't take out both. The recovery email and my Google account both need their own strong MFA, since they're other ways in.
- How a passkey works, my device creates a key pair. AWS keeps the public key, and the private key stays with me (on the laptop, or encrypted in Google Password Manager for the phone). At login, AWS sends a random challenge. My device checks that the site is really AWS, unlocks the key with my PIN or fingerprint, signs the challenge, and sends back only the signature. A fake site fails the check, which makes passkeys phishing-resistant.
- Authenticator apps are still a good choice when passkeys aren't supported. They just weren't the best fit for me.

21. Registered both passkeys and tested MFA sign-in (T-1).
- Set up a recovery email first. That email account has its own MFA.
- Phone passkey: chose "Security key or other device" and scanned the QR code. My Poco's built-in scanner only showed raw `FIDO:/` text, so I used Google Lens instead, which passed it to Android's passkey system. The passkey was saved to Google Password Manager.
- Laptop passkey: chose "Built-in authenticator" in Chrome, but Chrome saved it to Google Password Manager too, not to my laptop. That meant both passkeys depended on my Google account. I deleted it from Builder ID and from Google Password Manager.
- Registered the laptop again in Edge. Edge first asked me to sign in with a passkey, so I used my phone, which also proved my backup works. Then I registered with "This Windows device," which saved the passkey to Windows Hello.
- Renamed the devices to `laptop` and `phone`. (See screenshot [t1-registered-devices.png](screenshots/t1-registered-devices.png))
- T-1: signed in from an incognito window. Windows Security asked for my Windows Hello PIN, with "Passkey for signin.aws" shown, so the passkey only works on the real AWS site. (See screenshot [t1-mfa-prompt.png](screenshots/t1-mfa-prompt.png))

22. Checked CloudTrail for my T-1 sign-in (N. Virginia, ConsoleLogin at 17:55:44 UTC+8).
- My prediction was mfaAuthenticated: "true". The actual result was MFAUsed: "No" and mfaAuthenticated: "false", even though I signed in with my passkey. (See screenshot [t1-consolelogin-after-mfa.png](screenshots/t1-consolelogin-after-mfa.png))
- Reason: MFA happens at my Builder ID, outside my account. Builder ID tells my account who I am (BuilderIdUserId), but not that I used MFA. My account only records MFA when it runs the check itself, like for an IAM user with an MFA device.
- So CloudTrail can't prove FR-1. My evidence is the Windows Hello prompt and the registered devices list from entry 21.

23. In creating the budget, I selected Customize and was prompted with Cost budget and Usage budget. I chose Cost budget because I want to track the overall dollar cost of my services. A Usage budget tracks quantity instead, like EC2 hours or GB stored.

24. The created budget has two alerts. The first emails me when the cost before credits goes over 80% ($4) of the $5 budget. The second emails me when the forecasted cost before credits will go over 100% ($5). The forecast covers the current budget period (this month). Both alerts send an email to me. (See screenshot [t4-budget-alerts.png](screenshots/t4-budget-alerts.png))

25. I excluded credits (Charge type: Credit). Credits show up as a negative line on the bill, so with credits included the total stays at $0 and the alert never fires. Excluding them makes Budgets track cost before credits. (See screenshot [t4-budget-details.png](screenshots/t4-budget-details.png)) My email had to be verified before it could receive alerts. This budget is free since it has no actions. Each alert emails once per budget period (monthly), not every day while over the threshold. Known limitation: my cost before credits is close to $0, so the forecast is also about $0 and the forecasted alert won't fire unless something starts costing money.

26. For T-6 (no long-term keys), I ran "aws iam list-users" to check if there are any IAM users, and it returned empty. (See screenshot [t6-list-users-empty.png](screenshots/t6-list-users-empty.png)) I checked IAM users because the only identities that can have long-term keys are IAM users and the root user, and my Builder ID is not a root user. It is a separate AWS profile that lives outside my AWS account, and it only assumes the role AccountFullAccessRole to get access inside my account. Therefore, having zero IAM users and no root user means no long-term keys. I also learned that access keys starting with AKIA are long-term keys, while ASIA keys are temporary.

27. Cleanup. I deleted the ec2-readonly-role and ec2-readonly-policy. I kept my Builder ID MFA and the budget on purpose.
- I checked the role ARN first with "aws iam get-role --role-name ec2-readonly-role" (arn:aws:iam::<ACCOUNT_ID>:role/ec2-readonly-role).
- I got the policy ARN by checking which policies are attached to the role with "aws iam list-attached-role-policies --role-name ec2-readonly-role" (arn:aws:iam::<ACCOUNT_ID>:policy/ec2-readonly-policy).
- My first try, "aws iam delete-role", failed with DeleteConflict because the policy was still attached. I had to detach first. (See screenshot [cleanup-delete-role-conflict.png](screenshots/cleanup-delete-role-conflict.png))
- Detached the policy with "aws iam detach-role-policy --role-name ec2-readonly-role --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/ec2-readonly-policy". I ran list-attached-role-policies again and it returned empty.
- Checked the policy versions with "aws iam list-policy-versions --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/ec2-readonly-policy". It only had one version, so I could safely delete it.
- Deleted the role with "aws iam delete-role --role-name ec2-readonly-role". I ran get-role again and it returned NoSuchEntity, so it was deleted. (See screenshot [cleanup-role-deleted.png](screenshots/cleanup-role-deleted.png))
- Deleted the policy with "aws iam delete-policy --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/ec2-readonly-policy". I searched for it with "aws iam list-policies --query "Policies[?PolicyName=='ec2-readonly-policy']"" and it returned empty. (See screenshot [cleanup-policy-deleted.png](screenshots/cleanup-policy-deleted.png))

## Mistakes and Lessons

| Step | Mistake | Lesson |
|---|---|---|
| 9 | Used the session ARN (`arn:aws:sts::...:assumed-role/AccountFullAccessRole/<session>`) from `get-caller-identity` in the trust policy | Trust policies need the role ARN (`arn:aws:iam::...:role/managed/AccountFullAccessRole`). A session ARN only matches one session name, while the role ARN covers every session of that role. Also, the role's path (`/managed/`) must be part of the ARN. |
| 11 | Thought `"Resource": "*"` was changeable and could be narrowed to specific instance ARNs later | Describe and List actions don't support resource-level permissions (specific resource), so AWS only accepts `*` for them. Actions on one specific resource (stop, start, delete) can use specific ARNs.|
| 12 | Chose a customer managed policy because "I created it" | Inline policies are also created by me. The real reasons for managed: it's standalone, reusable across identities, and versioned (up to 5 versions with rollback). Inline policies are strictly tied to one identity. |
| 12 | First named the policy `managed-policy` | Names should say what the policy allows (`ec2-readonly-policy`). IAM policy names can't be changed after creation; you have to delete and recreate. |
| 14 | Cleared the terminal with `cls` before copying the temporary credentials | AWS shows the secret key only once and doesn't store it for retrieval. I had to assume the role again. Set the environment variables right after getting the credentials. |
| 14 | Thought the role's own session setting decided the expiration | AWS caps the session expiration to 1 hour for role chaining, even if the assumed role allows more than 1 hour. |
| 18 | Looked for IAM events in the wrong Region | At first, I thought an API call belonged to the Region my CLI was set to (Sydney), so every event would be recorded there. Actually, CloudTrail records each event in the Region of the endpoint the call is sent to. The CLI Region setting only picks the endpoint. IAM only has a global endpoint, so its events were in us-east-1 (N. Virginia) even though my CLI was set to Sydney. STS has both a global endpoint and regional endpoints, so AssumeRole can show up in different Regions. My console sign-ins went through the global endpoint (us-east-1), while my CLI call went through the Sydney endpoint, so that AssumeRole was in ap-southeast-2. |
| 21 | Scanned the passkey QR code with my phone's built-in scanner | The Poco scanner showed the `FIDO:/` link as plain text. The scanner has to pass the link to Android's passkey system. Google Lens worked. |
| 21 | Assumed "Built-in authenticator" would save the passkey to my laptop | In Chrome, it saved to Google Password Manager, so both passkeys depended on my Google account. Check where a passkey is actually stored. Registering in Edge with "This Windows device" saved it to Windows Hello. |
| 22 | Predicted CloudTrail would show mfaAuthenticated: "true" after a passkey sign-in | MFA happened at Builder ID, outside my account, and Builder ID doesn't pass MFA status to the account. Both MFAUsed and mfaAuthenticated stayed "No"/"false". This also means policies using aws:MultiFactorAuthPresent won't work for Builder ID sessions. |
| 25 | Thought including credits was the correct budget setting | Credits are a negative line on the bill. With credits included, usage minus credits = $0, so the alert would never fire. Excluding credits makes Budgets track cost before credits. |