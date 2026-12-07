# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：ELO3MUHW8QTM6
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T04:08:17.939000+00:00 2026/12/07/[$LATEST]6be9b3027f614941add41ca9cc368832 Using model: us.amazon.nova-lite-v1:0
2026-12-07T04:08:23.566000+00:00 2026/12/07/[$LATEST]6be9b3027f614941add41ca9cc368832 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、インターネットを通じて共有されるコンピューターのリソースやサービスの集合体を指します。簡単に言うと、コンピューターやストレージなどのIT資源を、インターネットを通じて提供し、必要な時に必要な分だけ利用できるようにするシステムです。\n\n主な特徴としては以下のようなものがあります：\n\n1. **オンデマンドのサービス**：必要な時に必要な分だけサービスを利用できるため、コストを抑えられます。\n\n2. **柔軟性**：リソースの拡張や縮小が容易で、ビジネスのニーズに合わせて柔軟に対応できます。\n\n3. **どこからでもアクセス**：インターネットに接続さえしていれば、どこからでもサービスを利用できます。\n\n4. **自動更新とメンテナンス**：多くのクラウドサービスは自動的に更新やメンテナンスが行われることが多いため、ユーザーが手動で行う作業が減ります。\n\nクラウドは大きく分けて、IaaS（インフラストラクチャー・アズ・ア・サービス）、PaaS（プラットフォーム・アズ・ア・サービス）、SaaS（ソフトウェア・アズ・ア・サービス）などの形態があります。それぞれが異なるレベルのサービスを提供しています。\n\nこれでクラウドの基本的な概念が分かっていただけたでしょうか。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 277, "totalTokens": 289, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T04:08:23.580000+00:00 2026/12/07/[$LATEST]6be9b3027f614941add41ca9cc368832 REPORT RequestId: cc922e3f-7f3b-4427-a8b2-62506a1d1af0    Duration: 7433.38 ms    Billed Duration: 7787 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 353.12 ms
```

- 気づき・疑問：最初はBedrockを直接呼び出した際にエラーが出たので、アプリが正常に動くのか不安でしたが、実際にデプロイすると回答が返ってきました。また、ログインしていない状態ではAPIを利用できないことや、ログからトークン数や実行時間まで確認できることが分かりました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformを使ってAWS上にチャットアプリをデプロイし、動作や認証、ログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  - 動作：質問に対して正常に回答が返ってきた。使用モデルはus.amazon.nova-lite-v1:0で、入力12トークン、出力277トークン、実行時間は7433.38msだった。
  - 公開範囲：画面のURLにはアクセスできるが、チャットを利用できるのは登録したユーザーのみである。自由にサインアップすることはできず、認証なしでAPIを呼び出すと401が返ることを確認した。また、別ブラウザのInPrivateウィンドウでURLを開き、ログインしていない状態ではチャット画面ではなくログイン画面が表示されることも確認した。
  - 構成：CloudFrontで画面を配信し、S3に画面のファイルを保存する。Cognitoで認証を行い、API Gatewayを経由してLambdaが処理し、Bedrockで回答を生成する。ログはCloudWatch Logsで確認した。
  - 月額試算：100人が1日10回、月20日利用すると仮定した。月20000回の質問に対して、入力12トークン、出力277トークン、100万トークンあたりの単価を入力0.06ドル、出力0.24ドルとして計算した。
    20000 × (12 × 0.06 + 277 × 0.24) / 1000000 = 1.344ドル/月
- AI ツールを使った箇所と、自分で確かめた範囲：AIを使って躓いたときやエラーが出たときに教えてもらった。また、出力結果が長くて個人情報が入ってないと確認できた時に細かい内容確認をAIにお願いした。コマンドの実行やアプリへのログイン、回答、認証エラー、ログの取得は自分で行った。
- 気づき・疑問：今回は短い質問で試算したが、会話を続けた場合にどの程度費用が変わるのかも気になった。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-user_ID-us-east-1 を削除しました。
