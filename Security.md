## Shared response model
- AWS: security of the cloud
- Customer: security in the cloud

## IAM

- AWS account
  - Users
    - root user - can control any resource
      - MFA is recommended
    - other users - by default deny all
  - Policy - a JSON document
  - Groups - policy is attached
  - Roles - temporary associated permissions

Permission boundaryによって、権限の上限を定められる。（たとえば、ユーザ個別のpolicyでIAMの権限を与えても、permission boundaryで許可されていなければ、許可されない。）

Policyが意図通りに動作するか、policy simulatorで確認できる。

Access analyzerで「信頼ゾーン」を設定すると、そのゾーンの外に権限を与えるIAM policyをfindingとして検知できる。これが意図通りであれば、アーカイブすればよい。

sts:assumeRoleで別アカウントのユーザに自アカウントのroleを付与することもできる

## AWS Organization
- manage multiple AWS accounts
- billing
- hierarchical grouping (OUs)
- Service control policy (SCP) - service / API access control
  - per-account(/OU) control, applies to all user/group/roles in the account

## AWS Artifact
- Agreements: online agreements
- Reports: compliance reports done by 3rd parties is available

## DoS attacks
- UDP flood (big response to fake source IP): security group
- Slowloris attack => ELB (wait for complete request before talking to frontend)
- AWS Shield w/ AWS WAF : signature-based
  - AWS Shield Standard : auto protection at no cost
  - AWS Shield Advanced : detailed attack diagnostics, handle sophisticated DDoS attacks. paid. 

## AWS KMS (key management service)
create, manage, and use cryptographic keys. 

Key policy (similar to resource policy).

Quota applies in the account level. Good to use bucket key (S3 issues GenerateDataKey) for S3 SSE-KMS

## SSM Parameter Store
- Standard tier: no parameter policy (e.g. TTL)
- Advanced tier: charges apply

## Secrets Manager
integrates with DBs, automatic rotation (Lambda function is provided)

## Amazon Inspector
automated security assessments

## Amazon GuardDuty
continuous threat detection

## AWS STS
temporary access for from 15 min up to 1 hour

- aws sts decode-authorization-message
  - Authエラーのメッセージは暗号化されて返される。これをデコードするAction
- aws sts get-session-token
  - CLIでMFAを使うためのコマンド
