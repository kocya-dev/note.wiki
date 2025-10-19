### token

> user menu > Settings > Developer Settings > Personal Access Tokens > Fine-granted tokens

- Resource owner: 個人リポジトリ対象ならアカウント、組織リポジトリ対象ならorg名を選択
- Expiration
- Repository Access: internalなど考慮するならselectedで明示的に指定する。allは推奨しない。
- Permission: Repositoriesタブを選択し、[APIごとに必要なPermissionを確認](https://docs.github.com/ja/rest/repos/repos?apiVersion=2022-11-28)して選択する

上記設定後、Generate tokenを実行した後でtokenを保存しておく


