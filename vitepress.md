* [公式：ガイド](https://vitepress.dev/guide/what-is-vitepress)
* [公式：リファレンス](https://vitepress.dev/reference/site-config)

---

* [Claude Codeで爆速開発したツール群をVitePress製のドキュメントサイトで管理する](https://zenn.dev/tomonr1984/articles/b5c854ada235b3)
* [VitePress v1.0 公式リリースにつき簡単にまとめた](https://zenn.dev/rlab/articles/77a702dd61a08a)
* [VitePressとNetlifyでお問い合わせフォーム付きのドキュメントサイトを作ろう](https://zenn.dev/sikkim/articles/290e49ef0289d7#netlify-forms%E3%81%AE%E8%A8%AD%E5%AE%9A)
* [(古い。2021) VitePressを使ったサイトの作り方](https://creators.members.co.jp/2021/09/knowledge_051/)

---

### 環境変数を使う
* [I can't load env variables from import.meta.env or use loadenv in *.paths.js|ts #3849](https://github.com/vuejs/vitepress/issues/3849)
  * [environment variables to be used in vitepress pages #634](https://github.com/vuejs/vitepress/discussions/634#discussioncomment-10108639)

### 相対パス指定時の動作

* markdown内で ./xxx をリンク先に指定すると、同ドメイン下の指定リンクに遷移可。
例えば <domain>/docs 以下をvitepressの静的サイトだとして、 
<domain>/docs/manual 以下を別のvitepressの静的サイトにして行き来は可能か？
※外部リンク扱いにはなっていない。