

\# CloudFormation Troubleshooting – Day 1



\## Issue 1: AccessDenied on ValidateTemplate

\*\*Cause:\*\* IAM user lacked cloudformation:ValidateTemplate permission.



\*\*Solution:\*\* Added a project-specific IAM policy.



\## Issue 2: AlreadyExistsException

\*\*Cause:\*\* A CloudFormation stack with the same name already existed.



\*\*Solution:\*\* Used describe-stacks to inspect the existing stack instead of creating it again.



\## Issue 3: cfn-lint command not recognized

\*\*Cause:\*\* Windows could not find the cfn-lint executable through PATH.



\*\*Solution:\*\* Investigate the Python Scripts directory and executable path.



\## Verification

\- Stack status: CREATE\_COMPLETE

\- S3 encryption: AES256

\- Public access block: All four settings enabled

\- Versioning: Enabled



