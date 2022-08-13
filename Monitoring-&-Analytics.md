## Amazon CloudWatch

### metrics
粒度は基本的に5分。Detailed monitoring (有料) で1分。カスタムメトリックは`StorageResolution`を指定することでより細かくできる（デフォルト1分、最短1s）

### Logs

- log group: arbitrary name (e.g. app name)
  - log stream

log expiration policy (e.g. never expire, 30 days, ...)

Logs export (S3へ) には12時間かかる。リアルタイムに受け取りたい場合にはsubscription filterを設定する。FirehoseからS3に吐き出すことができる

クロスアカウントでログを集約したい場合にもsubscription filterで同じKinesis streamに流し込む。

CloudWatch unified agentでログや、詳細なmetric (RAMなど) を報告できる。SSM parameter storeでunified agentをcentralizedな形で設定できる。

### dashboard
### alarms
通常は1分単位で指定できるが、high resolution alarmで10s単位の指定もできる

## X-Ray
- segments: apps
- sub-segments: part of the app
- annotation: indexed, searchable metadata
- metadata: unindexed, not searchable

Sampling
- Reservoir: first N request in a second
- Rate: after that, 5% of the requests

X-Ray in ECS
- EC2の場合は、
  - 1 daemon container per instance; or
  - sidecar pattern (1 daemon container per 1 container)
- Fargateの場合はSidecarのみ。
- Task definitionで設定する
  - daemon containerのUDPポート開放
  - AWS_XRAY_DAEMON_ADDRESS = host:port
    - hostには`links`の設定も必要 (Docker composeのように、container名をDNS名として使う設定)

## AWS CloudTrail

records API calls for your account.

updated within 15 minutes after an API call

retentionは90日。それ以上はS3に転送するとよい

### CloudTrail Insights
automatically detect unusual API activities, hitting service quota, ...

### AWS Trusted Advisor

- a web service that inspects your AWS environment and provides real-time recommendations in accordance with AWS best practices.
- 5 pillars:
  - cost optimization, performance, security, fault tolerance, and service limits