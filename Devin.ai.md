### ref

[[Devinまとめ]]

* [Devin.aiを試す](https://scrapbox.io/nishio/Devin.ai%E3%82%92%E8%A9%A6%E3%81%99)
* [Devin観察日記](https://note.com/teramotodaiki/m/ma1f76a419145)
* [Devinの開発日記](https://devin-diary.tukutta.net/)
* [自律型AIエンジニア「Devin」の活用事例 〜1ヶ月の実践から見えた効果的な導入方法〜](https://zenn.dev/smartround_dev/articles/cd6c1e168b4f79)
* [Devinを導入して1ヶ月経ったので、人間とAIとでどのような開発の役割分担をするべきか振り返ってみる](https://blog.generative-agents.co.jp/entry/with-devin)
* [社内向けにDevinクイックスタートガイドを作った話](https://zenn.dev/tacoms/articles/efeb008ce810f3)
* [安野寺本西尾Devin座談会](https://scrapbox.io/nishio/%E5%AE%89%E9%87%8E%E5%AF%BA%E6%9C%AC%E8%A5%BF%E5%B0%BEDevin%E5%BA%A7%E8%AB%87%E4%BC%9A)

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