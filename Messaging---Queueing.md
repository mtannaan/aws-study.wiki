## Objective

MQで結合を疎にして、受信側のfailureが送信側に波及しないようにする - microservices


## SQS

Send, store, receive messages

scales automatically

DLQ (dead letter queue): failed messages

Standard vs FIFO queue

Messages may be delivered more than once (e.g. partial failure in a batch) - idempotent functions, may want to explicitly delete each item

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

