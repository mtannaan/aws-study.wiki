## Elastic Block Store (EBS)
EC2を使うとき、実際にホストにくっついているinstance store volumeを使うこともできるが、stop/terminateで消えてしまう（再開時に別のホストになるかもしれないので？）

EC2 instanceのlifecycleとは独立なEBS volumeを使うことでデータを永続させる。

- Snapshotを撮れる。Incremental backup.
　　- DLM (data lifecycle management) でスナップショットをスケジュールできる
- AZ level
- must be in the same AZ as EC2 instance



## S3
- **Object** storage. No delta - the entire file must be uploaded on every change
- Bucket
- max 5TB per obj
- versioning
- 一度のPUTで5GBまで。超えそうな場合はmulti-part uploadを使用する。ちなみにS3 consoleだと160GBまでいける
- 強い整合性

### S3のコスト
- 保存GB
- outbound traffic
- number of http requests
- (inboundや、リージョン内・CloudFrontへの他サービスとのデータ転送は無料)

### Storage classes
#### S3 standard
- 11 nines of durability
- at least 3 AZs

#### S3 standard - infrequent access (IA)
- lower storage price and a higher retrieval price

#### S3 one zone - infrequent access
- lower storage cost
- at least one AZ

#### S3 Intelligent-Tiering
automated move (with a small additional fee) between standard and IA

#### S3 glacier
- a few minutes - hours to retrieve

#### S3 glacier deep archive
- 12 hours to retrieve

### S3 lifecycle policy
move data automatically between tiers

### S3のクロスアカウントアクセス
- バケット全体: bucket policyにアカウントを指定 + IAMポリシー
- 特定オブジェクト: ACLにアカウントを指定 + IAMポリシー
- AssumeRole
- object ownerの設定 + bucket-owner-full-controlのACL が必要かも（さもないとwriter=ownerになる）

### Access Point
- 公開範囲や権限をAPごとに設定できる
- Multi-region access pointに複数リージョンの複数バケットをぶらさげられる

### Encryption
- SSE-S3: `x-amz-server-side-encryption: AES256`
- SSE-KMS: `x-amz-server-side-encryption: aws:kms`
- SSE-C: `x-amz-server-side​-encryption​-customer-key` やalgorithmなどをヘッダに。HTTPS必須。
- CSE： e.g. Amazon S3 Encryption Client

## EFS (Elastic file system)
- access from multiple EC2 instances at the same time
- Region level
- auto scales

「マウントターゲット」をVPCに配置してアクセスする。**マウントターゲットはAZに1つのみ。**

## RDS (Relational database service)
- Aurora as one option of the available engines
- 中〜高速のクエリ/書き込みレート (超高速はDynamoDBへ)
- 後ろにEC2 (DB instance) がいる。時間課金。Subnetを指定する
- Auto scalingはストレージ容量のみ。

### Backup
- Automatic backups
  - 0(disabled) - 35 days retention
  - バックアップは "backup window" の時間に行われる
- Manual snapshots
  - 手動
  - 消すのも手動
- 新しいDB instanceを立ててrestoreする

### RDS Multi-AZ
- primary-standbyの2つを常に保証する
- 同期的にreplication
- primaryが落ちたらstandbyが昇格する。primaryがもう動けないなら、新しいstandby DB instanceが立てられる
- 切り替えはDNSで実施される。Endpointは変わらないが、一時的に繋がらなくなったらDNSのキャッシュを消すといった工夫は必要


### Read Replica
- offload GET requests
- 非同期的にreplication
- can elevate to standalone
- Multi-AZとは異なり、connection stringは変わる
- 別regionにも作れる

### Cache
- Elasticacheと連携できる

### Aurora
- Managed database - MySQLやPostgres互換のオプション
- 6 copies
- 15 read replica
- continuous backup to S3 & point in time recovery

## DynamoDB
- A serverless KVS
  - less rigid schema
- Table (has **primary key** for identifying each item)
  - item (400kB max)
    - attr
- multi AZ
- query within single table..?
- capacity unit (4KB read / 1KB write per sec) 単位でパフォーマンスを指定すると自動でスケール
  - CU = two <=4kB eventually consistent read per sec
  - CU = one <=4kB strongly consistent read per sec
  - CU = one <=1kB write per sec
  - Read 4kB, write 1kBに満たない単位は切り上げ (4.5kB recordはreadの場合8KB, writeの場合5kB recordとして計算)
- Capacity unitを明示的に指定するprovisioned modeのほかに、on-demand modeもあるが、高い (2.5倍くらい)
  - modeの切り替えは24hごとに可能
  - 一時的にはburst capacityが使われるが、それを使い切るとthrottleがかかる
  - 特定のpartition keyにアクセスが集中する "hot key" も原因になり得る
  - 緩やかに上下するトラフィックであれば、provisioned mode + auto scaling (min, max, % target utilization) のほうが安い
  - 急激なspikeなどはon-demandがよい

### Primary key
Partition key (unique) only, or, {partition key, sort key} (このsetがunique)

データはpartition keyでグループ化・分散される

AttributeはDBへのエントリ追加時に任意のものを指定・追加できるが、primary keyは変えられない

### Secondary index
primary keyではクエリしきれないときにつくる。local (to a partition key) or global.

- Local
  - 同じpartition keyの中で、additional sort keyを作れる
  - Table作成時のみにしかつくれない
  - 最大5つ
- Global
  - Alternative primary key (partition only / partition + sort)
  - Non-key attributeやsort key指定のクエリを高速化
  - IndexへのRCU/WCUをprovisionする必要あり
  - Table作成後も作成・変更できる
- Attributeをindexに含める (projection) こともできる
- GSIへの書き込みがthrottleされると、main tableもthrottleされる！

### Query

- table / local/global secondary index に対してクエリできる
- `KeyConditionExpression`
  - Partition keyはQueryするときに指定が必須
  - sort keyは一致だけでなく、`>`や`<`, 文字列の前方一致なども使える
- `FilterExpression`
  - keyでないattributeでフィルタしてから返す (client side)
- 返り値は`Limit`の件数もしくは1MBが上限

### Scan
全件スキャン

RCUの消費が激しいので、一部 (limit / 1MB) を読んでからpauseするなどの工夫

### その他API
- PutItem
- DeleteItem
- BatchWriteItem - Put/Delete for 25 items
- GetItem
- BatchGetItem - Get for 100 items
- TransactWriteItems
- TransactGetItems: transaction系は2倍capacity unitを食う

### DynamoDB Streams
an ordered flow of information about changes to a table

### TTL
Expiry dateをnumber型 (UNIX timestamp) のattributeとして指定すると、その時刻から48h以内に自動で削除される (no WCU consumption)

どのattributeを使うかは設定可能

## DocumentDB
compatible with MongoDB

## Neptune
graph DB

## Quantum Ledger Database (QLDB)
100% immutability

## RedShift
- DWH - historical analytics across complex data
- Redshift spectrumでS3をバックエンドにしたデータレイクを実現できる


## Database Migration Service (DMS)
- migrate On-premises / EC2 /RDS => EC2 /RDS
- use Schema Conversion Tool when DB types do not match
- also can be used to dev/test, consolidation, continuous replication

## Accelerator
- Elasticache - cache to improve read time
- DynamoDB Accelerator (DAX) - sub-ms in-memory cache


