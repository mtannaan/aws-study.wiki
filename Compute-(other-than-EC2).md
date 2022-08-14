## Lambda
https://explore.skillbuilder.aws/learn/course/99/play/497/aws-lambda-foundations

SSH接続できない。Printの結果などはCloudWatch Logsで見る。

- Running time < 15 min
- 1000 concurrent runs
  - これはper accountで、per functionではない
  - 1つのfunctionが食い潰すのを防ぎたければ、reserved concurrency (意味的には, limit) を設定する。
  - support ticketを切ると、増やせる
- Deployment size limit: 50MB .zip, 250MB uncompressed 
- 512MB `/tmp` storage. 50MB超えるファイルはこちらを使うのがよさそう

### Permission
- Event sourceにはlambdaをトリガするpermissionが必要
  - Resource policy
- lambda functionにはほかのサービスとinteractするpermissionが必要
  - Execution role
    - IAM policy + Trust policy (lambdaにassumeroleを許可するポリシー)
  - たとえば、VPCにアクセスするためにENIを操作する許可など

### Event sources
- data store
- endpoint
- repository (logs, CI/CD, ...)
- message services

### Invocation type
- Push (sync/async)
  - Async eventの場合は、入力はevent queueに貯められて最大3回リトライ (configurable)。失敗したらDLQ (SQS or SNS) へ
- Event source mapping
  - Polling
  - from stream (DynamoDB, Kinesis = in-sequence) 
    - Kinesisの場合、10 batch per shardを並列処理できる
  - from non-stream (SQS = requeue on error))
  - **synchronous** invocation
    - SQSでDLQを使う場合は、LambdaのDLQ (=async invoke用) ではなくSQSのDLQを使う

### Lambda Destinations
Async invocationsの成功時、失敗時それぞれの結果の行き先をLambda, SNS, SQS, EventBridgeから指定できる

### Execution context
- DB connections, HTTP/DB clients, ...を使い回すことができる
  - Pythonでは、handler関数の外 (module level) の変数が保たれる。Contextの保持中はhandler関数の外のコードは実行されない
- `/tmp`も保たれる。512MB

### Cold start and Warm start
- Cold start = Launch container & bootstrap
- Provisioned Concurrency = prevent cold start

### Config
- Memory (proportional to CPU share)   - cost
- Timeout (15 mins max)
- Concurrency (limit, reservation, request rate)

### Networking

LambdaをVPC内で実行することができる。ENIをつくるので、そのためのpermissionが必要。
Public IPはつかないので、VPC内で実行かつインターネットにアクセスしたければ、private subnetにLambdaを置いてNAT gateway経由で接続する必要がある。

### SAM (Serverless Application Model)
- SAM template => CloudFormation template
- SAM CLI enables local testing


## API Gateway
Integrates with Lambda. Expects immediate synchronous response from Lambda (30-sec timeout)

- HTTP API: just a proxy
- REST API: validation of input/output (models by JSON schema) , transformation (mapping by Velocity Template Language (VTL))
- WebSocket API

### Stage
- VersionをStageにdeployできる
- Stage variable
- StageごとにCanaryを設定できる
  - Canaryが設定されたStageへのdeployは、最初はcanaryにdeployされる。問題なければpromoteを実施する

### Endpoint types
- Edge-optimized: automatic CloudFront
- Regional
- Private: only within VPC

### Quota
- account, stage, method limitがある
- あるAPIが混むことでaccount limit (10000 rps) に達して他のAPIに影響を与えることがある
- account limitは緩和申請が可能

### Usage Plans & API Keys
- API key (`x-api-key`) 単位でAPIの呼び出しを計測したり、throttling limitを設定したりできる
- APIを顧客に提供するようなユースケースだと、こんなイメージ
  - 各顧客に固有のapi keyを使ってもらう
  - 各api keyをいずれかのusage planに含める
  - 各usage planにlimitを設定する

### CORS
基本的にマネコンで「enable proxy」するだけで有効化してくれるが、Lambda proxy integrationの場合は、lambdaから`Access-Control-Allow-Origin`のheaderを返す必要がある

### Authorization options
- IAM authorizer
  - Sigv4 required for all requests (SHA-256 using IAM user's access key. `Authorization` header)
- Lambda authorizer: custom authorization
- Cognito (AAA service) authorizer: mobile or web apps with registration/sign-in within the app
  - Cognito user pool passes OpenID token (JWT) to app, and app passes the token to the Gateway. Gateway performs a built-in auth check with the user pool

## Lightsail
コンピューティング環境だけでなく、ストレージ、スナップショット、ロードバランサー機能、ファイアウォール、DNS機能など、いくつもの機能が揃っています。
CMSが同梱されているおぷしょんなどもある。

## Container
- Access to underlying env
- efficiency & portability


### ECS - container, EKS - k8s
container orchestration tool - do something on "cluster"

- ECS agent 
  - installed to EC2 instances and used to e.g. launching containers
- Task (ほぼイコールpod) definitions
  - JSON describing one or more containers. name, image, memory, cpu, ...

Runs on EC2 or Fargate
 (managed)
