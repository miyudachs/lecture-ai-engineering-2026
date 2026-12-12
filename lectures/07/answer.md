# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }


```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 
     36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
     c loudfront_distribution_id = "E2ZE43QR4FD21M"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
     HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-05T12:39:09.013000+00:00 2026/12/05/[$LATEST]a5ee815e9e604b08badc08ba455bf18e Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:39:10.927000+00:00 2026/12/05/[$LATEST]a5ee815e9e604b08badc08ba455bf18e Bedrock response: {"output": {"message": {"content": [{"text": "Bedrock は、主に以下のコンテキストで使用される用語です：\n\n1. **コンピューターとソフトウェア**：\n   - **Microsoft Bedrock**：マイクロソフトのクラウドコンピューティングプラットフォーム、Azureの旧名称の一つです。\n   - **Bedrock Edition**：Minecraftのゲームエンジンのバージョンの一つで、主にコンシューマーゲーム機向けに最適化されています。\n\n2. **地質学**：\n   - **Bedrock（基盤岩）**：地球の表面の下に存在する固体の岩層のことです。これは、地表の堆積物や土壌の下に存在し、しばしば地質学的な地盤を形成しています。\n\n3. **ビデオゲーム**：\n   - **Bedrock**：一部のビデオゲームにおいて、地形やマップの基盤部分を指す用語として使用されることがあります。\n\nこれらの用語は、それぞれの分野で異なる意味を持っていますが、共通しているのは「基盤」や「土台」といった意味合いです。具体的な使用状況に応じて、適切な意味を理解することが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 251, "totalTokens": 256, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:39:10.933000+00:00 2026/12/05/[$LATEST]a5ee815e9e604b08badc08ba455bf18e REPORT RequestId: dd44b681-3ab9-462c-90e0-d21af070bacb     Duration: 3744.58 ms     Billed Duration: 4097 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 352.03 ms

```text

```

- 気づき・疑問：
比較的スムーズにチャットボットサインインまで進むことができた。
途中、nano terraform.tfvarの操作方法に迷ってしまった。
ターミナルからサインインするのと、メールにパスワードを送付して、サインインする方法の違いがよく分からない。評価のところで戸惑った。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     動作：時刻2026-12-12T06:59:07.778000+00:00,使ったモデルus.amazon.nova-lite-v1:0,トークン数"usage": {"inputTokens": 2, "outputTokens": 34, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}},実行時間2539.70 ms
     公開範囲：・画面の URL：https://d1mkql9l3t3nbr.cloudfront.net/　・APIhttps://ta0nk9wy33.execute-api.us-east-1.amazonaws.com/prod/chat　・サインアップを、誰が使えるか。terraform.tfvarsに登録したメールアドレスの持ち主　・ログインしないと何ができないか。Bedrock LLM チャットボットが使えない
     構成：構成：「演習で作るアプリ」の表の役割が、どのリソースにあたるか：CloudFront
               CloudFront：画面配信
               S3：画面ファイルの保存
               Cognito：ユーザー認証
               API Gateway：認証トークンの検証とAPIの入口
               Lambda：チャット処理
               Bedrock：LLMによる回答生成
               CloudWatch Logs：ログ保存
     
     月額試算：利用者100人が1日10回、月20日利用すると仮定し、月間質問数を20,000回とした。
          Bedrockは、入力2 tokens、出力34 tokensを1回あたりの利用量とした。
          Amazon Nova Liteの入力単価を$0.06／100万tokens、
          出力単価を$0.24／100万tokensとすると、
          Bedrockの推論費用は$0.1656／月である。

          Lambdaは、128MBで平均2.5397秒実行されると仮定した。
          月間計算量は、

          0.125GB × 2.5397秒 × 20,000回
          = 6,349.25 GB秒

          である。リクエスト料金とコンピューティング料金を合わせ、
          Lambdaは約$0.11／月と試算した。

          API Gatewayは20,000リクエスト／月として計算する。
          CloudFrontは配信データ量とHTTPリクエスト数、
          S3は保存容量とGET/PUTリクエスト数、
          CloudWatch Logsはログ取込量と保存量に基づいて計算する。

          無料利用枠を差し引く前のBedrock、Lambda、API Gatewayの
          合計は、例示単価では約$0.30／月である。
          CloudFront、S3、CloudWatch Logsについては、
          実際の転送量、保存容量、ログ量を確認して加算する。

- AI ツールを使った箇所と、自分で確かめた範囲：月額計算以外は自分で確かめた。
- 気づき・疑問：演習後、宿題の前に一度CodeSpacesを削除してやり直したので、動作確認のコマンド操作でエラーが出るなど、言ったり来たりしながら進めたがなんとか最後まで、確認できた。
同じ操作を4回ぐらい行っているが、チャットボットのログイン時仮パスワードがなかなか届かず、先に進めなかった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルの変更`terraform.tfvars` の `model_id`（`us.amazon.nova-micro-v1:0`）、同じ質問を下ときの回答の違いをみるため
- plan の差分（最後の行と、変わるリソース）：
          Plan: 0 to add, 1 to change, 0 to destroy.
          Changes to Outputs:
          ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
- 変更の前後の結果（同じ質問での違い）：「こんにちは」と質問した結果、前のモデルは、会話の流れがスムーズで違和感が無いが、後のモデルだと、話の内容にやや違和感を感じる順番になっている
          前：こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば、いつでも聞いてくださいね。楽しい一日を過ごしてください！
          後：こんにちは！今日はどんなことを考えているのでしょうか？何かお手伝いできることがあれば、ぜひ教えてください。お元気ですか？

- 戻し方と、戻した結果：
          モデルの変更`terraform.tfvars` の `model_id`（`us.amazon.nova-lite-v1:0`）に戻す
          同じ質問をすると「こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば、遠慮なく聞いてくださいね。」概ね同じ回答が返ってきた。
          Plan: 0 to add, 1 to change, 0 to destroy.
　
          Changes to Outputs:
          ~ model_id                   = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"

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
