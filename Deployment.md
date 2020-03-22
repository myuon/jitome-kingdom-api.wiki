## 環境
- Lightsail
  - インスタンスを作成
  - SSMの設定: https://qiita.com/kooohei/items/35340bd9d36163c33f54
  - SSM agentのアップデート: https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-manual-agent-install.html
  - `yum install git jq`
  - docker, docker-composeのインストール: https://qiita.com/shinespark/items/a8019b7ca99e4a30d286
  - aws-mfaの設定
- DynamoDBテーブルの作成
- パラメータストアでenvの設定
- ECR作成

## デプロイ
- git clone/git pull
- envの更新: `aws ssm get-parameter --name jitome-kingdom-prod-env --region ap-northeast-1 | jq -r '.Parameter.Value' > .env`
- docker login: `$(aws ecr get-login --region ap-northeast-1 --no-include-email)`
- `docker-compose build`
