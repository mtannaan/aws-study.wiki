## CodeCommit

## CodeBuild
- /buildspec.ymlで設定
- S3にcacheできる
- CodeBuild Agentでローカル環境でビルドをテストできる
- 必要であれば、VPC/subnet/SGを指定することもできる - integration testなどにどうぞ

## CodeDeploy

たとえばEC2へコードをデプロイする。Ansibleのような方法もあるが、マネージド

デプロイ先のcompute platformはEC2, On-prem, Lambda, ECS

Revision Location (S3やGitHub) にあるartifactからappspec.ymlを読み込んでそれに従ってdeploy

CodeDeploy Agentが必要。このAgentが変更をpollしたりdeployしたりする

- Deployment Configurations
  - one at a time
  - half at a time
  - all at once - downtimeあり
  - custom

Deployment group = tagged EC2 instances. ASGかその一部？　`DEPLOYMENT_GROUP_NAME` env varで指定できる


## CodePipeline
中間artifactはS3に保存される
