## 前提
- 単一AZはNG
- prefer managed
- everything fails

## Storage
- instance store (ephemeral volume)
  - particular EC2 instance
  - temporary - erased when deleting/stopping instance
- EBS
  - same AZ as EC2 instance
  - snapshots
  - volume types
    - SSD: IOPS (gp2, io1(provisioned IOPS SSD))
    - HDD: throughput (大量のログなど), cost (sc1 (cold), st1 (thruput))
- EFS
  - File storage
  - access from multiple EC2 instances
  - ストレージのスケール時にサーバを停止させる必要がない
- S3
  - Object storage
  - Access control - object ACL, bucket ACL, bucket policy (, IAM policy)
  - Glacier (data = archive, container = vault)
  - lifecycle policy (自動でGlacierに移動など)

## decoupling
### 目的
- 障害の局所化
- スケーリングの局所化

### 方法
- SQS
  - 下流の一時的な停止（障害や、バージョンアップなど）の影響を低減
- ELB
  - 同期的な応答がほしい場合

## Multi-layer architecture

## CloudFormation
template (definition) -> stack (set of resources)

- マッピング機能でregionごとに異なる値 (e.g. AMIのID) をセットしておくことができる
- Parameterを !Ref で参照できる
- 作ったリソースに（たとえば手動で)変更が加わったときは、「ドリフト」として確認できる。
- 変更セット: dry-runのように、どのような変更が加わるかを確認できる
- StackSet: リージョンやアカウントをまたがってテンプレートを適用できる


