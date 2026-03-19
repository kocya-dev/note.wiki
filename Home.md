[[tools]]

|カテゴリ|ページ|
|---|---|
|AWS|[[aws notes]] / [[aws cdk]] / [[aws tips]] / [[aws community]]|
|AI|[[AI]] / [[AI駆動開発]] / [[Devin.ai]]|
|管理|[[PM]] / [[scrum]] / [[EM]] / [[DevOps]] / [[組織]]|
|メンタル|[[思想]] / [[mind]] |
|デザイン|[[UI/UX]]<br>[[チャート]]|
|設計、実装|[[アーキテクチャ]] / [[b2b]] / [[rules]] / [[設計手法]] / [[OpenAPI]] / [[DB]] / [[バッチ処理]]<br>[[Java]] / [[JavaScript]] / [[react]] / [[vue]] / [[TypeScript]] / [[html/css]] / [[vitepress]]|
|OS   |[[windows]]|
|サービス| [[セキュリティ]] / [[監視]] / [[Web]] / [[e-mail]]|
|テスト|[[test]] / [[jest]] / [[vitest]] / [[e2e]] / [[負荷テスト]]|
|ツール|[[git]] / [[GitHub tips]] / [[WSL]] / [[インストーラ]] / [[Teams]] / [[ブラウザ]] / [[CICD]] / [[静的解析]] / [[勉強会]] / [[スライド]] |
|その他|[[総合]] / [[生産管理]] / [[other]] / [[IPA]] / [[robot]] / [[Biz]] / [[コンパイラ]]|

https://twitter.com/home  
https://quickref.me/  
https://codebase.show/

[[note]]

### resources

