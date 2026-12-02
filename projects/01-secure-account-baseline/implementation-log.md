1. I tried using CloudShell, but AWS blocked me from creating the environment. I deleted it and tried again, but got the same result. The error said my account verification was still in progress, which can take up to two days for new accounts, but my account was created months ago. So I switched to the AWS CLI on my laptop instead.
2. Installed aws cli to my laptop by following the official AWS documentation
3. After installing, I first run the aws login and it asked me about aws region then I just simply put my region (ap-southeast-2) based from the region info in my aws builder.
4. After selecting it, it pop ups new window where I can directly login. It leads me to logging in using the classic account (IAM user and root account) but I can still choose the builderID path which I chose. After filling in my credentials, I have successfully connected my AWS account to my local aws cli.
5. Then I run aws sts get-caller-identity just to check which identity the CLI is using.
6. Upon checking, I learned that the builderID I logged in my aws cli is only assuming the role AccountFullAccessRole which was created by AWS.
7. I decided to use AccountFullAccessRole in the trust policy of the new role instead of the whole account, to follow the least privilege principle. By trusting only AccountFullAccessRole, only that role (which is me when I sign in with Builder ID) can assume the new role. If I trusted the whole account, any IAM user or role in the account could assume it, as long as its own permissions allow sts:AssumeRole. The trade-off is that I need to edit the trust policy whenever another identity needs access.
8. I ran aws iam get-role --role-name AccountFullAccessRole and checked its trust policy (AssumeRolePolicyDocument). The only principal it trusts is the AWS service account-access.amazonaws.com, which is the service that signs me in through Builder ID. This means no IAM user or role in my account can assume AccountFullAccessRole directly. The only way in is Builder ID sign-in > AccountFullAccessRole > the new role I'm creating.
9. Created trust policy json with the principal AccountFullAccessRole role.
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
10.  Create an IAM role using the trust policy json.
aws iam create-role --role-name ec2-readonly-role --assume-role-policy-document file://trust-policy.json --description "Read-only EC2 access for Project 01"

11. In creating the permission policy json for the ec2-readonly-role, I used this:
{ "Version": "2012-10-17", "Statement": [ { "Effect": "Allow", "Action": "ec2:DescribeInstances", "Resource": "*" } ] }

The reason it is using "Resource": "*" is because actions that list or describe only accepts "*" and actions that do one specific thing (stop, start, delete, put) usually support a specific ARN in Resource.

12. Create a managed policy using this command:
aws iam create-policy --policy-name ec2-readonly-policy --policy-document file://permissions-policy.json

13. Attached the policy to the ec2-readonly-role
aws iam attach-role-policy --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/ec2-readonly-policy --role-name ec2-readonly-role

The flow summarization for creating the role and attaching policy is this:
 - Write trust-policy.json  (WHO)
 - create-role  ← trust policy goes in here, at creation
 - Write permissions-policy.json  (WHAT)
 - create-policy  → turns the JSON into a customer managed policy in AWS
 - attach-role-policy  → connects that policy to the role

14.  Assumed the ec2-readonly-role using the AccountFullAccess role
aws sts assume-role ^
--role-arn "arn:aws:iam::<ACCOUNT_ID>:role/ec2-readonly-role" ^
--role-session-name "project01-assume-role"

15. Setup my local AWS cli to use the assumed role info by setting up the AccessKeyId, SecretAccessKey and SessionToken.
set AWS_ACCESS_KEY_ID=REDACTED
set AWS_SECRET_ACCESS_KEY=REDACTED
set AWS_SESSION_TOKEN=REDACTED

 These only overrides the current session of the current command prompt and after closing it, it will go back to the actual logged in AWS account.

16. Test out the role if it is working properly by checking if it can list ec2 instances and deny other actions such as creating s3 bucket.
- The get-caller-identity showed assumed-role/ec2-readonly-role/project01-assume-role (See screenshot [t2-get-caller-identity-ec2-readonly-role.png](screenshots/t2-get-caller-identity-ec2-readonly-role.png))
    Command used: aws sts get-caller-identity
