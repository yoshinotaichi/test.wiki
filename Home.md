# githubからSlackへ、自動通知を設定する

## できること

issue, prなどの操作があったとき、自動的にSlackにメッセージが飛ぶようにする。

## 手順、やりかた

1. slackとgithubをアプリ連携させる（吉野が実行済み）
2. githubコマンドで、サインインする

`/github signin`

3. githubコマンドで、対象リポジトリを登録する

`/github subscribe yoshinotaichi/test`

4. デフォルトだけでなく、全項目を通知させるには、もう1回コマンド

`/github subscribe yoshinotaichi/test reviews,comments,branches,commits:*`

## リンク、情報源
- [SlackとGitHubを連携してissueコメントやプルリク通知をチャンネルに流す方法（2020）_Qiita]( https://qiita.com/unsoluble_sugar/items/e42ac352400598a24915)

- [APPLE]( https://apple.com )



