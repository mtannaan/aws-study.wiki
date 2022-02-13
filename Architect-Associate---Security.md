## App layer
- IAM
  - user, group, roleにpolicyをアタッチ
  - least privilegeの原則

## Data layer
### 転送中
- SSL/TLS
- VPN
- Direct Connect
- Import/Export, Snowball

### 保管中
- S3ではデフォルトで非公開。ポリシーを設定。
- サーバ側での暗号化 (SSE - S3で管理するキー / KMSで管理するキー / 顧客が提供するキー)
- クライアント側での暗号化 (CSE - KMSで管理するカスタマーマスターキー / クライアント側のマスターキー)

### KMS
- キーの使用履歴も見れる (CloudTrailで)
- 自動キー交換

### AWS CloudHSM
- single-tenant hardware security moduleでキーを管理

## Network
- Security
  - Network ACL (サブネット単位, stateless)
  - Security Group (Elastic Network Interface単位, stateful)
    - SGのルールはIPアドレスだけでなくほかのSGの単位でも指定できる
- Isolation
  - Internet gateway
  - VPG
  - NAT gateway (private subnetからインターネットに出たいときに、public subnetに配置する)
- Subnet
- Routing
