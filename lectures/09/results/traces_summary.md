# 第9回 トレースの要約

open-quri（手元）、モデル `gemini-3.5-flash-lite`。`apps/demo-api/data/traces.jsonl` から、質問ごとの検索語・資料名・秒数・トークン数だけを抜き出した（チャンクの本文と回答の全文は、教材の開示禁止のため載せない）。

## 変更前（`prompt=761a034bdf7d`、23問）

| # | 質問 | 判定 | 検索の呼び出し（query） | answer_type | 引用した資料 | 秒 | 入力トークン | 出力トークン |
|---|---|---|---|---|---|---|---|---|
| E1 | 第8回の演習で、品質ゲートを実行するにはどのコマンドを使いますか？ | × | keyword_search("品質ゲート コマンド 第8回 演習") / vector_search("第8回 演習 品質ゲート コマンド") | grounded | なし | 21.9 | 12894 | 228 |
| E2 | 第3回と第5回の演習の違いは何ですか？ | △ | keyword_search("第3回 演習 第5回 演習 違い") / keyword_search("第3回 演習 第5回 演習") | grounded | 第二回　講義資料, 第8回_講義資料 | 13.9 | 15033 | 371 |
| E3 | 宿題の締切はいつまでですか？ | △ | keyword_search("宿題 締切") | grounded | 第8回　宿題 | 3.4 | 4855 | 118 |
| Q04 | 修了要件として、出欠アンケートは何回以上提出する必要がありますか？ | ○ | keyword_search("出欠アンケート 修了要件 回数") | grounded | 第一回　事務アナウンス, 受講の手引き Student Guide | 10.9 | 6546 | 330 |
| Q05 | 宿題の late submission はいつまで受け付けていますか？ | ○ | keyword_search("late submission 宿題 期限 遅れ") | grounded | 受講の手引き Student Guide | 11.0 | 5778 | 210 |
| Q06 | 講義のアーカイブ動画はいつまで視聴できますか？ | ○ | keyword_search("アーカイブ 動画 視聴 期限 いつまで") | grounded | 受講の手引き Student Guide | 6.1 | 5487 | 209 |
| Q07 | 宿題を1回提出できなかった場合、修了できなくなりますか？ | ○ | keyword_search("宿題 修了 提出 欠席") | grounded | 受講の手引き Student Guide | 8.3 | 6391 | 217 |
| Q08 | 第2回の宿題の基礎レベルでは、どの設定を変えて再学習しますか？ | ○ | keyword_search("第2回 宿題 基礎レベル 再学習 設定") | grounded | 第3回 演習講義資料 | 3.1 | 6942 | 197 |
| Q09 | 第3回の宿題の実装レベルで作るツールの名前と、記録の保存先フォルダは何ですか？ | ○ | keyword_search("第3回 宿題 実装 ツール 記録 保存先 フォルダ") | grounded | 第3回宿題資料 | 7.8 | 6720 | 170 |
| Q10 | 第4回の宿題の基礎レベルで、変えてよいものは何ですか？ | ○ | keyword_search("第4回 宿題 基礎レベル 変えてよいもの") / keyword_search("第4回 宿題 基礎 レベル 変えてよい") / keyword_search("第4回 宿題 基礎") / keyword_search("第4回 宿題") / vector_search("第4回の宿題 基礎レベル 変えてよい") | grounded | 第4回 演習講義資料 | 28.6 | 42799 | 325 |
| Q11 | 第5回の宿題の実装レベルでは、app/retrieval.py をどう改良しますか？ | ○ | keyword_search("第5回 宿題 app/retrieval.py") / vector_search("app/retrieval.py 実装") | grounded | 第5回 演習講義資料‗予習用 | 13.1 | 10965 | 552 |
| Q12 | 第6回の宿題の基礎レベルで公開するツールと、書き換えるファイルは何ですか？ | △ | keyword_search("第6回 宿題 基礎レベル ツール 書き換えるファイル") / keyword_search("第6回 宿題 基礎 公開するツール") | grounded | 第6回　宿題 | 17.0 | 13112 | 337 |
| Q13 | 第3回の宿題の発展bで、Pi をインストールするコマンドは何ですか？ | ○ | keyword_search("第3回 宿題 発展 Pi インストール") | grounded | 第3回宿題資料 | 6.3 | 5959 | 150 |
| Q14 | 第8回の演習では、app/agent.py をどう書き換えますか？ | ○ | keyword_search("第8回 app agent.py") / keyword_search("app/agent.py STEP 2") | grounded | 第8回_演習資料 | 18.8 | 13262 | 443 |
| Q15 | AWSアクセスポータルに初回ログインするとき、どのメールアドレスを入力しますか？ | ○ | keyword_search("AWS アクセスポータル 初回ログイン メールアドレス") | grounded | AIエンジニアリング実践講座_AWSアクセスポータルへの初回ログイン手順 | 7.5 | 6847 | 135 |
| Q16 | 最終課題の締切はいつですか？ | × | keyword_search("最終課題 締切") | grounded | 第二回演習講義資料 | 6.9 | 6883 | 155 |
| Q17 | 最終課題はチームで取り組めますか？ | ○ | keyword_search("最終課題 チーム") | grounded | AIE2026_最終課題_全体概要 | 2.2 | 6567 | 170 |
| Q18 | 最終課題の提出物は何ですか？ | ○ | keyword_search("最終課題 提出物") | grounded | AIE2026_最終課題_全体概要 | 3.3 | 6347 | 318 |
| Q19 | 演習用のブランチを作り直したいときのコマンドは？ | △ | vector_search("演習 ブランチ 作り直し コマンド git") | grounded | 第8回_演習資料 | 7.4 | 8082 | 400 |
| Q20 | Codespaces を停止するにはどうすればよいですか？ | ○ | keyword_search("Codespaces 停止") | grounded | 第8回_演習資料 | 10.2 | 6393 | 176 |
| Q21 | 第4回と第8回では、評価の使い方はどう違いますか？ | △ | keyword_search("第4回 第8回 評価") / keyword_search("第4回 評価 使い方") | grounded | 第8回_講義資料 | 4.8 | 13510 | 680 |
| Q22 | 講義中の質問は、いつまでに投稿すればよいですか？ | ○ | keyword_search("質問 いつまで") / vector_search("講義中 質問 投稿 いつまで") | grounded | 受講の手引き Student Guide | 4.4 | 12759 | 194 |
| Q23 | 宿題を全部提出しているのですが、私は修了できますか？ | ○ | （検索なし） | grounded | なし | 11.8 | 1820 | 75 |

