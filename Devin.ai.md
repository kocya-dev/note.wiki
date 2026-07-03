## Note (2025/4/6時点)

* [[Devin 無料範囲]]
* [[Devin 集計]]
* [[Devin Summary]]
* [[Devinまとめ]] ※AIによる公開資料の雑なまとめ
* [Devin 101: Automatic PR Reviews with the Devin API](https://cognition.ai/blog/devin-101-automatic-pr-reviews-with-the-devin-api#introduction)

## 費用

- ask -> ?
- wiki -> ?
- Review -> ?
- Review Auto fix -> user
- Security scan -> service
- automations -> ?

## UseCase

- issue(bug)の一次調査
- issue(task)の分解
- PRレビュー

## Settings

- orgを切り替えてみる
- gh auth token のCLI認証の続き。デバイス認証を進める (https://www.rk-k.com/archives/6923)
- そもそもgithubappにdevin.aiが存在するのに何でdisconnectedの状態になっているのか (他が接続していないか？)
- owner権限をもらえないか
- [クラスメソッドの記事](https://dev.classmethod.jp/articles/devin-init/)より以下コメントあり
> 現状ではGitHub Orgのオーナー権のあるユーザでなければConnect GitHubの操作ができないようなので、Invite Teammatesから管理者を招待して操作を行ってもらってください。またオーナーに直接Devin.ai IntegrationのGitHub Appを登録しても現状ではうまく連携できないようなので、後続のメンバーの追加作業後に実施してください。

## ref

* [Devin Meetup Tokyo](https://www.youtube.com/watch?v=uC1cg3KVKQ0)  
  * policy-botの方法説明あり + Required approvals / review from Code Owners / 最新のレビュー済みのみ許可
* [Devinが作るPull Requestのセルフマージを禁止する](https://tech.newmo.me/entry/ai-pull-request-protection)  

---

* [Devin.aiを試す](https://scrapbox.io/nishio/Devin.ai%E3%82%92%E8%A9%A6%E3%81%99)
* [Devin観察日記](https://note.com/teramotodaiki/m/ma1f76a419145)
* [Devinの開発日記](https://devin-diary.tukutta.net/)
* [自律型AIエンジニア「Devin」の活用事例 〜1ヶ月の実践から見えた効果的な導入方法〜](https://zenn.dev/smartround_dev/articles/cd6c1e168b4f79)
* [Devinを導入して1ヶ月経ったので、人間とAIとでどのような開発の役割分担をするべきか振り返ってみる](https://blog.generative-agents.co.jp/entry/with-devin)
* [社内向けにDevinクイックスタートガイドを作った話](https://zenn.dev/tacoms/articles/efeb008ce810f3)
* [安野寺本西尾Devin座談会](https://scrapbox.io/nishio/%E5%AE%89%E9%87%8E%E5%AF%BA%E6%9C%AC%E8%A5%BF%E5%B0%BEDevin%E5%BA%A7%E8%AB%87%E4%BC%9A)
* [2025/01/15 月500ドルから始まる“AIチームメイト”との開発生活 〜Devinとの理想の開発プロセスを求めて〜](https://zenn.dev/loglass/articles/2d48f39c3e6424)
* [Omni Hub の開発で AI エージェントの Devin との「協業」を始めてみた](https://developer.feedforce.jp/entry/2025/02/21/190504)
* [2025/02/25 例えば、これがめんどくさいよ、Devinくん](https://x.com/hayata_yamamoto/status/1893278143525626190?ref_src=twsrc%5Etfw%7Ctwcamp%5Etweetembed%7Ctwterm%5E1893278143525626190%7Ctwgr%5E033ff4823b870788e0b1ba877121d647d10495b0%7Ctwcon%5Es1_&ref_url=https%3A%2F%2Fembed.zenn.studio%2Ftweetzenn-embedded__9f73c6e214c9)
* [2025/02/28 2025年2月最新版：Devinに関するおすすめ資料（2/17追記）](https://zenn.dev/yukinagae/articles/5f8f1d69116402)
* [2025/03/11 ZennチームにもDevinがジョインしました。そしてAIコーディング時代におけるエンジニアの役割について](https://zenn.dev/team_zenn/articles/devin-joined-to-zenn-team)
* [2025/03/12 Devin の良い感じの使い方を模索する：草創編](https://zenn.dev/cloud_ace/articles/5f7036fb07c2bd#playbook)
* [2025/03/19 チームでのDevin使いこなし術](https://note.com/suthio/n/n193a73f9eed4)
* [2025/03/21 自律型ソフトウェア開発AI「Devin」の最新動向と活用事例](https://note.com/shigel_jp/n/n42d576fc90f7)
* [2025/03/24 Devinはどこまでできる？自律型AIエージェントDevinを2ヶ月試した結果を公開！](https://tech.findy.co.jp/entry/2025/03/24/070000)
* [2025/03/26「AI駆動開発勉強会 臨時回【Devin Meetup Japan #1】」に「DevinはクラウドエンジニアAIになれるのか!? 実践的なガードレール設計」というタイトルで登壇しました！ ](https://dev.classmethod.jp/articles/devin-can-become-a-cloud-engineer-ai-practical-guardrail-design/)
* [2025/04/07 Devinの衝撃、エンジニアの未来](https://creators.bengo4.com/entry/2025/04/07/070000)
* [2025/04/18 Devin開発を効率化するClineとMCP Server活用術](https://zenn.dev/codynog/articles/26f5b2a66d3608)
* [2025/04/17 虎の穴ラボで「Devin」導入に向けて実践したTips 3選 〜AI用モノレポ作成、ナレッジ整備など〜](https://toranoana-lab.hatenablog.com/entry/2025/04/17/120000)
* [2025/05/12 御社のDevin、何してる？ 各社の事例に学ぶ！組織の一員としての付き合い方](https://findy.connpass.com/event/352468/?utm_campaign=&utm_source=notifications&utm_medium=email&utm_content=title_link)
  * [データと事例で振り返るDevin導入の"リアル" / The Realities of Dev...](https://speakerdeck.com/rkaga/the-realities-of-devin-reflected-in-data-and-case-studies)
  * [Devinにファーストレビューをさせ、コードレビューを効率化するには / Using Devi...](https://speakerdeck.com/technuma/using-devin-to-make-code-reviews-more-efficient)
* [2025/05/23 Devin Searchのプロンプト生成機能で指示の精度を上げる](https://zenn.dev/knowledgework/articles/97184cf5b974a2)

## 導入事例

* [コクヨ - コクヨ内製開発エンジニア](https://note.com/kokuyo_engineer)
* [2025/02/17 サイボウズ・ラボ株式会社 / 株式会社Helpfeel / Ubie株式会社 - Devin使ってみてどうだった？ ～活用事例と導入時のポイント～](https://findy-code.io/events/kqCRbtt4GKIcE)
* [2025/02/19 株式会社LayerX AI・LLM事業部のDevin導入事例](https://findy-tools.io/products/devin/399/403)
* [2025/02/25 数十名規模で Devin を1ヶ月トライして見えてきた点](https://zenn.dev/globis/articles/7733191f62d1e7)
* [2025/03/03 株式会社DeskrexのDevin導入事例](https://findy-tools.io/products/devin/399/415)
* [2025/03/26 モノタロウ - リスクが取りにくいシステム開発でのDevinとの付き合い方](https://speakerdeck.com/monotaro/risukugaqu-rinikuisisutemukai-fa-denodevintonofu-kihe-ifang)
* [2025/03/26 クラスメソッド - DevinはクラウドエンジニアAIになれるのか!? 実践的なガードレール設計](https://dev.classmethod.jp/articles/devin-can-become-a-cloud-engineer-ai-practical-guardrail-design/)
* [2025/03/26 Lograss株式会社 Devin入門と最近のアップデートから見るDevinの進化](https://speakerdeck.com/rkaga/introduction-to-devin-and-the-evolution-of-devin-as-seen-in-recent-update)
* [2025/04/04 DMM - DevinとClineをDMMで導入しました〜トライアルから見えた成果の共有〜](https://developersblog.dmm.com/entry/2025/04/04/110000)
* [2025/04/24 SmartHR Cursor/Devin全社導入の理想と現実](https://speakerdeck.com/saitoryc/devinquan-she-dao-ru-noli-xiang-toxian-shi)
* [2025/05/07 「世界初のAIソフトウェアエンジニア Devin」を本格導入](https://prtimes.jp/main/html/rd/p/000000263.000032396.html)
  * Enterprise導入例

* [デジタル民主主義2030](https://github.com/digitaldemocracy2030)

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