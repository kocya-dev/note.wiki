# GitHub Actions

## Runner Spec

* [Ubuntu24.04](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md)
* [Windows2022](https://github.com/actions/runner-images/blob/main/images/windows/Windows2022-Readme.md)
  * [Winでcomposite actionを利用する際のshell](https://qiita.com/KEINOS/items/ff1bad8fd77bcf4f8428)

## Actions

* mstest/jest/junitなどのtest reporter
  * [dorny/test-reporter](https://github.com/dorny/test-reporter)

## Sample

* [GitHub Actions で .NETプロジェクトのコードカバレッジを計測する](https://zenn.dev/shimat/articles/03ad92427cbed6)

## 文法

### 条件分岐

A -> B or C or D -> Eの場合
Job Eがneeds = [B, C, D]の場合、Eはskipされる。
この場合Eに if: always() を付与すると解決する。
複数needsで実行されないものがあると、needsを満たさないと判断される。

A -> B or C -> D -> Eの場合
job Eがneeds = [A, D]の場合、
Aは完了済みなのでEに直結しないためEの実施条件を満たさずにskipされる。
`if: !cancelled() && !failure()` を付与することで解決するが、何故か。前述の条件と同じか？

## context

### issue

```
context: {
  "payload": {
    "action": "assigned",
    "assignee": {
    },
    "issue": {
      "assignee": {
      },
      "assignees": [
        {
        }
      ],
      "body": "本文1\n本文2", ★
      "html_url": "https://github.com/kocya-dev/custom-action-user-sample/issues/1", ★
      "labels": [ 
        {
          "name": "documentation", ★
        },
        {
          "name": "question",
        }
      ],
      "milestone": {
        "creator": {
        },
        "description": "test mileston",
        "title": "milestone1", ★
      },
      "reactions": {
      },
      "state": "open",
      "sub_issues_summary": {
      },
      "title": "issueテスト", ★
      "user": {
      }
    },
    "repository": {
      "full_name": "kocya-dev/custom-action-user-sample",
      "name": "custom-action-user-sample",
      "owner": {
      },
    },
    "sender": {
    }
  },
  "eventName": "issues",
  "workflow": "Continuous Integration",
  "action": "test-action",
  "actor": "kocya-dev",
  "job": "test-action",
  "runNumber": 3,
  "runId": 13615508602,
}
```