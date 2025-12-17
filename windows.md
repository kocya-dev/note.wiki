* 管理者権限でメンテナンス
  * sfc /scannow
  * DISM /Online /Cleanup-Image /RestoreHealth
* [OSごとのデフォルトインストール.NETバージョン](https://learn.microsoft.com/ja-jp/dotnet/framework/get-started/system-requirements#client-operating-systems)
* net userコマンド
  * net user <アカウント名> <パスワード> /add  
    ローカルアカウントの追加。/domainと組み合わせるとドメイン下に追加。
  * net user <アカウント名> <パスワード>  
    ローカルアカウントのパスワード変更
  * net user <アカウント名> /delete  
    ローカルアカウントの削除。/domainと組み合わせるとドメイン下の削除。