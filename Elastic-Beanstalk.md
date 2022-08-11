後ろでCloudFormationのstackをいい感じに作ってくれる

- Update strategy
  - All at once: downtimeあり
  - Rolling: capacityが一時的に小さくなる
  - Rolling with additional batch: capacityを保つ
  - Immutable: Full capacityを持つnew instanceにnew versionをつくる

Blue/Green deploymentは、新しいenvironmentを立てて、DNSをswapすることで実現する

Canary deploymentはtraffic splittingで実現する