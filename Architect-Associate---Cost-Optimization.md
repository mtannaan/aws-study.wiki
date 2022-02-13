## Storage
- CloudFontにキャッシュすることでコストも改善する可能性がある (S3へのアクセスが減る)。CloudFront自体のコストとの天秤。
- EBS
  - 新しいボリュームタイプの方がコストが安いことが多い
  - スナップショットにも課金

## Computing
- EC2: instance type
- Elastic IPは未使用でも料金がかかる
- サーバレスの場合は、EC2と違ってアイドル時の料金は発生しない
  - Lambda, S3, DynamoDB, API Gateway