- List ec2 instance (See screenshot [t2-describe-instances-allowed.png](screenshots/t2-describe-instances-allowed.png))
    Command used: aws ec2 describe-instances
- Create s3 bucket (See screenshot [t3-create-bucket-denied.png](screenshots/t3-create-bucket-denied.png))
    Command used: aws s3 mb s3://karl-p01-deny-test-1201 --region ap-southeast-2
    AccessDenied, "no identity-based policy allows," which means implicit deny

17. Closed the window to go back to Builder ID. RoleLastUsed changed from {} to 2026-12-01T09:15:38Z (See screenshot [role-last-used-after-testing.png](screenshots/role-last-used-after-testing.png)).

18. Checked the CloudTrail Event history.
- I found the IAM events in us-east-1 (N. Virginia), while CreateBucket and my CLI AssumeRole were in ap-southeast-2 (Sydney). (See screenshots [t5-iam-events-us-east-1.png](screenshots/t5-iam-events-us-east-1.png), [t5-assumerole-sydney.png](screenshots/t5-assumerole-sydney.png), and [t5-createbucket-accessdenied.png](screenshots/t5-createbucket-accessdenied.png))
- I proved that CreateBucket was really denied by inspecting the event and finding errorCode: AccessDenied. (See screenshot [t5-createbucket-accessdenied.png](screenshots/t5-createbucket-accessdenied.png))
- I proved which identity made the CreateBucket by checking sessionContext > sessionIssuer.userName (ec2-readonly-role). (See screenshot [t5-createbucket-session-issuer.png](screenshots/t5-createbucket-session-issuer.png))


## Mistakes and Lessons

| Step | Mistake | Lesson |
|---|---|---|
| 9 | Used the session ARN (`arn:aws:sts::...:assumed-role/AccountFullAccessRole/<session>`) from `get-caller-identity` in the trust policy | Trust policies need the role ARN (`arn:aws:iam::...:role/managed/AccountFullAccessRole`). A session ARN only matches one session name, while the role ARN covers every session of that role. Also, the role's path (`/managed/`) must be part of the ARN. |
| 11 | Thought `"Resource": "*"` was changeable and could be narrowed to specific instance ARNs later | Describe and List actions don't support resource-level permissions (specific resource), so AWS only accepts `*` for them. Actions on one specific resource (stop, start, delete) can use specific ARNs.|
| 12 | Chose a customer managed policy because "I created it" | Inline policies are also created by me. The real reasons for managed: it's standalone, reusable across identities, and versioned (up to 5 versions with rollback). Inline policies are strictly tied to one identity. |
| 12 | First named the policy `managed-policy` | Names should say what the policy allows (`ec2-readonly-policy`). IAM policy names can't be changed after creation; you have to delete and recreate. |
| 14 | Cleared the terminal with `cls` before copying the temporary credentials | AWS shows the secret key only once and doesn't store it for retrieval. I had to assume the role again. Set the environment variables right after getting the credentials. |
| 18 | Thought the role's own session setting decided the expiration | AWS caps the session expiration to 1 hour for role chaining, even if the assumed role allows more than 1 hour. |
| 18 | Looked for IAM events in the wrong Region | At first, I thought an API call belonged to the Region my CLI was set to (Sydney), so every event would be recorded there. Actually, CloudTrail records each event in the Region of the endpoint the call is sent to. The CLI Region setting only picks the endpoint. IAM only has a global endpoint, so its events were in us-east-1 (N. Virginia) even though my CLI was set to Sydney. STS has both a global endpoint and regional endpoints, so AssumeRole can show up in different Regions. My console sign-ins went through the global endpoint (us-east-1), while my CLI call went through the Sydney endpoint, so that AssumeRole was in ap-southeast-2. |