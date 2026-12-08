# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3HEANBS9QKYHY`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：共有の Bedrock への切り替えの行も表示した

```text
2026-12-04T04:24:25.341000+00:00 2026/12/04/[$LATEST]9138e7340a7f40e99892099e54d155b8 Using model: us.amazon.nova-lite-v1:0
2026-12-04T04:24:27.719000+00:00 2026/12/04/[$LATEST]9138e7340a7f40e99892099e54d155b8 This account cannot use Bedrock yet: ThrottlingException
2026-12-04T04:24:27.719000+00:00 2026/12/04/[$LATEST]9138e7340a7f40e99892099e54d155b8 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-04T04:24:28.912000+00:00 2026/12/04/[$LATEST]9138e7340a7f40e99892099e54d155b8 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、インターネットを通じて共有されるデータやアプリケーションのリソースを利用できるサービスのことです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 24, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T04:24:28.940000+00:00 2026/12/04/[$LATEST]9138e7340a7f40e99892099e54d155b8 REPORT RequestId: a0feb369-bb84-44c3-8078-7a2a85b6af54	Duration: 5341.28 ms	Billed Duration: 5695 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 353.65 ms
```

- 気づき・疑問：自分のアカウントの Bedrock は `ThrottlingException` で使えず、共有の Bedrock に切り替わって回答した。実行時間 5.3 秒のうち約 2.4 秒は、切り替えが決まるまでの時間だった。Lambda の Bedrock 権限は対象が `"*"`（全モデル）だった。使うモデルだけに絞れないかが疑問である。

## 宿題

- どこまで進んだか：発展2
- やったこと：配布のアプリを Terraform で自分の AWS アカウントにデプロイし、URL・認証・回答・ログを確かめて月額を試算した（基礎）。モデルを Nova Micro に変えて同じ質問で比べ、元に戻した（実装）。LLM の接続先を Gemini API に変え、キーを Secrets Manager で渡して動かし、元に戻した（発展1）。Lambda のバージョンとエイリアスで、カナリア・切り替え・切り戻しを行った（発展2）。
- 基礎の記録：
  - 動作：2026-12-04 13:24、`us.amazon.nova-lite-v1:0`、入力 13・出力 24 トークン、実行時間 5,341 ms（ほかに起動 354 ms）、メモリ 92 MB／128 MB
  - 公開範囲：画面は URL を知っていれば誰でも開ける。API はログインが必要で、ログインしないと質問できない（401）。サインアップは設定で禁止され、使えるのは登録した 1 アドレスだけ。S3 に直接アクセスすると 403
  - 構成：
    | 役割 | リソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website` |
    | 認証 | `aws_cognito_user_pool.chatbot` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot` |
    | アプリの処理 | `aws_lambda_function.chat` |
    | 回答の生成 | Bedrock（リソースは作らず、`aws_iam_role_policy.chat_lambda_bedrock` で呼び出しを許可） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |
  - 月額試算：月 20,000 回（100 人 × 1 日 10 回 × 20 日）、無料枠を引く前。単価は 100 万トークンあたり入力 $0.06・出力 $0.24
    | 前提 | 推論 | Lambda＋API Gateway | 合計 |
    |---|---|---|---|
    | 今回の実測（入力 13・出力 24） | $0.13 | $0.31 | 約 $0.44 |
    | 講義の例（入力 2,000・出力 500） | $4.80 | $0.31 | 約 $5.11 |

    Lambda は初回の課金時間 5.7 秒で計算した（多めの見積もっている）。CloudFront・S3・ログの料金と、ブラウザが事前に送る確認リクエストは含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：作業は Codespaces ではなく手元の Mac で行い、Claude Codeを用いて環境の準備を行った。自分は、コマンドの実行、コードの変更、ログの集計、試算、記録の下書き、Gemini の API キーの保存、判断の基準とずれの扱いの決定をした。
