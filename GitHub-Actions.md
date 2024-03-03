# 文法

## 条件分岐

jobが複数のneedsを持ち、いずれかしか実施されない場合
`if: !cancelled() && !failure()` がないと実行をスキップされる。


