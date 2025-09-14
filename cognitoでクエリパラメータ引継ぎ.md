### 仕組み

1. 認証開始時に/oauth2/authorizeエンドポイントにstateパラメータとして、元のクエリパラメータ（redirect_page=test_viewなど）を含めて送信
2. Cognitoのhosted UIでの認証フロー全体を通して、このstateパラメータが保持される
3. 認証完了後のコールバック時に、同じstateパラメータが返される

### 実装例

```
// 1. 元のクエリパラメータを取得
const urlParams = new URLSearchParams(window.location.search);
const redirectPage = urlParams.get('redirect_page');

// 2. stateパラメータとしてエンコード（JSON形式の場合はbase64エンコードが推奨）
const state = redirectPage ? btoa(JSON.stringify({redirect_page: redirectPage})) : 'default_state';

// 3. Cognitoのauthorizeエンドポイントに送信
const cognitoUrl = `https://your-domain.auth.region.amazoncognito.com/oauth2/authorize?` +
  `response_type=code&` +
  `client_id=your_client_id&` +
  `redirect_uri=https://your-app.com/callback&` +
  `state=${encodeURIComponent(state)}&` +
  `scope=openid`;

window.location.href = cognitoUrl;

// 4. コールバック処理で state を復元
const urlParams = new URLSearchParams(window.location.search);
const returnedState = urlParams.get('state');

if (returnedState) {
  try {
    const decodedState = JSON.parse(atob(returnedState));
    const redirectPage = decodedState.redirect_page;
    
    // 5. 元のクエリパラメータに基づいて適切な画面に遷移
    if (redirectPage === 'test_view') {
      window.location.href = '/test_view';
    }
  } catch (error) {
    console.error('State parameter parsing failed:', error);
  }
}
```

### 重要な注意点
1. URL-encoded JSON形式の制限: AWS Cognitoのドキュメントによると、stateパラメータにURL-encoded JSON文字列は直接設定できません。JSON形式のデータを渡す場合は、base64エンコードしてから設定し、アプリケーション側でデコードする必要があります。
2. CSRF対策: stateパラメータは本来CSRF攻撃を防ぐためのものでもあるため、セキュリティを考慮して適切なランダム値も含めることを推奨します。
3. ログアウト時も同様: /logoutエンドポイントでも同様にstateパラメータを使用可能です。

この方法により、Cognitoのhosted UIを経由しても、元のクエリパラメータ情報を保持して適切な画面に遷移させることができます。

```