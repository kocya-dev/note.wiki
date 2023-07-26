# GitHub Tips

* [EC2からのECS移行においてIaCとCDをどう変えたか](https://speakerdeck.com/shonansurvivors/transitioning-from-ec2-to-ecs-adapting-iac-and-cd-strategies)
* [JIRAとGitHub Actionsを活用した複数環境へのデプロイトレーサビリティ向上の取り組み](https://blog.kinto-technologies.com/posts/2023-04-06-deploy-traceability/)
  * `.github/release.yml`　とリリースノート自動生成

* [社内用GitHub Actionsのセキュリティガイドラインを公開します](https://engineering.mercari.com/blog/entry/20230609-github-actions-guideline/)

* [AWSでJavaを使うには？AWS SDK for Javaの導入手順を解説！](https://tenshoku-careerchange.jp/column/797/)

* [GitHub Apps / GitHub Actionsを使って別のリポジトリにファイルをコピーするPRを作成する](https://zenn.dev/mh4gf/articles/copy-file-to-another-repository)
* [GitHub CLIを使ってターミナルでGitHub Actionsを操作する](https://github.blog/jp/2021-05-10-work-with-github-actions-in-your-terminal-with-github-cli/)
* [GitHub Actions で別のリポジトリに git push する](https://github.com/kocya-dev/note/wiki/github-tips/_edit)

### Lizard
```
pip install lizard
lizard -l java --html -Tcyclomatic_complexity=20 -Tnloc=200 -Tparameter_count=7 -o index.html
```

Runner
```
https://github.com/marketplace/actions/lizard-runner
```

