## Plans

- Savings Plans
  - 利用量のコミットメントと引き換えに割引
  - コミットメントの量を超えると通常料金
- Reserved Instances
  - 1 or 3 years
  - 割引がある場合もある
  - All/partial/no upfrontのオプション (no upgrontかつreservedとは？)
  - Unlike Savings Plans, Reserved Instances do not require you to commit to a consistent amount of compute usage over the duration of the contract.
- Dedicated Hosts
  - no multi-tenancy

Cost Explorerで過去の使用量を見たり、planのrecommendationをもらえる

## User data
起動時に実行されるスクリプト

## AMI
- AMIはリージョンに紐づくが、リージョン間でコピーすることはできる。
- AMIを別アカウントに共有することもできる
- Image Builderを使って、AMI内のソフトウェアの更新作業などを自動化することができる

## Auto Scaling

dynamic scaling and predictive scaling

- Auto scaling group 
  - minimum capacity
  - desired capacity  - defaults to minimum
  - maximum capacity
  - Launch templateでどのようなインスタンスを立ち上げるかを指定できる
  - 収容するsubnetのリストを指定する
- Scaling policy: desired capacityを決める
  - simple scaling policy: alarmとaction (instanceの増加量・設定値など)
  - step scaling policy: scaling中も別stepのactionがトリガできる
  - Target tracking scaling policy: CPU, network (in/out), requestsのターゲット値を指定する

## Elastic Load Balancing (ELB)

ELBへの負荷が高まった場合は、ELB自体がスケールする。追加コストなし。

スケールアウト/インしたときにはAuto ScalingがELBに知らせ、ELBが振り分け先を増やす/減らす

システム内のfront end - back end間の通信もELBが使える。decoupled arch

Deregistration delay: scale inするときに、新規のルーティングをやめてから、完全に登録解除するまでのdelay

- ALB
  - ヘッダやパスなどHTTP(S)の情報をもとにルーティングできる
  - RRかleast outstanding (処理中の) requests algoでLBする
  - redirectや固定的な応答もこなせる
  - User authenticationもこなせる (OpenID connect, SAML, LDAP, ...)
- NLB
  - TCP, UDP, TLS
  - source IP addressベースでsticky session (ALBだとcookie)
  - source IP addressが変わらない (ALBだとかわる)
  - 高パフォーマンス (ALBだとスケーリングに時間がかかる)
- TLS offloadingはどっちもできる

## Misc
- インスタンスのメタデータはリンクローカルアドレスにHTTPリクエストすると取得できる
  - `curl http://169.254.169.254/latest/meta-data/`
- Stop: メモリが失われる
- Stop-hibernate: メモリをEBS root volumeに退避して保存する