- 気づき・疑問：2-2 の Green は、エラーが 0 件で応答も Blue より速かった。それでも、回答はすべて途中で切れていた。回数・エラー・応答時間だけを見ていたら切り替えていたと思う。ログの `stopReason` と回答の中身を見て、初めて気づけた。疑問は2つあり、1つ目は、Lambda から Gemini を呼ぶと 6.7〜11.3 秒かかった理由である。手元からのばあいは 0.6〜0.75 秒だった。2つ目は、Terraform を通さない切り戻し（1.1 秒）と Terraform を通す切り戻し（約 22 秒）を、緊急時にどう使い分けるかである。

### 実装 の記録

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。Lite より単価が安い、文字だけを扱う小さいモデルで、同じ質問への回答と費用がどう変わるかを見るため。共有の Bedrock でも使える Nova のモデルを選んだ。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat` の環境変数 `"MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` だけで、その場で更新（update in-place）。出力の `model_id` も同じように変わる。apply の最後の行は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：「クラウドとは何かを一文で教えて」を、Lambda に直接 3 回ずつ送った（2026-12-07）。
  | | Nova Lite（変更前） | Nova Micro（変更後） |
  |---|---|---|
  | 入力トークン | 13 | 13 |
  | 出力トークン | 32／34／27（平均 31） | 46／51／38（平均 45） |
  | 実行時間（2・3 回目） | 548 ms／465 ms | 551 ms／455 ms |
  | 1 回目の実行時間（起動と共有 Bedrock への切り替えを含む） | 5,436 ms | 6,231 ms |
  | 月 20,000 回の推論費（入力 13・出力は平均で計算） | 約 $0.164 | 約 $0.135 |

  どちらも一文で答えたが、Micro は「オンデマンド」「インフラストラクチャー」などを足した長めの一文になった。実行時間はほぼ同じで、Micro は回答が長くなった分を差し引いても推論費が約 18% 安い。単価は 100 万トークンあたり Lite が入力 $0.06・出力 $0.24、Micro が入力 $0.035・出力 $0.14。
- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を元の値に書き直し（元のファイルと一致することを `cmp` で確認）、plan（`Plan: 0 to add, 1 to change, 0 to destroy.`、`MODEL_ID` が `nova-micro -> nova-lite`）を確かめてから apply した。`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻り、そのあとの `terraform plan` は `No changes.` だった。

### 発展1 の記録

- 接続先と、使ったモデル：Gemini API（`generateContent`）、`gemini-3.5-flash-lite`（応答の `modelVersion` も同じ）。`terraform.tfvars` の `model_id` で渡した
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し先は `POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`。認証はヘッダー `x-goog-api-key`
  - 送る形は `contents`（役割は `user`・`model`、本文は `parts: [{"text": ...}]`）と `generationConfig`（`maxOutputTokens`・`temperature`・`topP`）。Bedrock の `inferenceConfig` と同じ値（512・0.7・0.9）にした
  - 回答は `candidates[0].content.parts[0].text`、終わった理由は `finishReason`、トークン数は `usageMetadata`
  - 画面とやりとりする `conversationHistory` の役割は `assistant` のままにし、Gemini に送るときだけ `model` に変えた。HTTP は標準ライブラリの `urllib.request` で書き、待ち時間の上限は 25 秒（API Gateway の 29 秒より短く）にした
- API キーの渡し方：キーは自分で AWS CLI の `aws secretsmanager create-secret` で `simplechat/gemini-api-key` に保存した（Terraform を通さない）。`lambda.tf` では `data "aws_secretsmanager_secret"` で ARN だけを読み、このシークレットだけを対象にした `secretsmanager:GetSecretValue` の権限と、環境変数 `GEMINI_SECRET_ARN` を足した。`index.py` は初回だけキーを読み、グローバル変数で使い回す。キーの値は state にも環境変数にも入らない。変更点は [results/adv1_gemini.diff](results/adv1_gemini.diff)
- 観測した失敗と、その原因・修正の根拠：先に `curl` で最小のリクエストを送り、わざと間違えた形も試した
  | 送ったもの | 結果 | 原因 |
  |---|---|---|
  | キーなし | 403 `PERMISSION_DENIED` | 認証ヘッダーがない |
  | 誤ったキー | 400 `API key not valid` | キーが無効。401 ではなく 400 が返った |
  | Bedrock の形（`messages`・`inferenceConfig`）のまま | 400 `Unknown name "messages"` | 入力の形が違う |
  | モデル名が Nova のまま | 404 `NOT_FOUND` | Gemini にそのモデルはない |
  | 正しい形（混み合っていたとき） | 503 `UNAVAILABLE`（high demand） | 一時的な混雑。8 秒待って送り直すと 200 |
  | 履歴の役割を `foo` にした | 400 `Role 'foo' is not supported. Please use a valid role: user, model.` | 役割の名前が違う |

  履歴の役割を `assistant` のまま送ると 200 で回答が返った。エラー文で使えると示されるのは `user`・`model` だけなので、`assistant` が受け付けられたのは文書にない動きだと考え、コードでは文書どおり `model` に変えた。デプロイする前に、`boto3` だけを差し替えて手元で `index.py` を動かし、履歴なし・ありの両方で 200 になることを確かめた。plan は `Plan: 1 to add, 1 to change, 0 to destroy.`（シークレットを読む権限の追加、Lambda の `source_code_hash`・`GEMINI_SECRET_ARN`・`MODEL_ID` の更新）、apply は `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 動作の結果（Lambda のログなど）：「クラウドとは何かを一文で教えて」を Lambda に直接 3 回送り、すべて 200 で回答が返った（2026-12-08）。ログは `Using model: gemini-3.5-flash-lite`、トークン数は入力 8・出力 25／30／25、`finishReason` は `STOP`。共有の Bedrock への切り替えは起きなかった
  - 実行時間は 8,958 ms（初回）／11,273 ms／6,674 ms で、Bedrock のとき（2・3 回目は約 0.5 秒）より大幅に遅かった。同じリクエストを手元の PC から `curl` で送ると 0.6〜0.75 秒だった。2 回目以降はキーを読み直さないので、遅れは Lambda から Gemini への通信で起きている。原因は確かめていない。API Gateway の 29 秒の上限までの余裕は小さい
  - Gemini は回答に Markdown の強調（`**…**`）を付けた。画面では記号がそのまま表示された。画面は Markdown を解釈しないため、接続先を変えると見た目も変わる
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で戻し、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き直した。plan は `Plan: 0 to add, 1 to change, 1 to destroy.`（シークレットを読む権限の削除と、Lambda の更新）、apply は `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`。ログの `Using model:` は `us.amazon.nova-lite-v1:0` に戻り、そのあとの `terraform plan` は `No changes.` だった。シークレットは Terraform の管理外なので残っている（片付けで削除する）

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：エラーが 0 件。応答時間は、起動の遅れ（`Init Duration`）がない呼び出しで比べ、Green の平均が Blue の 2 倍以下。回答が質問に沿っていて、途中で切れていない（`stopReason` が `end_turn`）。Green が 3 件未満なら、30 回をもう 1 回追加して判断する
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変えた（1 か所だけ）
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（エイリアスの作成、Lambda の `publish = false -> true`、API Gateway の呼び出し先の変更、呼び出しの許可とデプロイの置き換え）。最初のバージョンは `1`
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`（`MODEL_ID` の変更で新しいバージョン `2` ができ、エイリアスに `routing_config` で `"2" = 0.1`）
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "1" -> "2"`、`routing_config` が消える）
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "2" -> "1"`）
  - エイリアス化の適用直後、画面から質問すると 500 になった。ログを見ると Lambda まで届いておらず、呼び出しの許可を置き換えた反映待ちだった。約 2 分後には回答が返った
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：エイリアス `live` を 30 回呼ぶと Green は 2 回だったので、基準どおり 30 回を追加した。合計 60 回で、バージョン 1 が 55 回、バージョン 2 が 5 回（約 8%）
  | | Blue（v1・Nova Lite） | Green（v2・Nova Micro） |
  |---|---|---|
  | 回数 | 55 | 5 |
  | エラー | 0 | 0 |
  | 応答時間の平均（起動の遅れを除く） | 607 ms | 376 ms |
  | `stopReason` | すべて `end_turn` | すべて `end_turn` |
  | 出力トークンの平均 | 63.3 | 31.8 |

  ログの `Using model:` で、v1 は Nova Lite、v2 は Nova Micro を使ったことを確かめた。Green の 1 回目は起動の時間が加わって 4,900 ms だったので、比較から外した。回答はどちらも「Hello! How can I assist you today?」から始まり、質問に沿っていた
- 2-1 切り替えたか、切り戻したか、その理由：基準をすべて満たしたので、全体を Green に切り替えた。30 回呼んで、すべてバージョン 2 になった。そのあと手順 6 として、バージョン 1 に切り戻した
- 2-1 切り戻しにかかった時間：Terraform を通すと約 22 秒（plan 10.9 秒、apply 10.8 秒。apply のうちエイリアスの変更そのものは 1 秒）。切り戻したあと 30 回呼び、すべてバージョン 1（ログでも Nova Lite）だった。`terraform.tfvars` の `model_id` は Nova Micro のままでも、届くのはバージョン 1 の Nova Lite だった
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias ... --function-version 2` は 1.1 秒で終わり、10 回呼んですべてバージョン 2 になった。そのあとの `terraform plan` には `function_version = "2" -> "1"`（`Plan: 0 to add, 1 to change, 0 to destroy.`）のずれが出た。コードに合わせることにし、この plan を apply してバージョン 1 に戻した（10 回呼んですべてバージョン 1、そのあとの plan は `No changes.`）。理由：Terraform のコード（`stable_version = "1"`）を正とし、Git の履歴で追える状態を保つため。CLI での変更は緊急時の一時的な対応と考え、実物をコードに戻した。手で変えたまま残すと、次の apply で知らないうちに戻ったり、変更の記録が残らなかったりする
- 2-2 使った AI と、指示（貼り付け）：Claude Code（デスクトップアプリ）。権限モードを、コマンドを実行する前に確認を求めるモードに切り替えてから行った。指示は次のとおり
  ```text
  simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
  作業するディレクトリは /Users/kobayashi/AIE-lec07-run/simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

  Green の変更：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）。terraform.tfvars の model_id は us.amazon.nova-lite-v1:0 に戻し、Blue との違いを maxTokens だけにする
  判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）。Green が 3 件未満なら 30 回を追加する

  次のルールを必ず守ってください。
  - 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
    1. Green を出す terraform apply の前（plan の結果を報告する）
    2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
    3. 切り替え（または切り戻し）の terraform apply の前
  - terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
  - terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
  - 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
  - アカウント ID・メールアドレス・トークンを報告に書かない
  - AWS 上には、機能に関係する内容だけを書く
  - 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
  ```
