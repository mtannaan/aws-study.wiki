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
- cloudfront