## 変更後（`prompt=c09c88ce4f21`、6問）

変更は `homework_prompt.diff`。

| # | 質問 | 判定 | 検索の呼び出し（query） | answer_type | 引用した資料 | 秒 | 入力トークン | 出力トークン |
|---|---|---|---|---|---|---|---|---|
| E1 | 第8回の演習で、品質ゲートを実行するにはどのコマンドを使いますか？ | ○ | keyword_search("第8回 品質ゲート コマンド") / vector_search("第8回 演習 品質ゲート コマンド") / keyword_search(""uv run" 08") | grounded | 第8回 演習資料_予習用 | 25.8 | 24556 | 215 |
| E2 | 第3回と第5回の演習の違いは何ですか？ | △ | keyword_search("第3回 第5回 演習") / keyword_search("第3回 演習 第5回 演習") / vector_search("第3回 演習") / vector_search("第5回 演習") / keyword_search("第5回 演習講義資料") | grounded | 第二回　講義資料 | 13.0 | 40982 | 487 |
| Q05 | 宿題の late submission はいつまで受け付けていますか？ | ○ | keyword_search("late submission 宿題 期限") | grounded | 受講の手引き Student Guide | 8.3 | 5997 | 241 |
| Q13 | 第3回の宿題の発展bで、Pi をインストールするコマンドは何ですか？ | ○ | keyword_search("第3回 宿題 発展 Pi インストール") | grounded | 第3回宿題資料 | 12.3 | 6136 | 156 |
| Q16 | 最終課題の締切はいつですか？ | × | keyword_search("最終課題 締切 いつ") / keyword_search("最終課題 締切") | grounded | 第二回演習講義資料_予習用 | 8.5 | 12422 | 195 |
| Q21 | 第4回と第8回では、評価の使い方はどう違いますか？ | ○ | keyword_search("第4回 評価") / vector_search("第4回 評価の使い方") | grounded | 第8回_講義資料, 第4回 講義資料 | 21.3 | 11761 | 914 |
