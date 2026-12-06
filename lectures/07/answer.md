# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
- STEP 4 の `cloudfront_distribution_id`：`"E2PTOIOFESKVF2"`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401 `
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T16:38:28.455000+00:00 2026/12/06/[$LATEST]f87306df5b2c4265b40f7d5b387b2ee3 Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:38:30.337000+00:00 2026/12/06/[$LATEST]f87306df5b2c4265b40f7d5b387b2ee3 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は最新の天気情報にアクセスする機能がありません。朝の天気については、お住まいの地域の天気予報ウェブサイトやアプリ、またはラジオやテレビの天気予報をご確認ください。以下にいくつかの一般的な方法を紹介します：\n\n1. **天気予報ウェブサイト**\n   - 気象庁（日本の場合）\n   - Weather.com\n   - Yahoo!天気\n   - Googleの天気検索\n\n2. **天気予報アプリ**\n   - ヤフー天気\n   - The Weather Channel\n   - AccuWeather\n   - 気象庁のアプリ\n\n3. **ラジオやテレビ**\n   - 朝のニュース番組\n   - ラジオの天気情報\n\nこれらのリソースを利用すれば、お住まいの地域の詳細な朝の天気予報を得ることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 188, "totalTokens": 195, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:38:30.355000+00:00 2026/12/06/[$LATEST]f87306df5b2c4265b40f7d5b387b2ee3 REPORT RequestId: 332f1910-01ef-4b9a-a43a-131ce9287a08        Duration: 3807.85 ms    Billed Duration: 4150 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 341.80 ms

```

- 気づき・疑問：天気について質問したが返答は得られず、ツール等は実装していないように見受けられた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習のログから各種情報を取得した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 時刻：2026-12-06T16:38
    - 使ったモデル：us.amazon.nova-lite-v1:0
    - トークン数
      - input : 7
      - output : 188
      - total : 195
    - 実行時間(ms)
      - 初回実行時間：341.80
      - 実処理時間：3807.85
      - 課金時間：4150（初回実行時間 + 実処理時間　の切り上げ）
  - 公開範囲：
    - 初期画面のURLは誰でもアクセス可能だが、ログインしない限りチャット画面は使用不可
    - ログインは設定ファイルに指定したメールを持つユーザーのみに限られている
  - 構成：サーバーレスなアプリケーションのため、DB的な表は存在しない
  - 月額試算
    - 演習時のログ結果を基準とする
      - リージョン: us-east-1
      - Lambda: 128 MB (0.125 GB) / Billed Duration 4.15秒
      - 実行回数: 100人 × 10回/日 × 20日 = 20,000回
    - 計算
      - AWS Lambda
        - リクエスト : 20,000回 * ($0.20 / 1,000,000) = $0.004
        - コンピューティング : 20,000回 * 0.125 GB * 4.15秒 * $0.0000166667 = $0.173
        - Lambda 小計 : $0.004 + $0.173 = $0.177
        - → 無料枠適用後 : $0
      - Amazon Bedrock（Nova Lite）
        - 入力トークン（140,000）: $0.008
        - 出力トークン（3,760,000）: $0.902
        - Bedrock 小計 : $0.910
      - 合計 : 約 $0.91
- AI ツールを使った箇所と、自分で確かめた範囲：各時間の意味、費用をAIで確認
- 気づき・疑問：ログの時刻のタイムゾーンはUTCであった

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
