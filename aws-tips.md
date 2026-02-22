### Lambda

* [AWS Lambda でのトラブル事例とその解決策（案）についてまとめてみました](https://zenn.dev/cureapp/articles/lambda-problems)
* [Lambdaの基本と使用例についてまとめる](https://zenn.dev/y_yuita/articles/1953af7bf29d24)
* [外注で初期開発したシステムを内製化するためにやったこと](https://zenn.dev/shirauix/articles/5459c5b6a2f7ee)
* [AWS Lambda のレイヤーありとなしのパフォーマンス (Java)](https://medium.com/consulner/performance-of-aws-lambda-with-and-without-layers-9bffbb5434f3)
* [AWS Lambdaのコールドスタートはコンテナイメージを使うと悪化するのか](https://note.com/kind_ixia1/n/n10ee12d0856b)
* [Analyzing Cold Starts on a NodeJS Lambda](https://medium.com/better-programming/analysing-cold-starts-on-a-nodejs-lambda-360dfb52a08f)
  - 2022/8 バンドルサイズが小さいとlayerの差はない
* [Size is (almost) all that matters for optimizing AWS Lambda cold starts](https://medium.com/@adtanasa/size-is-almost-all-that-matters-for-optimizing-aws-lambda-cold-starts-cad54f65cbb)
  - 2023/9 バンドルサイズが大きいとlayerの利点が出てくる
* [LambdaからRDS/RDBを利用する際に意識したいポイント5選](https://dev.classmethod.jp/articles/lambda-with-rds-tips/)
  - Layerは処理時間短縮に効果が薄い (大きい場合は別)
  - コンテナはデプロイサイズが小さい場合は効果が薄い
  - CPUが早いinitで遅延実行部分をグローバルに持っていくくらい (1768MB以下のlambdaに限定)
* バンドルサイズ
  - https://github.com/aws/aws-sdk-js-v3/issues/3542
  - bundling: https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda_nodejs.NodejsFunction.html
  - https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda_nodejs.BundlingOptions.html
  - `* as hoge` のimportを止める: https://aws.amazon.com/jp/blogs/news/optimizing-node-js-dependencies-in-aws-lambda/
```
      bundling: {
        externalModules: ["@aws-sdk/*"],
        format: nodejs.OutputFormat.ESM, // ESMフォーマットでコードをスッキリに
      },
```

### コスト

* [成長を続けるSaaSのAWSコスト管理において 開発者としてできること / AWS DevDay SaaS Cost](https://speakerdeck.com/taishin/aws-devday-saas-cost)

### セキュリティ

* [AWS Dev Day 2023 E-2: Amazon S3・Amazon Cognito・AWS Lambdaのアンチパターンで学ぶセキュリティ・バイ・デザイン](https://www.docswell.com/s/a-zara-n/5248R9-devday)

### GDPR

* [AWS re:Post 自分の AWS インフラストラクチャが GDPR に準拠していることを確認する方法を教えてください。](https://repost.aws/ja/knowledge-center/gdpr-compliance)
* [GDPR関連資格をとろう！QAで学ぶGDPRとCookie規制(68): クラウド・コンピューティング](https://www.corporate-legal.jp/matomes/5053)
* [GDPR（EU一般データ保護規則）とは？日本企業が対応すべきポイントを考える](https://www.hitachi-solutions.co.jp/hibun/sp/column/leakage/03.html)
* [ORACLE GDPR対応のポイント](https://www.hitachi-solutions.co.jp/hibun/sp/column/leakage/03.html)
* [GDPR（EU一般データ保護規則）とは？解説と対策](https://www.manageengine.jp/solutions/gdpr/lp/)

* データの暗号化が必要　& 簡単に復号化できないこと