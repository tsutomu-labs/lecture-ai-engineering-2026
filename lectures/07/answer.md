# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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
- STEP 4 の `cloudfront_distribution_id`：EAV21JUF0GWCQ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
 Bedrock response: {"output": {"message": {"content": [{"text": "AIエンジニアリングは、人工知能（AI）技術を開発、設計、実装、および維持するための専門的なアプローチとプロセスを指します。データ処理、機械学習アルゴリズム、モデル構築などの技術を組み合わせ、実用的なAIアプリケーションを作成します。エンジニアリングの原則を用いて、効率的で信頼性の高いAIシステムを構築することが目標です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 97, "totalTokens": 112, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
 REPORT RequestId: 42dee76d-c617-4972-9eeb-3438e3e69a49 Duration: 997.09 ms Billed Duration: 998 ms Memory Size: 128 MB Max Memory Used: 90 MB
```

- 気づき・疑問：
適用前に plan を読むことで、何が作られるかを確認できた。ログインしない呼び出しは 401 で拒否され、ログではトークン数と実行時間を確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習で初回デプロイを行い、ログイン、回答、未ログイン時の拒否（401）、Lambda のログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- 動作：2026-12-12 23:55（JST）に質問し、回答を確認。モデルは us.amazon.nova-lite-v1:0、入力 15・出力 97 トークン、実行時間 997.09 ms、最大メモリ 90 MB。
- 公開範囲：画面の URL は知っていれば誰でも開けるが、ログインできるのは allowed_emails のアドレスだけ。画面からのサインアップは不可。API はインターネットから到達できるが、ログインのトークンがないと 401 となり、回答を得られない。
- 構成（terraform state list で確認）：CDN＝aws_cloudfront_distribution.website、画面ファイル＝aws_s3_bucket.website、認証＝aws_cognito_user_pool.chatbot、API の入口＝API Gateway（chatbot、ステージ prod）、処理＝aws_lambda_function.chat、回答生成＝Bedrock（Nova Lite、権限は aws_iam_role_policy.chat_lambda_bedrock）、ログ＝aws_cloudwatch_log_group.chat_lambda。ほかに state 保存用の S3 バケット。
- 月額試算（推論のみ）：利用者100人×1日10回×20日＝月20,000回、1回あたり入力15・出力97トークンと仮定。入力 300,000×$0.06/100万＝$0.018、出力 1,940,000×$0.24/100万＝$0.466、合計 約$0.48/月。会話の履歴で入力が平均500トークンに増えると約$1.07/月。Lambda などの料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の案内と記録の文章の下書きに Claude を使った。コマンドの実行と、plan、apply、ログイン、curl、ログの結果は自分で確認した。
- 気づき・疑問：推論費用は出力トークンの割合が大きい。会話が長くなると入力も増えるため、履歴の扱いが費用に影響する。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