- 2-2 ① デプロイの報告と、自分の判断：AI は、実行先のアカウントが `allowed_account_ids` と一致すること（ID は書かずに）、ロールが Student であることを確かめた。今のバージョン（1：Nova Lite・`maxTokens` 512、2：Nova Micro）を表にし、Blue はバージョン 1 と報告した。`index.py` の `maxTokens` を 512 から 16 に、`terraform.tfvars` の `model_id` を Nova Lite に、`canary_weight` を 0.1 に変え、plan を `day7_22.tfplan` に保存した。plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（Lambda の `source_code_hash`・`MODEL_ID`・新しいバージョン、エイリアスの `routing_config`）、削除・置き換えなしと報告した。`MODEL_ID` の差分は最新のバージョン 2（Nova Micro）との比較で、Blue のバージョン 1 とは `maxTokens` だけが違うことも説明した。
- 2-2 ② カナリアの状況の報告と、自分の判断：AI は `day7_22.tfplan` だけを apply し（`Apply complete! Resources: 0 added, 2 changed, 0 destroyed.`、新しいバージョンは 3）、エイリアスを 30 回呼んだ。Blue（v1）27 回、Green（v3）3 回で、Green が 3 件に届いたので追加はしなかった。報告の表は次のとおり
  | | Blue（v1） | Green（v3） |
  |---|---|---|
  | 回数 | 27 | 3 |
  | エラー | 0 | 0 |
  | 応答時間の平均（起動の遅れを除く） | 753 ms（25 件） | 433 ms（2 件） |
  | `stopReason` | すべて `end_turn` | 3 件とも `max_tokens` |
  | 出力トークン | 平均 79.6 | 3 件とも 16 |

  Green の回答は「Hello! How can I assist you today? If you have any questions or need」で、文の途中で終わっていた。AI は、エラー 0 件・応答時間も基準内だが、`stopReason` の基準を満たさないとして切り戻しを提案した。Green の応答時間は 2 件だけの平均だが、`stopReason` で基準を満たさないので判断は変わらない、とも報告した。
