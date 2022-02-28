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

## Route 53
### Routing policies
- latency
- geolocation DNS
- geoproximity
- weighted round robin


