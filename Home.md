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
- 2025-12-30
  - [AI活用100本ノック DeNA](https://fullswing.dena.com/pdf/AI_100tips_slide.pdf)
- 2025-12-29
  - [Our new report: AI code creates 1.7x more problems](https://www.coderabbit.ai/ja/blog/state-of-ai-vs-human-code-generation-report)
  - [【年末年始まとめ読み】2025年の「年間総合はてなブログランキング」トップ100と「はてな匿名ダイアリー」トップ50を一挙公開！](https://blog.hatenablog.com/entry/2025-ranking)
- 2025-12-17
  - [React Server Componentsに新たな脆弱性　DoSとソースコード露出の危険](https://www.itmedia.co.jp/enterprise/articles/2512/16/news032.html#utm_medium=email&utm_source=ent-mag&utm_campaign=20251217)
- 2025-12-13
  - [「Node.js」に最大深刻度Highの脆弱性 ～v25.x、v24.x、v22.x、v20.x系統に影響](https://forest.watch.impress.co.jp/docs/news/2070414.html)
  - [AWS設計ガイドライン](https://future-architect.github.io/arch-guidelines/documents/forAWS/aws_guidelines.html)
  - [Lambda + Monolithはアンチパターンなのか？ マイクロサービスでなく「小さくはじめる」選択肢](https://zenn.dev/watany/articles/183d40f8e31a45)
  - [Lambdalithという選択肢を検討中](https://speakerdeck.com/ryichk/lambdalithtoiuxuan-ze-zhi-wojian-tao-zhong?slide=38)
  - [AWS Lambdaをモノリシックに使うLambdalithアプローチの紹介とそのメリット](https://serverless.co.jp/blog/5o3au2eyp/)
  - [個人開発のEC2が乗っ取られてMoneroを掘られていた話【CVE-2025-55182】](https://note.com/nekoroko/n/n729421e1cf8d)
- 2025-12-7
  - [AIエンジニアが本気で作ったLLM勉強会資料を大公開 〜そのまま使えるハンズオン用コード付き〜](https://engineering.dena.com/blog/2025/12/llm-study-1201/)
  - [Playwright Agents でサクッとE2Eテストを作ろう！](https://tech-blog.cloud-config.jp/2025-10-10-how-to-playwright-agent)
  - [Playwright Test Agents](https://playwright.dev/docs/test-agents)
  - [Playwright Test Agentsを試してみた〜AIはテスト計画、コード生成、自動修復をどこまでできるのか？](https://zenn.dev/ubie_dev/articles/46ede677ba9a95)
- 2025-12-04
  - [Your stack, your rules: Introducing custom agents in GitHub Copilot for observability, IaC, and security](https://github.blog/news-insights/product-news/your-stack-your-rules-introducing-custom-agents-in-github-copilot-for-observability-iac-and-security/?utm_source=twitter-blog-custom-agents&utm_medium=&utm_campaign=dec25postuniverse)
- 2025-12-03
  - [やったらあかんで！ AWSアンチパターン](https://zenn.dev/isawa/articles/3e9f9aeba89bde)
- 2025-11-30
  - [生成AI時代のチーム設計 ― 役割と協働の再構築](https://slide.meguro.ryuzee.com/slides/129)
  - [生成AIで上がらなかった開発組織の生産性？！ - AI駆動開発の実現に向けて取り組むべきこと](https://note.com/yuichiro826/n/n285026b11564)
  - [2025 DORA Reportから読み解く！AIが映し出す、成果を出し続ける組織の共通点](https://speakerdeck.com/takabow/2025-dora-reportkaradu-mijie-ku-aigaying-sichu-su-cheng-guo-wochu-sisok-keruzu-zhi-nogong-tong-dian-number-kai-fa-sheng-chan-xing-findy)
  - [AIで加速する個人、伸びないデリバリー──2025 DORAレポートが示すフローと摩擦の真実](https://mtx2s.hatenablog.com/entry/2025/11/17/214924)
* 2025-11-25
  * [AIによる手動QAの自動化：自動テストコーディングのAI化でテスト実行工数を52%削減](https://tech-blog.tabelog.com/entry/ai-for-qa-automation-test)
  * [営業にアジャイルをどう理解してもらったのか？ ダイキン工業の内製化チームの試み](https://agilejourney.uzabase.com/entry/2025/11/25/103000)
* 2025-11-21～23
  * [ほとんどの状況において、MCPサーバーは必要ないよ、という記事。](https://x.com/iwashi86/status/1992450542870659395)
    * https://news.ycombinator.com/item?id=45947444
      * [[note-use-mcp-or-cli]]
  * [その意思決定、まだ続けるんですか？ ~痛みを超えて未来を作る、AI時代の撤退とピボットの技術~](https://speakerdeck.com/applism118/sonoyi-si-jue-ding-madasok-kerundesuka-tong-miwochao-etewei-lai-wozuo-ru-aishi-dai-noche-tui-topibotutonoji-shu?slide=40)
  * [ITベンダーの皆様、御社SaaSの導入を社内で止めていたのは、私です](https://note.com/posi7293/n/n369d55fe370e)
  * [Technology Radar Vol 33](https://www.thoughtworks.com/radar)
  * [仕様駆動開発の理想と現実、そして向き合い方](https://speakerdeck.com/gotalab555/shi-yang-qu-dong-kai-fa-noli-xiang-toxian-shi-sositexiang-kihe-ifang)
  * [[アーキテクチャ]] アーキテクチャカンファレンス2025
  * [[aws-notes]] NAT Gateway, Cloudfront定額プラン, CLI login, ECS
* [Claude Codeが並列にSubAgentを起動した時に自宅ネットワークが死ぬ問題を解消した](https://blog.shibayu36.org/entry/2025/11/11/110301)
* [【年間で$3,120の削減】 Datadog から CloudWatch への移行で実現したコスパ良の外形監視](https://blog.engineer.adways.net/entry/2025/11/05/120000)
* [Layer-X アドベントカレンダー](https://layerx.notion.site/6975c0901ea54ca9b609fafc3e8a35c3?v=268cdd370bae80cc8dfb000c55400a25)
  * [AI Agentフレームワークを使うべきなのか？](https://zenn.dev/layerx/articles/91321c52241600#%E6%B5%B7%E5%A4%96%E3%81%AEagent%E9%96%8B%E7%99%BA%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E5%AE%9F%E6%83%85)
* [今年俺を一番幸せにしたDX最高な奴ら10選](https://zenn.dev/chiji/articles/a8eaa9ed1d042c)

---

- [[Archive-2025]]

* [Cognitoが発行したJWTトークンをHttpOnly属性を有効にしてCookieに保存したい...！](https://zenn.dev/lilac31/articles/c0f216d29ac2b9)
* [[cognitoでクエリパラメータ引継ぎ]]
* [AI時代のアジャイルジャーニーとさらなる変革](https://t.co/FVvfYAu8Uw)
* VSCode GitHub Copilot allow/deny list -> Setting:  chat.tools.edits.autoApprove
* [Internal MCP registry and allowlist controls for VS Code Insiders](https://github.blog/changelog/2025-09-12-internal-mcp-registry-and-allowlist-controls-for-vs-code-insiders/)
* [KNOWLEDGE WORK Blog Sprint 始まります！（9/1-9/30）](https://zenn.dev/knowledgework/articles/20fb768ee2e5e7)
* [LayerX、毎日AI Agentブログリレー始めるってよ。](https://tech.layerx.co.jp/entry/aiagentblogrelay)
* [AIが“思った通りに動かない”理由とコンテキストエンジニアリング](https://zenn.dev/knowledgework/articles/learning-context-engineering)
* [spec-kit](https://github.com/github/spec-kit)
* [claude-code-spec-workflowで始める仕様書駆動開発](https://creators.bengo4.com/entry/2025/09/03/080000)
* [設計・開発・テストにおけるセキュリティの実践と考え方を知ろう](https://www.docswell.com/s/a-zara-n/KPGX74-2025-08-14-143959)
* [OSS の AI レビューツール「PR-Agent」を全社導入し、コスト効率の高い開発支援を実現した話](https://engineering.dena.com/blog/2025/08/pr-agent/)
* [俺のLambdaがこんなに遅いわけがない](https://qiita.com/kter/items/749062b35cff9297f77e)
* [ウーブン・バイ・トヨタがマルチエージェント化された Azure OpenAI Service を車載ソフトウェア「MISRA」準拠に活用、コード修正の約 80％ を自動化](https://www.microsoft.com/ja-jp/customers/story/23667-woven-by-toyota-co-ltd-azure)
* [社内で「え、そんなことできるの？」と話題になった Claude Code Custom slash commands の実践活用](https://zenn.dev/hacobu/articles/d4a194b95aacd5?redirected=1)
* DynamoDBのlastupdatedを見てsessionのgetdateと比較して再取得するか決める
* [Devin vs Cursor Background Agents: 完全自律型AIエージェントの性能比較](https://blog.lai.so/devin-vs-cursor-background-agents/)
* [完全自律型AIエージェントのベンチマーク(2): Codex、Jules、OpenHandsを加えて](https://blog.lai.so/agent-benchmark-202507/)
* [GitHub、自然言語の指示だけでアプリが自動生成される「GitHub Spark」パブリックプレビュー開始](https://www.publickey1.jp/blog/25/githubgithub_spark_1.html)
* [Kiroとコンテキストエンジニアリングの時流](https://blog.lai.so/kiro-in-context-engineering/)
* [フロントエンドのパフォーマンスチューニング](https://speakerdeck.com/koukimiura/hurontoendonopahuomansutiyuningu)
* [これからのAIスキルは「プロンプト」ではなく「コンテキスト・エンジニアリング」──Google DeepMind フィリップ・シュミット氏が提起](https://ledge.ai/articles/context_engineering_deepmind)
* [AI時代のソフトウェア開発を考える（2025/07版）](https://speakerdeck.com/twada/agentic-software-engineering-findy-2025-07-edition)
* [テスト用に適当なドメインを注入したいときは .invalid を使うとよさそう](https://blog.3qe.us/entry/2025/07/02/170320)
* [Clineを200人で試してみた - モノタロウのAI駆動開発実践記](https://tech-blog.monotaro.com/entry/2025/07/02/090000)
* [DeNA AI LinkがAIソフトウェアエンジニア『Devin』の日本展開を開始](https://dena.com/jp/news/5269/)
* [ターミナルを使う人は、とりあえず「mise」を入れておく時代。　　・・・を夢見て。](https://zenn.dev/dress_code/articles/a99ff13634bbe6)
* [コーディングエージェントの現状の整理とエンジニアの仕事の変化について](https://azukiazusa.dev/blog/coding-agents-and-developers-work/#ai-%E7%96%B2%E3%82%8C%E3%81%AB%E3%81%A9%E3%81%86%E5%90%91%E3%81%8D%E5%90%88%E3%81%86%E3%81%8B)
* [一休.comの多言語対応](https://user-first.ikyu.co.jp/entry/2025/05/30/181047)
* [[2025年6月13日] やっぱりClaude Codeしか勝たんかもしれない (週刊AI)](https://zenn.dev/carenet/articles/59f62014092a1b)
* [Copilot code review: Customization for all](https://github.blog/changelog/2025-06-13-copilot-code-review-customization-for-all/)
* [AWS LambdaのコールドスタートとLLRTによる改善について](https://zenn.dev/penginpenguin/articles/fe42ba481ab5a1)
* [Remote GitHub MCP Server is now in public preview](https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/)
* [20 Git Command-Line Tricks Every Developer Should Know](https://dev.to/jagroop2001/20-git-command-line-tricks-every-developer-should-know-1i21)
* [Cursorで要件定義がエラいスムーズになった話](https://qiita.com/WdknWdkn/items/7c130f2febfdf33b31a4?__readwiseLocation=)
* [AIによるスパイクアクセスを受けたので、 robots.txtの調整など極力AIを排除しない対策を試みてみた](https://dev.classmethod.jp/articles/aws-waf-bot-control-claudebot-spike/)
* [【アップデート】 AWS Cost Explorer で期間ごとのコスト比較ができるようになりました](https://dev.classmethod.jp/articles/aws-cost-explorer-comparison/)
* [GitHub ロードマップウェビナー#3](https://github.zoom.us/webinar/register/4917484051322/WN_qvoRTglVQDySD-KfFcybzA?twclid=2-6o7v8nalj6jvcptnagw3t8cgb#/registration)
* [全37社のインフラアーキテクチャが見れる 投票キャンペーン](https://findy-tools.io/articles/architectures-catalog-infrastructure/82)
* [About assigning tasks to Copilot](https://docs.github.com/ja/enterprise-cloud@latest/copilot/using-github-copilot/using-copilot-coding-agent-to-work-on-tasks/about-assigning-tasks-to-copilot)
* [Playwright MCP を使ってAIにUXを評価してもらう](https://qiita.com/Takenoko4594/items/cc36ca3043f11ca175c1)
* [Cursorで要件定義がエラいスムーズになった話](https://qiita.com/WdknWdkn/items/7c130f2febfdf33b31a4)
* [（続）Cursorで「詳細設計→ガントチャート草稿」作成がめっちゃ楽になった話](https://qiita.com/WdknWdkn/items/b0d9807e32acfc328f2e)
* [API仕様書を読み取れるMCPサーバーを自作したら開発が爆速になった](https://zenn.dev/notahotel/articles/93c091713bb199)
* [GitHub Copilot の指示書が複数ファイル対応に！ルールを用途別に整理できる新機能](https://zenn.dev/m10maeda/articles/copilot-multi-instruction-files)
* [CursorにPMBOKやDMBOKを叩き込んで、専門業務を爆速化する未来、見えた！](https://zenn.dev/channnnsm/articles/215208b067f430)
* [話題のDeepWikiをセルフホスト？Open DeepWikiを試してみた](https://zenn.dev/iwatagumi/articles/f1787a1221d010?redirected=1)
* [実践Webフロントパフォーマンスチューニング](https://speakerdeck.com/cp20/shi-jian-webhurontopahuomansutiyuningu)
* [丁度ええ! ロギング](https://scrapbox.io/kawasima/%E4%B8%81%E5%BA%A6%E3%81%88%E3%81%88!_%E3%83%AD%E3%82%AE%E3%83%B3%E3%82%B0)
* [提案のレベルを上げる #QiitaConference](https://speakerdeck.com/konifar/ti-an-noreberuwoshang-geru-number-qiitaconference)
* [VitestのIn-Source Testingが便利](https://speakerdeck.com/taro28/vitestnoin-source-testinggabian-li)
* [VS CodeのCopilotとCopilot Chatの機能と活用方法](https://dev.classmethod.jp/articles/vs-code-copilot-features/?utm_campaign=8628558-Twitter%E6%8A%95%E7%A8%BF&utm_content=330799442&utm_medium=social&utm_source=twitter&hss_channel=tw-24665074#smart-actions)
* [AWS Lambda MCP Serverを試してみた](https://dev.classmethod.jp/articles/aws-lambda-mpc-server/?utm_campaign=8628558-Twitter%E6%8A%95%E7%A8%BF&utm_content=330799442&utm_medium=social&utm_source=twitter&hss_channel=tw-24665074)
* [Perplexityの公式MCPサーバがリリースされてたので試してみた](https://dev.classmethod.jp/articles/perplexity-mcp/?utm_campaign=8628558-Twitter%E6%8A%95%E7%A8%BF&utm_content=330799442&utm_medium=social&utm_source=twitter&hss_channel=tw-24665074)
* [Mastraで作るAIエージェント入門](https://zenn.dev/serinuntius/books/4346a0fc6818f3)
* [AIプログラミング雑キャッチアップ](https://speakerdeck.com/yuheinakasaka/aipuroguraminguza-kiyatutiatupu)
* [roo-logger: Cline Memory Bankとは違うAIの記憶システムを（MCPで）作った理由](https://zenn.dev/annenpolka/articles/roo-logger-introduction)
* [企業向けAIソリューションAtlassian Rovoをすべてのユーザーに提供](https://www.atlassian.com/ja/blog/team25-rovo-for-all)
* [Technology Radar Vol 32](https://www.thoughtworks.com/radar)
  * ThoughtWorks社が定期的に発表する技術動向レポートTechnology RadarのVolume 32が公開。技法、ツール、プラットフォーム、言語とフレームワークの各カテゴリについて「即採用できる(ADOPT) / 投資価値あり(TRIAL) / 調査段階(ASSESS) / 使うなら注意(HOLD)」の四段階で評価
  * [Thoughtworks Technology Radar とはなにか](https://yoshidashingo.com/entry/2025/04/03/035901)
* [[GitHub] Renovate の導入と設定](https://qiita.com/ksh-fthr/items/40732b6396f36c62bea2)
* [企業188社に聞いた「AI活用の実態とエンジニア採用への影響」| 2025年3月版](https://findy-code.io/blog/AI-company-20250326/)
* [GitHub Copilot Trust Center](https://copilot.github.trust.page/)
* [GitHub プレビュー版 ライセンス条項とお客様のデータ利用について](https://github.blog/jp/2025-03-21-licenseterm-and-your-data/)
* [GitHubのBranch Protectionの突破方法
](https://engineering.mercari.com/blog/entry/20241217-github-branch-protection/)
* [利用する Action のバージョン固定](https://developers.cyberagent.co.jp/blog/archives/36423/#%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B-action-%E3%81%AE%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E5%9B%BA%E5%AE%9A)
* [[log‐202503]]
* [アダプティブ カードを使用した受信 Webhook でのユーザー メンション](https://learn.microsoft.com/ja-jp/microsoftteams/platform/task-modules-and-cards/cards/cards-format?tabs=adaptive-md%2Cdesktop%2Cdesktop1%2Cdesktop2%2Cconnector-html)
** https://qiita.com/chaonanwang/items/1530313a70fa6f96bb70#%E5%AE%9F%E8%A1%8C%E7%B5%90%E6%9E%9C%E3%81%AB%E5%9F%BA%E3%81%A5%E3%81%84%E3%81%A6%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E9%80%9A%E7%9F%A5teams2%E3%81%A4%E3%81%AE%E6%96%B9%E6%B3%95
* [KDDI髙橋社長、最後のメッセージ　「AIを使えない人はほっておけ」](https://business.nikkei.com/atcl/gen/19/00550/030500103/?n_cid=nbponb_twbn)
* [OpenHands(OpenDevin)を使った感想「本家Devinは安い」](https://zenn.dev/dyoshikawa/articles/devin-is-reasonable)
* [AIエージェント時代の可能性と実践 #AIエージェント_findy](https://findy-tools.io/events/052832029167dca24ae3)
* [そのオブザーバビリティツール、どう活かした？実践例と効果の全貌](https://findy-tools.io/events/052832029167dca24ae3)
* [AIコーディング時代の開発環境構築：VS Code × Cline（Roo Code）で爆速開発！](https://zenn.dev/mkj/articles/cf8536923d9cd7)
* [GitHub Copilotでコードをデバッグする方法](https://github.blog/jp/2025-03-04-github-copilot-how-to-debug-code-with-github-copilot/)
* [GitHub Actionsを可視化するGitHub Actions OpenTelemetryの紹介](https://paper2.hatenablog.com/entry/2025/02/24/145546)
* [AIによるスパイクアクセスを受けたので、 robots.txtの調整や AWS WAFによる対策を試みてみた | DevelopersIO](https://dev.classmethod.jp/articles/aws-waf-bot-control-claudebot-spike/)
* [GitHub Copilotを最強にする拡張機能4選](https://zenn.dev/sqer/articles/1535f0a7d2a9b8)
* [【翻訳】ChatGPT公式・推論モデル利用のベストプラクティス](https://note.com/old_pgmrs_will/n/n47b88079d929)
  * [リーダブルテストコード 〜メンテナンスしやすい テストコードを作成する方法を考える〜](https://speakerdeck.com/nihonbuson/readable-test-code)
  * [変わるモデルと変わらぬ本質 - 実践知の深掘りと次世代開発アプローチの探求](https://speakerdeck.com/yuhattor/developer-summit-2025-14-d-1-yuki-hattori)
* [【スライド生成AI】Claudeと「MarpWebEditor」でパワポ自動生成を試してみた](https://note.com/izai/n/n906645bcd266)
* [2週に1度のビッグバンリリースをデイリーリリース化するまでの苦悩 ~急成長するスタートアップのリアルな裏側~](https://speakerdeck.com/kworkdev/agony-of-converting-a-bi-weekly-big-bang-release-into-a-daily-release)
* [How AI-assisted coding will change software engineering: hard truths](https://newsletter.pragmaticengineer.com/p/how-ai-will-change-software-engineering)
* [Lambda Cold Starts benchmark by maxday](https://maxday.github.io/lambda-perf/)
* [Amazon CognitoのIDトークンを利用したREST APIの認証例](https://fintan.jp/page/340/)
* [デベロッパーガイド > JSON Web トークンの検証](https://docs.aws.amazon.com/ja_jp/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html)
* [CDKでマネージドログインを試してみる](https://zenn.dev/shikira/articles/c4032b96231f7e)
* [GitHub Actionsで定期実行（cron）のワークフローを組んだユーザーが退職すると、ワークフローは無効化される](https://shmokmt.hatenablog.com/entry/2024/12/26/142250)
* [SPAにおける理想的な認可](https://qiita.com/kura_lab/items/8eda9b2899e00e95a50c)
* [オブジェクトストレージにおけるファイルアップロードセキュリティ - クラウド時代に"悪意のあるデータの書き込み"を再考する](https://blog.flatt.tech/entry/object_storage)
* [S3のメタデータを用いた攻撃](https://zenn.dev/p0n/articles/3a6139cce9fa17)

---

* [AWS、通常のAmazon S3より最大10倍高速な「Amazon S3 Express One Zone」の価格を最大で85％引き下げ](https://www.publickey1.jp/blog/25/awsamazon_s310amazon_s3_express_one_zone85.html)
* [Javaアプリケーションモニタリングの基本](https://speakerdeck.com/irof/an-introduction-to-monitoring-java-applications)
* [DeNA南場智子が語る「AI時代の会社経営と成長戦略」全文書き起こし](https://fullswing.dena.com/archives/100153/)
* [2025 大賞の発表！](https://www.shoeisha.co.jp/campaign/award/result/)
* [「Developers Summit 2025」講演スライド・参加ブログまとめ](https://codezine.jp/article/detail/20970)
* [俺たちのGitHub Actions活用術-なんとなくから脱却する選抜グッドプラクティス-](https://findy.connpass.com/event/346633/)
* [AWS 環境チェックツール「Service Screener v2」を使ってみたので使用感を紹介](https://dev.classmethod.jp/articles/aws-service-screener-v2/)
* [Amazon Bedrockの活用事例・アーキテクチャ特集](https://findy-tools.io/articles/bedrock/50?utm_source=20250306&utm_medium=email&utm_campaign=bedrock)
* [製造業とソフトウェアは本当に共存できていたのか？品質とスピードを問い直す](https://speakerdeck.com/takabow/zhi-zao-ye-tosohutoueahaben-dang-nigong-cun-dekiteitanoka-pin-zhi-tosupidowowen-izhi-su-dc76f0ad-2d4c-4f2a-bf4d-cecbceb7eb5e)
* [DeepSeek-R1の論文読んだ？【勉強になるよ】](https://zenn.dev/asap/articles/34237ad87f8511)
* [GitHub Copilotが進化：エージェントモード、Copilot Edits、Project Padawanで開発を加速](https://xenospectrum.com/github-copilot-adds-agent-mode-copilot-edits-and-project-padawan/)
* [GitHub Copilot:エージェントの覚醒](https://github.blog/jp/2025-02-07-github-copilot-the-agent-awakens/)
* [GitHub Copilot（VS Code版）の新機能「Copilot Edits」を使ってAIとテスト駆動開発をする](https://tech.dentsusoken.com/entry/2024/11/11/GitHub_Copilot%EF%BC%88VS_Code%E7%89%88%EF%BC%89%E3%81%AE%E6%96%B0%E6%A9%9F%E8%83%BD%E3%80%8CCopilot_Edits%E3%80%8D%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6AI%E3%81%A8%E3%83%86%E3%82%B9%E3%83%88%E9%A7%86)

* [「State of JavaScript 2024」公開。フロントエンドライブラリ利用率1位はReact、メタフレームワークはNext.jsなど、1万4000人のエンジニアが回答](https://www.publickey1.jp/blog/25/state_of_javascript_20241reactnextjs14000.html)
* [AWS Lambdaのコールドスタートを短くする為に、ユーザーに出来ること](https://qiita.com/yasuaki9973/items/639336a009f04f77be12)
* [GitHub Universe Recap](https://github.registration.goldcast.io/events/f3d6dfde-6341-4a07-a0d0-c93a03ff540e)
* [組織に自動テストを書く文化を根付かせる戦略（2024冬版）](https://speakerdeck.com/twada/building-automated-test-culture-2024-winter-edition)
* [フロントエンドのディレクトリ構成どうしてる？　Feature-Sliced Design 導入体験談](https://speakerdeck.com/osakatechlab/hurontoendonodeirekutorigou-cheng-dousiteru-feature-sliced-design-dao-ru-ti-yan-tan)
* [マークダウンっぽい記法で予定表を書ける「Markwhen」レビュー、VS CodeやObsidian向けの拡張機能もあり](https://gigazine.net/news/20241207-markdown-timeline-markwhen/#google_vignette)
* [mizchiさんのパフォーマンスチューニングイベントについていくための社内勉強会をやりました](https://tech-blog.lapras.com/techBlogs/web-performance)
* [書籍『GitHub CI/CD実践ガイド』を読みやすくする技術](https://zenn.dev/tmknom/articles/readable-github-cicd-book)
* [アーキテクチャConference2024の登壇資料一覧](https://findy-tools.io/events/archives/architecture-con-2024/1/materials?utm_source=qr&utm_medium=referral&utm_campaign=opening-session)
* [ユーザー名が52文字以上だと「パスワードなしでログインできる」欠陥が3カ月間も存在していたことをOktaが公表](https://gigazine.net/news/20241105-okta-ad-ldap-delegated-authentication-username/#google_vignette)
* [Okta: 52文字以上のユーザネームで認証バイパスできる脆弱性](https://qiita.com/uturned0/items/860b3a25762f679ca358)
* [GitHub Copilot Workspace で我々のアプリ開発がどう変わるのか？](https://speakerdeck.com/shuyakinjo/github-copilot-workspace-dewo-noapurikai-fa-gadoubian-warunoka)
* [Storage Browser for Amazon S3 をやってみる](https://techblog.ap-com.co.jp/entry/2024/10/31/230739)
* [AWS、WebアプリケーションからAmazon S3にアクセスできるUIコンポーネント「Storage Browser for S3」、オープンソースとして公開](https://publickey1.jp/blog/24/awswebamazon_s3uistorage_browser_for_s3.html)
* [ぼくがかんがえた最強の Visual Studio Code カスタマイズ 2024](https://zenn.dev/udonj/articles/ultimate-vscode-customization-2024)
* [Convert AWS console actions to reusable code with AWS Console-to-Code, now generally available](https://aws.amazon.com/jp/blogs/aws/convert-aws-console-actions-to-reusable-code-with-aws-console-to-code-now-generally-available/
)
* [「2038年問題」について、現実のものとして考える時期が来たのかもしれない「2000年問題よりはるかに深刻」「映らないテレビとか出てくると思う」](https://togetter.com/li/2438833)
* [静的サイトのCI/CDでも侮るなかれ！Docs as Codeに沿ったセキュアな開発プロセスの実践](https://speakerdeck.com/mhrtech/secure-docsascode-cicd-for-static-sites)
* [開発者の定量・定性データを組み合わせて開発者体験を把握するための取り組み](https://speakerdeck.com/ham0215/kai-fa-zhe-noding-liang-ding-xing-detawozu-mihe-wasetekai-fa-zhe-ti-yan-woba-wo-surutamenoqu-rizu-mi)
* [GitHub ActionsでArm64が利用可能に：より高速で効率的なビルドシステムを提供](https://github.blog/jp/2024-06-07-arm64-on-github-actions-powering-faster-more-efficient-build-systems/)
* [TypeScriptの不要なexportを自動で削除するOSS「ts-remove-unused」を開発しました](https://techblog.lycorp.co.jp/ja/20240906a)
* [CompressionStream でブラウザで gzip 圧縮する](https://zenn.dev/mizchi/articles/browser-gzip-inflate-deflate)
* [長期運用プロダクトの開発速度を維持し続けるためのリファクタリング実践例](https://speakerdeck.com/wataruss/chang-qi-yun-yong-purodakutonokai-fa-su-du-wowei-chi-sisok-kerutamenorihuakutaringushi-jian-li)
* [【AWS】近年の終了サービスから見るAWSの今後の方向性](https://qiita.com/bonjiko/items/d9376531f57e4008c3bd)
* [2024年7月27日時点におけるAWS CodeCommitとAmazon CloudSearchの新規利用に関して](https://dev.classmethod.jp/articles/aws-start-to-restrict-codecommit-and-cloudsearch/)
* [アジャイルを採用したソフトウェアプロジェクトの失敗率はその他の手法と比べて268％も高いことが判明](https://gigazine.net/news/20240607-higher-failure-rates-for-agile/)
* [注目のITサービスを支えるアーキテクチャ特集 技術選定のポイントと今後の展望](https://findy-tools.io/articles/architecture1/11)
* [ロボット産業に激変の予兆…安川もファナックも気がつけず](https://www.youtube.com/watch?v=8sXKR13xd7g)
* [海外のCDKの知見を学ぼう！ Advanced AWS CDK: Lessons learned from 4 years of use COM302 参加レポート #AWSreInvent2023](https://dev.classmethod.jp/articles/com302-advanced-aws-cdk-lessons-learned-from-4-years-of-use-com302-participation-report/)
* [GitHub、Copilotの将来像となる「Copilot Workspace」発表。人間がコードを書くことなく、Copilotが仕様作成からコード作成、デバッグまで実行。GitHub Universe 2023](https://www.publickey1.jp/blog/23/githubcopilotcopilot_workspacecopilotcopilotgithub_universe_2023.html)
* [［速報］GitHub、開発サイクルの全場面でCopilotを提供する戦略。モバイルアプリ化、GitHub.comサイト上での提供など発表、GitHub Universe 2023
](https://www.publickey1.jp/blog/23/githubcopilotgithubcomgithub_universe_2023.html)
* [［速報］GitHub Copilotが外部ツールと統合可能に。DBのクエリ性能の状況もフィーチャーフラグの状態もCopilotが答えてくれる。GitHub Universe 2023](https://www.publickey1.jp/blog/23/github_copilotdbcopilotgithub_universe_2023.html)
* [［速報］GitHub、組織のコードやドキュメントを学習しカスタマイズやファインチューニングが可能な「Copilot Enterprise」発表。GitHub Universe 2023](https://www.publickey1.jp/blog/23/githubcopilot_enterprisegithub_universe_2023.html)
* [Windows Subsystem for Linux（WSL）に新機能。使用メモリや仮想ディスクの自動縮退、LAN経由でWSLへ直接アクセス可能など](https://www.publickey1.jp/blog/23/windows_subsystem_for_linuxwsllanwsl.html)
* [マイクロソフト、もしもCopilotの利用者が著作権侵害で訴えられたら、賠償金を代わりに支払うと約束。「Copilot Copyright Commitment」を発表](https://www.publickey1.jp/blog/23/copilotcopilot_copyright_commitment.html)
* [シニアエンジニアの先にある「スタッフエンジニア」という役職 書籍『Staff Engineer』から見る4つの役割](https://logmi.jp/tech/articles/329276)
* [AWS SDK v3 Client mockでAWS SDK for JavaScript v3をモックする](https://kazuhira-r.hatenablog.com/entry/2023/01/05/232442)
* [100. A Philosophy of Software Design (1/3) w/ twada](https://podcasts.google.com/feed/aHR0cHM6Ly9yc3MuYXJ0MTkuY29tL2Z1a2Fib3Jp/episode/Z2lkOi8vYXJ0MTktZXBpc29kZS1sb2NhdG9yL1YwL2ZSQ0pXQVV5QVlTSUZ6TFlkWENmREdiZ294Y1VaUmVwcjA3RjFodGlJSUU?sa=X&ved=0CAUQkfYCahcKEwiYo5C69veAAxUAAAAAHQAAAAAQCw)
* [101. A Philosophy of Software Design (2/3) w/ twada](https://podcasts.google.com/feed/aHR0cHM6Ly9yc3MuYXJ0MTkuY29tL2Z1a2Fib3Jp/episode/Z2lkOi8vYXJ0MTktZXBpc29kZS1sb2NhdG9yL1YwL0hLWjFVc3VQM0k0eVpCaXJDcHBZSjJzMm1udWVRdW1WSnVkNUUwcTFQeGc?sa=X&ved=0CAUQkfYCahcKEwiYo5C69veAAxUAAAAAHQAAAAAQCw)
* [102. A Philosophy of Software Design (3/3) w/ twada](https://podcasts.google.com/feed/aHR0cHM6Ly9yc3MuYXJ0MTkuY29tL2Z1a2Fib3Jp/episode/Z2lkOi8vYXJ0MTktZXBpc29kZS1sb2NhdG9yL1YwL3hVQkEzbzRRZ3pPTWowRHJ6X0NEdk5rYlpVaU1GNTVXVnE1OVN1T0ljdFE?sa=X&ved=0CAUQkfYCahcKEwiYo5C69veAAxUAAAAAHQAAAAAQCw)
* [ソフトウェア設計についてtwada技術顧問と話してみた 〜 A Philosophy of Software Design をベースに 〜](https://engineers.ntt.com/entry/2022/05/23/083118)
* [マイクロソフト、ChatGPTに任意のドキュメントを読み込ませて回答を得られる「Azure OpenAI Service On Your Data」パブリックプレビュー開始](https://www.publickey1.jp/blog/23/chatgptazure_openai_service_on_your_data.html)
* [“AWSたまごっち”の裏側、AWS日本法人が公開　IoTサービスをフル活用](https://www.itmedia.co.jp/news/articles/2306/07/news181.html)
* [組織のチームワークを最大化するためにスクラムマスター職能を作りました](https://blog.cybozu.io/entry/2023/02/14/095258)
