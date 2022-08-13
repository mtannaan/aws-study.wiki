## Objective

MQで結合を疎にして、受信側のfailureが送信側に波及しないようにする - microservices


## SQS

Send, store, receive messages

scales automatically

256kB per message

- DLQ (dead letter queue)
  - failed messages (MaximumReceivesを超過) がこのSNS or SQSにいく
  - たとえばconsumerの処理を修正したなどでもういちどmessageを処理したいとき、DLQのメッセージをsource queueにredriveできる

Queueの種類
- Standard queue: OOO, at least once
- FIFO queue: in-order, exactly once
  - 5分間のintervalの間でdedupする。dedup IDを明示的に指定するか、content-based dedup (SHA-256 hash) を設定する。

Important concepts
- visibility timeout: メッセージを最初に処理したコンシューマ以外から一定期間見えなくする機能
- 遅延キュー: メッセージを投入してから一定期間、どのコンシューマからも見えなくする機能
- 受信待機時間: >0sでlong polling (max 20s)

256kBより長いメッセージを送りたい場合は、S3に置いて、置いたことをSQSで通知。Extended Clientでこれを実装できる

## SNS

can also send notification to end users

topic-wise pub/sub

subscribers can be: mobile push, email, webhook, SQS, Lambda, ...

## AWS Step Functions
orchestrates multiple backend processes - e.g. Lambda functions
- Workflow:
  - Tasks:
    - Activities: could be a legacy system
      - Activity workers

wait state will not cost

- SAGA Pattern
  - **each** step within a larger transaction includes compensating transactions that undo **the predecessors**
  - microserviceでACID的な特性を得るためのベストプラクティス

## Passing async results
- Client polling (e.g. to /status, /get-results)
- SNS webhooks (trusted)
- Websockets with API gateway
- Websockets with AWS AppSync (managed sync service via GraphQL)
  - no need for API gateway
  - filter only the data the client needs
- Claim check pattern
  - LambdaがS3のsigned URLをclientに返却し、clientがS3にアクセス
  - issue AssumeRole call in the function for temporary credentials


## Kinesis
- Data Firehose: shardやaggregationの面倒を見てくれる。
  - simple
  - unordered, possibly duplicated delivery
  - 3 retries on failure
  - single destination
  - target must be S3, Redshift, Elasticsearch, or Splunk
- Data Streams
  - Flexibility, complexity
  - ordered, once delivery
  - HoL blocking
  - multiple consumers
- Data Analytics: near real-time SQL (or Apache FLINK) analytics from stream to stream


per-stream configurable retention period

- Stream
  - Shard: horizontal scaling
    - Sequence of data records
      - sequence number  (unique per partition key in its shard)
      - partition key  (groups data by shard within a stream)
      - data blob

- Shard limit
  - write: 1000 records or 1MB / s
  - read: 5 transactions or 2MB / s

- Aggregation
  - 複数の（ユーザの）レコードを1つのKinesis data recordに詰め込む
  - kinesis producer/client library (SDK的な？) が面倒を見てくれる

## Streaming vs Messaging
![image](https://user-images.githubusercontent.com/12782884/154796365-e9725a48-c154-47fd-89b4-16c02e772229.png)


## Error handling in event-based processing
- bisect on function error (stream)
- max retries (when async)
- on failure destination: SNS topic, SQS queue, EventBridge event bus, Lambda func
- DLQ
