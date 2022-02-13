## Lambda

Serverless

Underlying infrastructure is transparent to users - provisioning, scaling, availability, maintenance, ...

SSH接続できない。Printの結果などはCloudWatch Logsで見る。

Trigger -> Lambda function

Running time < 15 min

## Lightsail
コンピューティング環境だけでなく、ストレージ、スナップショット、ロードバランサー機能、ファイアウォール、DNS機能など、いくつもの機能が揃っています。
CMSが同梱されているおぷしょんなどもある。

## Container
- Access to underlying env
- efficiency & portability


### ECS - container, EKS - k8s
container orchestration tool - do something on "cluster"

Runs on EC2 or Fargate
 (managed)