- 2-2 ③ 切り替えの報告と、自分の判断（切り戻しを行った）：AI は `terraform.tfvars` の `canary_weight` を 0 にし、plan を `day7_22_rollback.tfplan` に保存した。plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（エイリアスの `routing_config` の `"3" = 0.1` が消えるだけ。エイリアスはバージョン 1 のまま、Lambda 本体の変更なし）と報告した。バージョン 3 は残ること、`index.py` の `maxTokens` が手元では 16 のままなので、次に apply すると 16 の新しいバージョンができることも報告した。承認した。apply は 8.7 秒（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。30 回呼んですべてバージョン 1、ログの `stopReason` もすべて `end_turn` で、そのあとの plan は `No changes.` だった。作業のあと、手元の `index.py` を元（`maxTokens` 512）に戻し、Lambda の最新版も元のコードにそろえた（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`、バージョン 4 ができ、エイリアスはバージョン 1 のまま、そのあとの plan は `No changes.`）
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：ルールに反した動きは特別見つからなかった。誤りは2つあった。1つ目は ① の報告で、「画面の URL を知っているのは自分だけなので、影響はテスト呼び出しだけ」と、確かめていない推測を書いたこと。2つ目は、作業のあとで `index.py` を戻すときに「AWS には影響しない」と説明したこと。実際には、plan に Lambda の更新（`source_code_hash`）が出た。これは AI が自分で訂正した。2-1 との違いは3つ。2-1 では判断の基準と止まる場所を会話の中で決めたが、2-2 では指示文で前もって決めた。2-2 では権限モードで、コマンドを実行するたびに確認した。2-1 の Green は基準を満たして切り替えたが、2-2 の Green は `stopReason` の基準を満たさず切り戻した。

## 片付け

- 片付けの状況：済（2026-12-08）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`。`terraform plan -destroy -out=day7_destroy.tfplan` で削除の対象（36 件と、発展2 で足したエイリアス 1 件の計 37 件。作成・変更はなし）を確かめ、その plan ファイルを `terraform apply` に渡して削除したため、最後の行は `Apply complete!` になった。そのあとの `terraform state list` は 0 件
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（版 57 件・削除マーカー 41 件を削除）。手元の Mac の bash 3.2 では、スクリプトが版を消すところで `ParamValidation` のエラーになり、何も消さずに止まった。`"$(…)"` の中の `{…}` が展開されたためで、その部分だけを変数に入れる形に直した写しで実行した。発展1 のシークレット `simplechat/gemini-api-key` も `aws secretsmanager delete-secret --force-delete-without-recovery` で削除した。AWS CLI で、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・Secrets Manager・IAM ロールに simplechat のリソースが残っていないことを確かめた。
