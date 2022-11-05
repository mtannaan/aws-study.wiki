## Public traffic
Internet -> Internet Gateway (IGW) -> VPC

## Private traffic
- Internet -> Virtual Private Gateway -> VPC
  - VPN!
- Customer premise -> AWS Direct Connect -> VPC
  - Dedicated fiber connection

## Subnet
Control access to the gateway by dividing into subnets (public / private)

VPCはRegion単位、SubnetはAZ単位。

Private subnetからインターネットに通信するためには、NAT Gatewayをpublic subnetに置いて中継してもらう必要がある。

Private subnetからサービス (e.g. S3) にアクセスするためには、インターネット (NAT GW) 経由か、VPC endpointを経由する必要がある。

S3やDynamoDB向けにはGateway型の（=ルートテーブルにエントリ追加）、それ以外にはinterface型 (サブネット内にENI追加)のVPC endpointが用いられる。

サブネットマスクの長さは最大で/28. 

- 5 reserved IPs
  - 0: Network address
  - 1: VPC local router
  - 2: DNS server
  - 3: reserved
  - 255: broadcast

## Network ACL
- subnet level virtual firewall
- by default, allow all
- stateless, checks each single packet

## Security group
- instance level virtual firewall
- by default, deny all ingress traffic and allow all egress traffic
- stateful (can bypass return traffic)

## VPC peering
vpc-vpc間を1-1でつなぐ。

## Transit gateway
vpc間をスター構造でつなぐ。VPNも含められる？

## Route 53
### CNAME vs Alias
- CNAME
  - Hostname -> hostname
  - Only for non-root domain (sub.example.com)
- Alias
  - Hostname -> AWS service
  - Also works for root domain


### Routing policies
- simple
  - 1つの値、or ランダムに並び替えた複数値回答
  - no health checks
- latency
- weighted round robin
- failover
  - responds with primary if any of primary is healthy
- geolocation DNS
  - たとえば国ごとにコンテンツを制限したりカスタマイズできる
- geoproximity
  - lat & lon
  - more bias, more traffic
- multi-value
  - responds with up to 8 *healthy* records


