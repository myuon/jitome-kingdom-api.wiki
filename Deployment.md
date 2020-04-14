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
- CloudFrontの設定: https://dev.classmethod.jp/articles/how-to-install-original-domain-ssl-wordpress-with-amazon-lightsail/

## push

```sh
aws ssm get-parameter --name jitome-kingdom-prod-env --region ap-northeast-1 | jq -r '.Parameter.Value' > .env
$(aws ecr get-login --region ap-northeast-1 --no-include-email)
docker build -t jitome-kingdom-api/prod .
docker tag jitome-kingdom-api/prod 941528793676.dkr.ecr.ap-northeast-1.amazonaws.com/jitome-kingdom-api/prod:latest
docker push 941528793676.dkr.ecr.ap-northeast-1.amazonaws.com/jitome-kingdom-api/prod:latest
git checkout .env
```

## デプロイ

```
git checkout .env
git pull
aws ssm get-parameter --name jitome-kingdom-prod-env --region ap-northeast-1 | jq -r '.Parameter.Value' > .env
$(aws ecr get-login --region ap-northeast-1 --no-include-email)
docker-compose pull && docker-compose down && docker-compose up
```
