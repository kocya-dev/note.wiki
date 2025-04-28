## Note (2025/4/6時点)

* 機能
  * Slackの対話指示 / Devin IDEからの指示 / Devin側のVSCodeからの直接指示 
  * (Team以上)API ※GitHub Actionsからdevinにレビュー指示を出すなど
  * Playbook (プロンプト集)
  * Claude Sonnet 3.7統合
  * Devin Search コード検索機能
  * Devin's Wiki リポジトリ解析のためのwiki作成
  * ユーザーの承認を待つモードも搭載、暴走防止
  * オンボーディング機能 Devinの仮想マシンのスナップショット作成
  * Enterprise
    * VPCへのデプロイやSSO等にも対応
    * Multi Devin, DevinがDevinを起動してタスクの分解・並列化が可能
  * Teamsプラン以上では投入データが学習に利用されることを無効化することができる
* [料金体系](https://devin.ai/pricing)
  * EnterpriseやTeamプラン(500$/Month)に加えてCoreプラン(20$～)が完全重量課金制プランとして利用可能
20$～のプランは2.25$/ACUと、通常の2$/ACUに比べて僅かにコスパ悪い
  * 参考: 1ACU = 約15分作業時間 シンプルなフロントエンドのバグ修正で1件5-15分かかるとの報告あり。
* 競合
  * Cosine社Genie, Amazon Code Droid, OSS Devika / OpenDevinなど
* アシスタントAIとの違い
  * クラウド上の環境で自律動作するため、利用者のローカル環境を使わずに済む
  * (現時点では)修正以外のタスクを行える範囲が広い。MCPサーバーの普及と対応AIの増加によってこのメリットはなくなる見込み。
* [初期設定](https://dev.classmethod.jp/articles/devin-init/)
  * [2025/01/24 注目のAIエンジニア「Devin」を入れてみた！購入から初期設定まで](https://dev.classmethod.jp/articles/devin-init/)
  * GitHubとの接続でOrganizationのオーナー権のあるユーザーでないと操作できない。
  * GitHub Appsをインストールすることになる (Devin.ai iIntegration)
    * 必要権限は下記の通り
      * Read access to Dependabot alerts, actions, checks, commit statuses, deployments, members, metadata, packages, pages, repository advisories, repository hooks, and repository projects
      * Read and write access to code, discussions, issues, pull requests, and workflows
* [数十人規模の利用例](https://zenn.dev/globis/articles/7733191f62d1e7)
  * good
    * コードレビュー(knowledge蓄積による確認ミス、漏れの防止)に役立つとの意見が多い
    * 簡単な修正やたたき台レベルの実装とPR作成
    * 単純作業の自動化
      * エラー調査、単純作業の大量ファイル適用
        * 消費リソース高め。「検索→読み取り→修正」を繰り返したり、「xxxを実行→エラー解析→ファイル読み取り→修正」を繰り返すため。
      * 文言変更、不要コード削除
    * デザイナ業務(html/cssの変更レベル)
    * Issue作成支援、Slackのスレッドのやり取りを元にissue起票
    * Issueチケットの情報収集や要約
  * bad
    * 遅い
    * 進捗が見えにくい
    * 高度な実装がまかせられない
      * 精度が100%ではない
      * コンテキストをknowledgeに貯める、リポジトリにドキュメントを寄せるなどしないと完結できない
    * 大規模処理が苦手
    * 意図しないリポジトリにpushすることがある (プロダクトを複数触らせていると、ということ？)
* [tips](https://zenn.dev/cureapp/articles/75b405a89068df#devin%E3%82%92%E4%BD%BF%E3%81%86%E4%B8%8A%E3%81%A7%E3%81%AE%E3%83%9D%E3%82%A4%E3%83%B3%E3%83%88)
  * 最初に日本語でお願いと伝える
  * スコープを制限する。おそらくトークン量の都合でリポジトリ全体のようなスコープの処理は向いていない
  * パスを指定する際はフルパスなど詳細な方が良い
  * [公式の情報 1](https://docs.devin.ai/essential-guidelines/good-vs-bad-instructions)
  * [公式の情報 2](https://docs.devin.ai/learn-about-devin/prompting)
* その他
  * 結局アシスタントAIと同じノウハウが通用する
    * 作業指示は「簡潔な表現」かつ「詳細な指示」
    * 「スコープを絞る」
    * 「否定形の表現をしない。～しないで、よりも～してください」
    * 既存コードを参考にした改変作業が向いている。新規構築は向かない。

## ref

[[Devinまとめ]]

* [Devin.aiを試す](https://scrapbox.io/nishio/Devin.ai%E3%82%92%E8%A9%A6%E3%81%99)
* [Devin観察日記](https://note.com/teramotodaiki/m/ma1f76a419145)
* [Devinの開発日記](https://devin-diary.tukutta.net/)
* [自律型AIエンジニア「Devin」の活用事例 〜1ヶ月の実践から見えた効果的な導入方法〜](https://zenn.dev/smartround_dev/articles/cd6c1e168b4f79)
* [Devinを導入して1ヶ月経ったので、人間とAIとでどのような開発の役割分担をするべきか振り返ってみる](https://blog.generative-agents.co.jp/entry/with-devin)
* [社内向けにDevinクイックスタートガイドを作った話](https://zenn.dev/tacoms/articles/efeb008ce810f3)
* [安野寺本西尾Devin座談会](https://scrapbox.io/nishio/%E5%AE%89%E9%87%8E%E5%AF%BA%E6%9C%AC%E8%A5%BF%E5%B0%BEDevin%E5%BA%A7%E8%AB%87%E4%BC%9A)
* [2025/03/21 自律型ソフトウェア開発AI「Devin」の最新動向と活用事例](https://note.com/shigel_jp/n/n42d576fc90f7)
* [2025/02/25 例えば、これがめんどくさいよ、Devinくん](https://x.com/hayata_yamamoto/status/1893278143525626190?ref_src=twsrc%5Etfw%7Ctwcamp%5Etweetembed%7Ctwterm%5E1893278143525626190%7Ctwgr%5E033ff4823b870788e0b1ba877121d647d10495b0%7Ctwcon%5Es1_&ref_url=https%3A%2F%2Fembed.zenn.studio%2Ftweetzenn-embedded__9f73c6e214c9)
* [2025/02/28 2025年2月最新版：Devinに関するおすすめ資料（2/17追記）](https://zenn.dev/yukinagae/articles/5f8f1d69116402)
* [2025/03/11 ZennチームにもDevinがジョインしました。そしてAIコーディング時代におけるエンジニアの役割について](https://zenn.dev/team_zenn/articles/devin-joined-to-zenn-team)
* [2025/03/26「AI駆動開発勉強会 臨時回【Devin Meetup Japan #1】」に「DevinはクラウドエンジニアAIになれるのか!? 実践的なガードレール設計」というタイトルで登壇しました！ ](https://dev.classmethod.jp/articles/devin-can-become-a-cloud-engineer-ai-practical-guardrail-design/)
* [2025/03/12 Devin の良い感じの使い方を模索する：草創編](https://zenn.dev/cloud_ace/articles/5f7036fb07c2bd#playbook)
* [2025/03/19 チームでのDevin使いこなし術](https://note.com/suthio/n/n193a73f9eed4)
* [2025/01/15 月500ドルから始まる“AIチームメイト”との開発生活 〜Devinとの理想の開発プロセスを求めて〜](https://zenn.dev/loglass/articles/2d48f39c3e6424)
* [2025/04/07 Devinの衝撃、エンジニアの未来](https://creators.bengo4.com/entry/2025/04/07/070000)
* [2025/04/18 Devin開発を効率化するClineとMCP Server活用術](https://zenn.dev/codynog/articles/26f5b2a66d3608)
* [2025/04/17 虎の穴ラボで「Devin」導入に向けて実践したTips 3選 〜AI用モノレポ作成、ナレッジ整備など〜](https://toranoana-lab.hatenablog.com/entry/2025/04/17/120000)
## 導入事例

* [コクヨ - コクヨ内製開発エンジニア](https://note.com/kokuyo_engineer)
* [サイボウズ・ラボ株式会社 / 株式会社Helpfeel / Ubie株式会社 - Devin使ってみてどうだった？ ～活用事例と導入時のポイント～](https://findy-code.io/events/kqCRbtt4GKIcE)
* [モノタロウ - リスクが取りにくいシステム開発でのDevinとの付き合い方](https://speakerdeck.com/monotaro/risukugaqu-rinikuisisutemukai-fa-denodevintonofu-kihe-ifang)
* [クラスメソッド - DevinはクラウドエンジニアAIになれるのか!? 実践的なガードレール設計](https://dev.classmethod.jp/articles/devin-can-become-a-cloud-engineer-ai-practical-guardrail-design/)
* [株式会社LayerX AI・LLM事業部のDevin導入事例](https://findy-tools.io/products/devin/399/403)
* [2024/03/03 株式会社DeskrexのDevin導入事例](https://findy-tools.io/products/devin/399/415)
* [2024/04/04 DMM - DevinとClineをDMMで導入しました〜トライアルから見えた成果の共有〜](https://developersblog.dmm.com/entry/2025/04/04/110000)
* [2025/04/24 SmartHR Cursor/Devin全社導入の理想と現実](https://speakerdeck.com/saitoryc/devinquan-she-dao-ru-noli-xiang-toxian-shi)

## event

### [対談：Devin使ってみてどうだった？ ～活用事例と導入時のポイント～](https://findy-code.io/events/kqCRbtt4GKIcE?fr=event_archive_20250217)

* 非同期でのタスク依頼と実施
* リポジトリを読んで調査の依頼

#### リスク

* 秘匿情報の意図しない公開
* publicにしないことをルール化
* 誘導すれば外部のサービスを利用することもする
* [Devinで4万溶かす方法](https://scrapbox.io/nishio/Devin%E3%81%A74%E4%B8%87%E6%BA%B6%E3%81%8B%E3%81%99%E6%96%B9%E6%B3%95)
  * Usage LimitによるSleepは、前回の指示からインタラクションがないまま10ACU以上を使った時に緊急停止として発生する(10ACU=20USD=3000円ちょい)
  * Keeping sessions under 10 ACUs (Devin’s performance degrades in long sessions)
* 1セッションを長く続けると段々性能が下がっていく。この目安が10ACU
* 適度にセッションを作り直してコンテキストを引き継がせるべき
* コードもドキュメントもリポジトリに置いて、どちらもin/outさせるべき
* slack / devin ui どちらも使う。後者は指示に対する計画を見たい時
* 一括変換、正規表現を使用して(効率的にやって、でもよいかも)、という指示の有無で大きく変わる。コストも抑えられる。
* 0-1は人、1-100はAI