## EBS
Workloadに応じたvolume type

SSD (IOPS) vs HDD (throughput & cost)

## S3
S3に一部のWebリクエストをオフロードできる

## Database
- 複雑なクエリはRDS、簡単なGET/PUTはパフォーマンスのよいDynamoDB
- RDSのread replica
- DynamoDBのcapacity unitの調整

## Caching
- CloudFront
- Elasticache
  - memcached: シンプル。multithread, auto horizontal scaling
  - Redis: 機能が豊富。 永続性、atomicity, pub/sub, read replica / failover, cluster

キャッシュされたデータは厳密に最新でないかもしれない。

## Scaling

- EC2 Auto scaling + CloudWatch alarm + ELB
- Auto scaling のスケジュール

## Operational Excellence (運用上の優秀性)
- ゲームデー（意図的なイレギュラーなど）によって運用を進化・改善させる
- AWS Config - EBS volume, EC2 instanceなどの設定ルールの検証
- CloudFormation
- Trusted Advisor
- Amazon Inspector
- VPC flow log
- CloudTrail
- CloudWatch
