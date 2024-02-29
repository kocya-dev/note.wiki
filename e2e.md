* [Playwrightのレポート機能を調べてみた](https://daipresents.com/2024/02/22/playwright-reporter/)
* [Cypress vs Selenium vs Playwright vs Puppeteer speed comparison](https://www.checklyhq.com/blog/cypress-vs-selenium-vs-playwright-vs-puppeteer-speed-comparison/)
* [テストツールトレンド2022](https://2022.stateofjs.com/ja-JP/libraries/testing/)
* [E2E 自動テストの布教に立ち塞がる5つの壁と打ち込んだ楔](https://zenn.dev/magicmoment/articles/e2e-test-20231219)
* [E2Eテスト自動化変遷 〜ノーコードからCypress、そしてPlaywrightへ〜](https://www.estie.jp/blog/entry/2023/09/19/133816)
* [SafeTest](https://github.com/kolodny/safetest)

### Playright

* [data-testidはいつ使うべきか？そもそも使うべきなのか？ ](https://future-architect.github.io/articles/20231128a/)
* [Playwright を使用した E2E テスト (feat. Cypress)](https://zenn.dev/cloud_ace/articles/5024fa2fefcb9f)
* [E2E テストの決定版！ テスト開発の効率が爆上がりする Playwright (TypeScript版)](https://zenn.dev/takakiriy/articles/8db2c1b95079e3)
* [PlaywrightによるHTML要素の指定](https://web.biz-prog.net/playwright/locators.html)
* [idやclassを使ってテストを書くのは、もはやアンチパターンである](https://qiita.com/akameco/items/519f7e4d5442b2a9d2da)

### Cypress

* [CypressからPlaywrightに移行しました](https://developers.prtimes.jp/2023/04/10/migrate-from-cypress-to-playwright/)
* [CypressはPlaywrightに負けてない](https://qiita.com/ay5399/items/d6959d20b6a05b52f60e)
* [Cypressまとめてみた～概要&推しポイント・導入方法・デメリットまで! 特盛版～](https://blog.ecbeing.tech/entry/2021/04/08/114500)
* [Cypress で Vue 3 コンポーネントを楽々テストしちゃおう](https://zenn.dev/sa2knight/articles/cypress_component_test_for_vue)
* [Cypressのカスタムコマンドを用いたVue.jsの効率的なE2Eテスト実装](https://techblog.zozo.com/entry/cypress-e2e-test-for-vuejs)
* [Cypress で html テストレポート (mochawesome) を出力する](https://qiita.com/kobanyan/items/11c67118051c152fdb69)
* [Cypressテストレポート出力でハマった件](https://qiita.com/ryuseiyarou/items/9915e84211b8a9f12321)
* [Cypressを使ったE2EテストをGithubActionsで回して結果をHTMLレポートでまとめる](https://qiita.com/dai_zamurai/items/c034c7644b74b2c61107)

#### reporter
setup
```
npm i mochawesome -D
npm i mochawesome-merge -D
```

cypress.config.js
```
{
  "reporter": "mochawesome",
  "reporterOptions": {
    "overwrite": false,
    "html": false,
    "json": true
  }
}
```
run
```
npx cypress run # mochawesome-report以下に生成
npx mochawesome-merge | Out-File -Encoding Default mochawesome.json # winで実行する場合UTF16になるのでエンコードをUTF-8にする
npx mochawesome-report-generator mochawesome.json 
```