* [よく使う技術・サービスの公式ロゴのURLをまとめてみた！](https://qiita.com/Ry0xi/items/857687c892f783955fe1#github%E5%85%AC%E5%BC%8F)

### 勉強会

* [Amazon S3 へデータ転送速度が早いと噂の s5cmd を使って aws s3 cp と比べてみた](https://dev.classmethod.jp/articles/s5cmd-vs-aws-s3-cp-speed-comparison/)
* [Devin Developer Interview by 東京AI祭
](https://ai-fest-tokyo.connpass.com/event/361261/?utm_campaign=event_participate_to_follower&utm_source=notifications&utm_medium=twitter)

### memo 

- https://shou2017.com/post/2024/0531-aws-apigateway-lambda-authorizer/
- https://docs.aws.amazon.com/ja_jp/greengrass/v2/developerguide/troubleshooting.html
- cognito-at-edgeはcookieに認証が入る
- MQTT on WebSocketのcognito認証は外からtokenを指定する。cookieは使えない。
- つまり両立できない。
- 以下に非同期AIを活用して効率を上げるか
- https://git-wrapped.com/profiles/<name>
- [Viteで手軽にhttps通信を適用する(dev)](https://zenn.dev/miyatom/articles/f0c8161d237d4c)
- [viteでhttpsなlocalhostを起動する](https://dev.classmethod.jp/articles/vite-https-localhost/)
  - devのみsamesite=none, secureにする
- [Azure Functionsが辛すぎて泣きそうになった話](https://zenn.dev/sakojun/articles/20210529-azure-functions)

### news

[Zenn Weekly Ranking](https://dml3tkm972yby.cloudfront.net/)

- 2026-03-19
  - [Coding Agent時代のドキュメントについて考えていること](https://nyosegawa.com/posts/docs-in-agent-era/)
  - [フロントエンドのディレクトリ構成で再帰的な features 構成を推したい](https://zenn.dev/pksha/articles/recursive-features-directory-structure?redirected=1)
  - [Anthropic公式が33ページのスキル設計書を出したので、将軍のスキルクリエイターと答え合わせしたら先を行ってた](https://zenn.dev/shio_shoppaize/articles/shogun-skill-creator-v2)
- 2026-03-09
  - [Claude Code / Codex ユーザーのための誰でもわかるHarness Engineeringベストプラクティス](https://nyosegawa.github.io/posts/harness-engineering-best-practices-2026/)
- 2026-03-08
  - [南場智子「ますます“速さ”が命題に」DeNA AI Day2026全文書き起こし](https://type.jp/et/feature/30605/)
- 2026-02-28
  - [Devin 2.2](https://x.com/cognition/status/2026343816521994339)
  - [AWS LambdaのNode.js 24ランタイムを試してみた](https://dev.classmethod.jp/articles/aws-lambda-node-js-24/)
  - [How AI Impacts Skill Formation](https://arxiv.org/pdf/2601.20245)
  - [dig](https://github.com/fumiya-kume/claude-code/tree/master/dig)
- 2026-02-22
  - [「 Devin Meetup Osaka」#DevinMeetupOsaka に参加＆登壇してきた](https://omuron.hateblo.jp/entry/2026/02/27/204000)
  - [How I Use Claude Code](https://boristane.com/blog/how-i-use-claude-code/)
  - [LLMでデータ分析をする危険性](https://x.com/nakanishi_ds/status/2025073371491565892)
  - [AWSネットワーク関連サービスの外部接続リスク分類：意図しない外部通信を防ぐための体系整理 - Qiita](https://qiita.com/fsitlab/items/f917292498925c99fe8b)
  - [AIエージェント × knipで無駄コードを簡単に掃除](https://zenn.dev/knowledgework/articles/knip-with-ai-agent?redirected=1) / [不要なexportや依存関係を削除できるKnipの使い方](https://zenn.dev/roboin/articles/3dfc5eba5433ba)
  - [Copilot coding agent model picker for Copilot Business and Enterprise](https://github.blog/changelog/2026-02-19-model-picker-for-copilot-coding-agent-for-copilot-business-and-enterprise-users)
  - [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)
  - [海外で大バズりしている「Claude Codeの能力を10倍にする CLAUDE. md」](https://x.com/masahirochaen/status/2025423179578311048)
- 2026-02-21
  - https://ai-driven-office.github.io/model-providers-comparison/
  - [model-providers-comparison](https://github.com/ai-driven-office/model-providers-comparison/tree/main)
- 2026-02-15
  - [エラーのスタックトレースをAIにコピペする時代、終わらせたい](https://zenn.dev/otinashi/articles/bd672e8f8189df)
  - [E2Eテスト自動化！Playwright Test Agents + MCPで実現する次世代テスト開発](https://zenn.dev/jins/articles/baadbdb2fec2ad)
  - [ralph-claude-code: AIエージェントを"止める"技術——サーキットブレーカーパターンが暴走を防ぐ仕組み](https://blog.tumf.dev/posts/diary/2026/1/11/ralph-claude-code-circuit-breaker/)
- 2026-01-29
  - [44種類のフォーマットに対応したPandocでMarkdownをHTML形式に変換する](https://dev.classmethod.jp/articles/pandoc-markdown2html/#%25E3%2582%25B9%25E3%2582%25BF%25E3%2582%25A4%25E3%2583%25AB%25E3%2582%25B7%25E3%2583%25BC%25E3%2583%2588%25E3%2581%25AE%25E6%258C%2587%25E5%25AE%259A)
  - [Claude Codeで「AI部下10人」を作ったら、勝手にバグ直して「違反は切腹」ルールを追加してきて、オレは適当にしゃべるだけになった](https://zenn.dev/shio_shoppaize/articles/5fee11d03a11a1)
- 2026-01-24
  - [skill活用させる](https://x.com/kinopee_ai/status/2014858186163880327)
  - [skillを読まない事例](https://x.com/gota_bara/status/2014657674730954826)
  - [あなたの拾ってきた野良（マーケット）Skills、セキュリティトラブルを発生させていませんか？](https://zenn.dev/nuits_jp/articles/2026-01-19-risks-of-skills-marketplace)
  - [Devin Reviewがレビュー疲れの人を助けてくれるかも](https://zenn.dev/immedio/articles/a88d8ffe75f2b6)
- 2026-01-21
  - [Anthropicハッカソン優勝者のClaude Code設定集「everything-claude-code」を読み解く](https://zenn.dev/ttks/articles/a54c7520f827be)
- 2026-01-02
  - https://www.raycast.com/windows
  - [2026 年に押さえておきたい AI トレンド 38 選](https://izanami.dev/post/3f1f4ef3-2246-4b7a-b911-26b1b8980899)
- 2025-12-31
  - [まるごと学べる 異常検知の実践知 python_anomaly_detection_book](https://github.com/ghmagazine/python_anomaly_detection_book)
  - [Claude Codeの全てのCHANGELOGを追ってきて](https://zenn.dev/oikon/articles/claude-code-2025#claude-code%E3%81%AE%E3%82%B5%E3%83%BC%E3%83%89%E3%83%90%E3%83%BC%E3%83%86%E3%82%A3%E3%83%84%E3%83%BC%E3%83%AB%E3%82%92%E4%BD%BF%E3%81%86%E3%81%B9%E3%81%8D%E3%81%8B)
  - [Claude Code中心のAIコーディング運用：実務で効いた5つの型](https://zenn.dev/mkj/articles/868e0723efa060)
  - [Claude Codeアドベントカレンダー: 24 Tipsまとめ](https://zenn.dev/oikon/articles/cc-advent-calendar)

---

- [[Archive-2025]]
