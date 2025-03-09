# vitest

## 公式

* [Test API Reference](https://vitest.dev/api/#test-api-reference)
* [Configuring Vitest](https://vitest.dev/config/#configuring-vitest)

## 記事

* [Vitest HTML Reporter + Firebase Hosting + GitHub Actionsでテスト結果を出力したい！](https://zenn.dev/nofi/articles/236f469933739c)
* [Vitest を GitHub Actions 上で実行するときに設定したいオプションや composite action - カバレッジレポート編](https://qiita.com/mziyut/items/ab642c7d9c3efcc9cffd)
* [vi.fnとvi.spyOnの違い](https://scrapbox.io/mrsekut-p/vi.fn%E3%81%A8vi.spyOn%E3%81%AE%E9%81%95%E3%81%84)
* [Jest → Vitest に移行してみた感想・速度の比較など](https://zenn.dev/cside/articles/5417f9b3116e46)
* [VitestのカスタムマッチャでTRPCErrorをテストする](https://zenn.dev/catnose99/scraps/420e060917059f)
* [【Vitest】絶賛開発中のVitestを使ってみる](https://qiita.com/tak001/items/3491758d95bfee2c65bc)
* [Jest本をVitestで試してみる](https://zenn.dev/kazokmr/scraps/05b8d7a1caa919)
* [テストフレームワークをJestからVitest に移管した手順と得た知見](https://qiita.com/itouoti/items/6f03065c68baf4245b2f)
* [Viteベースの高速テスティングフレームワークVitestを使ってみる](https://developer.mamezou-tech.com/blogs/2022/12/28/vitest-intro/)

### 並列化ネタ

* [JestとVitestのisolateについて](https://zenn.dev/cside/articles/5417f9b3116e46)
* [Vitestの並列実行が快適だった](https://pc.atsuhiro-me.net/entry/2022/02/28/163920)

## 差分実行

mainとの差分
```
npx vitest run --changed main
```


## 関連パッケージ

```
@vitest/ui # test reporter
@vitest/coverage-v8 # coverage reporter
```

## その他

[[vitest/テストの前処理、後処理]]

