* [データベース研修 パーソル](https://speakerdeck.com/techtekt/detabesuyan-xiu)
* [【データベース基礎】インデックスの仕組みを理解する（初学者向け）](https://zenn.dev/farstep/books/learn-database-index-basics)
* [RDBアンチパターンと戦う - 削除フラグ 完全攻略ガイド / delete flag](https://speakerdeck.com/soudai/delete-flag)
* [連番IDを使うと会社が潰れる。(訳: 連番とUUIDのベンチマークを取ってみた❤️）](https://zenn.dev/uncode_jp/articles/dcf20a2c5b0d76)
* [受取期限の過ぎたデータをMySQL上から削除する話](https://labs.gree.jp/blog/2022/01/21562/)

## PostgreSQL

* [Amazon Aurora PostgreSQL](https://d1.awsstatic.com/events/jp/2017/summit/slide/D2T1-3.pdf)
* [実際に使うSQLの書き方 徹底解説 / pgcon21j-tutorial](https://speakerdeck.com/soudai/pgcon21j-tutorial)

* [PostgreSQL技術インデックス](https://www.fujitsu.com/jp/products/software/resources/feature-stories/postgres/article-index/)
  * [パフォーマンスチューニング9つの技 ～はじめに～](https://www.fujitsu.com/jp/products/software/resources/feature-stories/postgres/article-index/tuningrule9-introduction/)
  * [パフォーマンスチューニング9つの技 ～「書き」について～](https://www.fujitsu.com/jp/products/software/resources/feature-stories/postgres/article-index/tuningrule9-write/)
  * [パフォーマンスチューニング9つの技 ～「探し」について～](https://www.fujitsu.com/jp/products/software/resources/feature-stories/postgres/article-index/tuningrule9-search/)
  * [パフォーマンスチューニング9つの技 ～「基盤」について～](https://www.fujitsu.com/jp/products/software/resources/feature-stories/postgres/article-index/tuningrule9-base/)

## ORM

### Prisma
* [Lambda関数でPrismaを利用するときのTips](https://kiririmode.hatenablog.jp/entry/20220619/1655622443)
```
しかし、Prismaの公式ドキュメントでは、このRDS Proxyをコネクションプールとして利用するときのメリットは無いと明言しています。
```
```
例えばPostgresqlに接続する際、Connection URLのconnection_limitパラメータで、コネクションプールのサイズを指定できます。
Lambda関数からPrismaを利用する場合は、このconnection_limitを1にすることが推奨されます。
```

* [RDS Proxyが無意味になる恐怖の現象「ピン留め」を回避するための基本的な設定値について](https://dev.classmethod.jp/articles/rds-proxy-avoid-session-pinning/)
```
Prismaは「ピン留め」を回避する手段が無いようです。(https://github.com/prisma/prisma/issues/5866)
```
* [PrismaはRDS Proxyと相性が良くないらしい](https://qiita.com/4649rixxxz/items/1565b585b8c7ff5e4efb)
* [AWS CDK Pipeline × Prisma でRDSに接続するLambdaを実装する](https://zenn.dev/taroman_zenn/articles/da11f27537c37d)

### TypeORM
* [実例から学ぶ！AWSを活用したシステム開発の勘所 #devio2022](https://dev.classmethod.jp/articles/devio2022-key-points-for-system-development-using-aws/)
TypeORMでピン留め発生の事例

```
このプロジェクトではTypeORMを利用していましたが、何も意識せずに普通にTypeORMを利用すると、Prepared StatementによってRDS Proxyのピン留めが引き起こされてしまいます。
```
### sequelize
* [Using sequelize in AWS Lambda](https://sequelize.org/docs/v6/other-topics/aws-lambda/)
```
Therefore, the most appropriate configuration is to use pooling within the same invocation and avoid pooling across invocations (i.e. close all connections at the end):
```
結局lambda実行毎に接続/切断を行うことになる。

### 他
* [AWS LambdaとRDS Proxyとコネクションプールの話](https://tech.buysell-technologies.com/entry/2021/04/23/175313)