* [robots.txt の書き方、設定と送信](https://developers.google.com/search/docs/crawling-indexing/robots/create-robots-txt?hl=ja)
* [robots.txtの書き方・設定法（記述例のサンプル付き）](https://mieru-ca.com/blog/how_to_write_robots-txt/)
* [2018 年の tree shaking | Kabuku Developers Blog](https://www.kabuku.co.jp/developers/tree-shaking-in-2018)
* [webpackのTree Shakingを理解して不要なコードがバンドルされるのを防ぐ - Qiita](https://qiita.com/soarflat/items/755bbbcd6eb81bd128c4)
  * [NODE_OPTIONS=–enable-source-mapsを有効化したらLambdaのコールドスタートが1.5秒から5.3秒まで悪化した話](https://dev.classmethod.jp/articles/enable-source-maps-affect-cold-start/)

### cookie

- [CloudFrontのCookie送受信について整理する](https://qiita.com/sousuke_neo/items/379f51f49b53e2995a89)
CDKならoriginRequestPolicyに以下のようなPolicyをあてて特定のものだけを転送したい。
```
    // API 用カスタム Origin Request Policy（特定の Cookie のみ転送）
    const apiOriginRequestPolicy = new cloudfront.OriginRequestPolicy(this, "ApiOriginRequestPolicy", {
      originRequestPolicyName: "sample-edge-auth-api-policy",
      comment: "Forward only accessToken cookie to API origin",
      cookieBehavior: cloudfront.OriginRequestCookieBehavior.allowList("accessToken"),
      headerBehavior: cloudfront.OriginRequestHeaderBehavior.all(),
      queryStringBehavior: cloudfront.OriginRequestQueryStringBehavior.all(),
    });
```
最低限 `accessToken/API 認可トークン, idToken/ユーザー情報トークン, refreshToken/トークン更新用, cognitoUser が必要

- Cookie認証を使用するAPIのローカルデバッグにおいて、最も一般的な問題は「ブラウザがlocalhostからのCookieを受け入れない」、あるいは「フロントエンドとバックエンドのドメイン/ポート違いによりCookieが送信されない」こと
- ローカルデバッグ用Cookie設定（要件）
  - ローカル環境では通常、HTTPSではなくHTTPを使用し、フロントエンドとバックエンドのポートが異なることが多いため、Cookieの設定を調整する必要があります。 
  - SameSite=None の設定: フロントエンド（localhost:3000）とAPI（localhost:5000）のポートが異なる場合、異なるオリジンと見なされます。SameSite=None を設定してクロスサイト（クロスポート）での送信を許可します。
  - Secure フラグの削除（HTTP接続時）: HTTPSを使用していない場合、Secure属性が付いているとCookieは送信されません。開発時はこれを外します。
  - HttpOnly の設定: 本番環境同様のセキュリティをテストするため、JavaScriptからアクセスできないようにHttpOnlyを設定することが推奨されます。 
- [HttpOnly属性が有効なCookieに保存したトークンをAPIGateway認証に使いたい](https://zenn.dev/lilac31/articles/ef7b9cd010afac)
- [Best DX for cookies on localhost](https://dev.to/woovi/best-dx-for-cookies-on-localhost-51bp#:~:text=domain:%20specific%20what%20domain%20can,to%20pay%20as%20they%20like)
- [How to Fix Cookie related issues in Local Development — For Beginners](https://medium.com/@adarshtz313/how-to-fix-cookie-related-issues-in-local-development-for-beginners-365223cde666)