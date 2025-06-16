# Prompt例

<details>

<summary>例1</summary>

```
このリポジトリGithub actionsのカスタムアクションです。
設定ファイルを元に、PRやIssue発行の内容を検知してTeamsに通知を送信する機能を持っています。

## 要求

現在変更があったファイルを通知する機能があります。
これを特定の拡張子だけ通知するフィルタリング機能を搭載してください。

## 仕様

- フィルタリングの仕様は、actionsのconfigパラメータで指定されたパスにあるconfigファイルで受け取ります。
configファイルの例は"notify-config.json"を参考にしてください。
  - フィルタを有効にするかどうかは、configのfilter.extensionパラメータに指定された拡張子の配列を参照します。
  - パラメータが指定されていない、もしくは空の配列の場合はフィルタリングしません
  - パラメータが指定されており、拡張子の配列が指定されていれば、指定された拡張子だけを変更対象として通知します。
  - 通知する変更ファイルはcontents.jsのgenerateChangedFilesStringメソッドで受け取り、表示可能な数や形式に変換しています。
    フィルタリングするならばこのメソッドで実行してください。

## 完成基準

- フィルタリングが正しく動作するかをgenerateChangedFilesStringに対する入出力を使ったテストを実装し、テストがパスすること
- configファイルに filter.extensionパラメータを指定した時にフィルタが有効になること
- linterが正常に実行完了すること
- フォーマッタが実行され正常に完了すること

## その他

- テストの実行: npm run test
- liinter実行: npm run lint
- フォーマッタ実行: format:write

```
* 補足
  * リポジトリ内の内容を見て、npm run all でデプロイに必要な処理まで実施してくれている。
PR発行指示を与えなかったために、コミットもせず中断した。
* 追加
```
このままコミットとPull Requestの発行もできたらお願いします。
現在この環境はfolkされたリポジトリです。
Pull Requestの発行先はfolk元ではなく、forkした後のリポジトリにお願いします。
```
MCPサーバーがあればMCPサーバー、なければgithub cliを使おうとしていた。
</details>

<details>

<summary>例2</summary>

```
このリポジトリGithub actionsのカスタムアクションです。
設定ファイルを元に、PRやIssue発行の内容を検知してTeamsに通知を送信する機能を持っています。

## 要求

現在変更があったファイルを通知する機能があります。
mkdocsなど、markdownから静的サイトを生成するフレームワークなどを利用してgithub pagesで公開する際、
ページを構成するファイル(*.md) などが変更された場合はTeamsのメッセージ上ではリンクとして扱います。

## 仕様

- ファイル変更をリンクに変換する仕様は、actionsのconfigパラメータで指定されたパスにあるconfigファイルで受け取ります。
configファイルの例は"notify-config.json"を参考にしてください。
- 追加されるパラメータとその役割
  - mkdocs.baseUrl
    - URLが指定されると、ファイル変更通知をリンクにします
  - mkdocs.rootDir
    - mkdocsで静的サイトを生成するファイルを格納するディレクトリを指定します
  - 変更ファイルをリンクにする際の仕様
    - 変更ファイルを表示文字列{displayPath}として、リンク先を{linkUrl}とすると、
    Teamsに通知する文字列はmarkdownのため {displayPath}で表現できます
    - linkUrlは、{config.mkdocs.baseUrl}/変更されたmarkdownファイルパスから拡張子と{config.mkdocs.rootDir}を除いたパス
      - 変更されたファイルパスのセパレータは`\`が使用されますが、URLに変換する際はセパレータを`/`にしてください
      - e.g.
        - baseUrl = https://hogehge
        - rootDir = docs
        - 変更されたmarkdownファイルパス = docs/test/sample.md
        - linkUrl = https://hogehge/test/sample
- 関連する処理
  - 通知する変更ファイルはcontents.jsのgenerateChangedFilesStringメソッドで受け取り、表示可能な数や形式に変換しています。

## 完成基準

- リンクの生成が仕様通りに生成され、テストがパスすること
- configファイルに mkdocs.baseUrlとmkdocs.rootDirパラメータを指定した時に変更ファイルパスがurlへのリンクを持った文字列に変換されること
- linterが正常に実行完了すること
- フォーマッタが実行され正常に完了すること

## その他

- テストの実行: npm run test
- liinter実行: npm run lint
- フォーマッタ実行: format:write
```

</details>