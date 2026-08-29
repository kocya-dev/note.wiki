# GitHub Tips

[[GitHub Copilot]]

[[GitHub Actions]] [[GitHub Actions 学習]]

[Actions 環境変数](https://docs.github.com/ja/actions/writing-workflows/choosing-what-your-workflow-does/store-information-in-variables#default-environment-variables)



## GitHub Actions全般
* [Amazon ECS で作るスケーラブルなセルフホストランナー](https://www.docswell.com/s/yaegashi/KN1R1G-gamt4)
* [プラットフォームエンジニアリングのためのセルフサービス基盤の実装](https://www.docswell.com/s/yaegashi/KN1R1G-gamt4)
* [ファインディでのGitHub Actions活用事例](https://speakerdeck.com/puku0x/huaindeidenogithub-actionshuo-yong-shi-li)
* [GitHub Actions ステップアップ Tips 〜高速化・セキュリティ・設計〜 #GitHubActions_findy](https://www.docswell.com/s/uta8a/KYDW9P-2024-08-22-github-actions-tips#p1)
* [GitHub Actionsの最適化どうしてる？ 開発者体験を向上させる運用術](https://findy.connpass.com/event/326645/)
* [高コスパで電力効率のよい Arm ベースの GitHub Actions Runner を使っていく](https://developer.mamezou-tech.com/blogs/2024/06/05/github-actions-arm-based-runners/)
* [github actionsのartifactsを使ってuploadしたファイルを別jobで呼び出す](https://zenn.dev/jordan/articles/b6c1e905adab31)
* [GitHub Actionsのworking-directory](https://pc.atsuhiro-me.net/entry/2021/02/04/144553)
* [GitHub Actions で Artifacts v4 が一般利用可能になりました](https://dev.classmethod.jp/articles/github-actions-artifacts-v4-now-generally-available/)
* [[GitHub Actions]ファイルの差分や更新状態を元にStepの実施を切り分けてみる](https://dev.classmethod.jp/articles/switch-step-by-file-conditions/)
* [npm workspaces 環境で dorny/paths-filter を使って、workspaces ごとの GitHub Actions の実行を制御してみた](https://dev.classmethod.jp/articles/controlling-github-actions-for-workspaces-with-dorny-paths-filter-in-npm-workspaces-environment/)
* [業務で使えるかもしれない…！？GitHub Actions の Tips 集 / CI/CD Test Night #7](https://speakerdeck.com/ponkio_o/ci-cd-test-night-number-7)
* [【Elixir】compile, lint, formatの結果をGitHub ActionのJob Summaryに表示する](https://zenn.dev/koga1020/articles/133dc3bc5fbb6f)
* [GitHub Actions ジョブサマリー機能を使う](https://developer.mamezou-tech.com/blogs/2022/05/14/github-actions-job-summaries/)
* [GitHub Actions Job SummariesでJestのカバレッジレポートを表示する](https://blog.chick-p.work/blog/github-actions-job-summary)
* [GitHub Actions の if と env](https://zenn.dev/matken/articles/github-actions-if-and-env)
* [GitHub ActionをTypeScriptのテンプレートを使って爆速でマーケットプレイスに公開する](https://paper2.hatenablog.com/entry/2024/09/22/165319)

### Release / Tag

* [アーキテクチャレベルで依存性を逆転させたら最高だった話](https://zenn.dev/litalico/articles/domain-distillation)
* [CI/CD Test Night #7](https://testnight.connpass.com/event/311263/presentation/)

### cache

* [やんないほうがいいかも、GitHub Actions の setup-xxx での依存キャッシュ保存](https://ymmt.hatenablog.com/entry/2024/10/02/222243)

### 速度改善

* [GitHub Actions上でテストを約3倍早くした話](https://kakehashi-dev.hatenablog.com/entry/2023/03/14/103000)
* [ついに最強のCI/CDが完成した 〜巨大リポジトリで各チームが独立して・安全に・高速にリリースする〜](https://techblog.zozo.com/entry/the-best-cicd)

* [EC2からのECS移行においてIaCとCDをどう変えたか](https://speakerdeck.com/shonansurvivors/transitioning-from-ec2-to-ecs-adapting-iac-and-cd-strategies)
* [JIRAとGitHub Actionsを活用した複数環境へのデプロイトレーサビリティ向上の取り組み](https://blog.kinto-technologies.com/posts/2023-04-06-deploy-traceability/)   
※`.github/release.yml`　とリリースノート自動生成

## GitHub Pages

* [新しいGitHub Pagesのデプロイ方法を試す](https://zenn.dev/zozotech/articles/f2509a21b768ed)

## CDK cache

* [AWS CDK on CI/CD パイプライン](https://speakerdeck.com/wakatsuki/cd-paipurain)
* [AWS CDKでdiffが出るのにdeployでnochangesになる](https://www.hacktotech.net/entry/cdk-diff-deploy-nochanges)
* [CI/CDサービスからCDKでデプロイする際、差分がないはずなのにno changeにならない原因と対策](https://dev.classmethod.jp/articles/why-cdk-diffs-in-cicd-environment/)


## リポジトリ連携

* [GitHub Apps / GitHub Actionsを使って別のリポジトリにファイルをコピーするPRを作成する](https://zenn.dev/mh4gf/articles/copy-file-to-another-repository)
* [GitHub Actions で別のリポジトリに git push する](https://github.com/kocya-dev/note/wiki/github-tips/_edit)

## proxy

* [proxy経由で社内からgithubにアクセスする。](https://qiita.com/rbtnn/items/a74c38c05d70cde7fe11)
* [proxy 経由で 社内から github にアクセスする方法](https://cointoss.hatenablog.com/entry/20110811/1313067890)
* [GitHubにSSHで接続する](https://toshiocp.com/entry/2022/08/15/170456)

## その他

* [社内用GitHub Actionsのセキュリティガイドラインを公開します](https://engineering.mercari.com/blog/entry/20230609-github-actions-guideline/)
* [AWSでJavaを使うには？AWS SDK for Javaの導入手順を解説！](https://tenshoku-careerchange.jp/column/797/)
* [GitHub CLIを使ってターミナルでGitHub Actionsを操作する](https://github.blog/jp/2021-05-10-work-with-github-actions-in-your-terminal-with-github-cli/)
* [GitHubProfileのページを可能な限りキラキラさせる方法](https://zenn.dev/yutakatay/articles/kirakira-github-profile)

## Lizard

```
pip install lizard
lizard -l java --html -Tcyclomatic_complexity=20 -Tnloc=200 -Tparameter_count=7 -o index.html
```

## Runner
```
https://github.com/marketplace/actions/lizard-runner
```

## ローカル動作確認
* [ローカルPC内でGithub Actionsを実行する – ‘nekos/act’](https://genzouw.com/entry/2023/05/02/083434/3510/)
* [GitHub Actionsをローカルで実行する(nektos/act)](https://www.memory-lovers.blog/entry/2022/11/13/120000)
* [【ACT】GitHub Actions のローカル実行ツール使ってみた](https://qiita.com/wwalpha/items/6c303dcf04e236238315)
* [【新規ツール探し】GitHub Actionsを最速テストできる Act「簡単に動かせすぎてビビった」](https://blog.framinal.life/entry/2022/12/02/101413)

## 分析
* [GitHub Actionsのワークフローを可視化するactions-timelineを作った](https://zenn.dev/cybozu_ept/articles/20231002_actions_timeline)


## ドキュメント管理

* [設計ドキュメント腐る問題、Git管理で運用してみた結果](https://future-architect.github.io/articles/20231101a/)
  * [Pegmatite](https://chrome.google.com/webstore/detail/pegmatite/jegkfbnfbfnohncpcfcimepibmhlkldo)
  * [Widescreen for GitHub](https://chrome.google.com/webstore/detail/widescreen-for-github/elikdceclccjilahimjfceoalhdbndan)

## Tags

* [[GitHub]Workflowでバージョン番号管理とrelease作成に大変便利なGitHub Tagsの使い方を出力図例込でまとめてみた](https://dev.classmethod.jp/articles/howto-use-github-tag/)

## PR Stack

<img width="906" height="834" alt="image" src="https://github.com/user-attachments/assets/cb56f3bf-a572-434c-83ee-7574c5571911" />

<img width="878" height="965" alt="image" src="https://github.com/user-attachments/assets/cd7b9d16-bc75-4c16-af8a-5355cf214dbf" />

↓

<img width="888" height="590" alt="image" src="https://github.com/user-attachments/assets/cb15ad30-11b6-46b3-82ad-7cb6d947970a" />

<img width="897" height="515" alt="image" src="https://github.com/user-attachments/assets/6830a981-04e2-4da7-bfed-ed49b8a4ee06" />
