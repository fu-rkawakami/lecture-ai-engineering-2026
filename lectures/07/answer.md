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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E13K8XAXJKK546"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
∂2026-12-07T00:15:22.851000+00:00 2026/12/07/[$LATEST]aa7db2989ccc473b81bdf03aea398233 Using model: us.amazon.nova-lite-v1:0
2026-12-07T00:15:23.904000+00:00 2026/12/07/[$LATEST]aa7db2989ccc473b81bdf03aea398233 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私はリアルタイムの情報にアクセスできないため、今日の天気はわかりません。天気予報をご確認いただくか、お住まいの地域の気象情報をお伝えいただければ、それに応じた情報を提供できるかもしれません。天気予報は携帯電話やインターネットを通じて簡単に確認できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 76, "totalTokens": 83, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T00:15:23.910000+00:00 2026/12/07/[$LATEST]aa7db2989ccc473b81bdf03aea398233 REPORT RequestId: 2e949742-8120-4397-be3a-741814822562    Duration: 3086.82 ms    Billed Duration: 3491 ms  Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 404.16 ms
```

- 気づき・疑問：Terraform で AWS の構成をコードにすることで、設定内容を確認しやすくなり、同じ構成を再現しやすくなった。他方で、実際のデプロイでは、AWSの認証、画面のビルド、planの確認、applyと順に進める必要があった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：ploblem.mdの例に従って、基礎・実装・発展1・発展2を順に試した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

動作
| 項目 | ログから分かること |
|---|---|
| 応答時刻 | 2026年12月7日 09:15:23.904（日本時間） |
| モデル | Amazon Nova Lite（`us.amazon.nova-lite-v1:0`） |
| 入力トークン数 | 7 |
| 出力トークン数 | 76 |
| 合計トークン数 | 83 |
| Lambda の実行時間 | 3,086.82 ms（約3.09秒） |
| Lambda の課金対象時間 | 3,491 ms |

公開範囲
- 画面のURL：URLを知っていれば誰でもログイン画面を開ける。その先のWEBアプリケーションを動かすにはログインが必要。
- API：有効なCognitoの認証トークンが必要。ターミナルからトークンを付けずに呼び出すと、API Gatewayが401を返した。
- サインアップ：サインアップは無効で、allowed_emailsに登録された利用者だけがサインインできる。

構成
| 役割 | AWS サービス | リソース・設定 |
|---|---|---|
| 画面の配信 | CloudFront | `aws_cloudfront_distribution.website` |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website` |
| ログイン・利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot` |
| 質問を受け付ける API | API Gateway | `aws_api_gateway_rest_api.chatbot` |
| 質問を処理してモデルを呼ぶ | Lambda | `aws_lambda_function.chat` |
| 回答を生成する | BedrockのNova Lite | Lambdaの `MODEL_ID` で指定 |
| 実行ログを保存する | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

月額試算
StandardティアにおけるAmazon Nova Liteの、今回呼び出し元のus-east-1の単価は
100万トークンあたり入力0.06USD、出力0.24USDであった。
講義の例どおり月2万回と仮定し、ログで測った入力7・出力76トークンを1回分として計算
20,000 × (7 × 0.06 + 76 × 0.24) ÷ 1,000,000 = 0.3732 USD
以上のことから、Bedrockの推論料金は月約0.37USDと試算される。

- AI ツールを使った箇所と、自分で確かめた範囲：\
AI ツールを使った箇所：VSCodeでの進め方、AWSの各サービスの役割、ログの読み方を相談した。\
自分で確かめた範囲：Terraformでデプロイし、ログイン後に画面から質問すると回答が返ることと、認証情報なしでAPIを呼ぶと401が返ることを確認した。ログでは、使用モデル、入出力トークン数、Lambdaの実行時間を確認した。
- 気づき・疑問：\
今回の質問は入力7トークン、出力76トークンだった。出力の単価は入力の4倍なので、この1回の推論料金の約98％が出力分だった。一方、過去の講義で習った通り会話を続けると過去のやり取りも入力に含まれ、キャッシュ利用で金額も変わってくる。今回は1回分のログをもとに試算したので、何往復か会話を続けた場合に、入力トークン数と費用がどの程度増えるか気になった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：\
同じ質問に対する回答内容と入出力トークン数を比較するため、`terraform.tfvars`の`model_id`を`us.amazon.nova-lite-v1:0`から、教材で例示されていた`us.amazon.nova-micro-v1:0`に変更した。
- plan の差分（最後の行と、変わるリソース）：
```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```
- 変更の前後の結果（同じ質問での違い）：「今日の天気は」という質問を行った。Nova Liteはリアルタイムの天気情報にアクセスできないと説明した。Nova Microは場所の指定を促し、天気予報アプリやウェブ検索など、確認方法を具体的に挙げた。今回の試行では、Microの出力トークン数は Lite の約2.3倍だった。
- 戻し方と、戻した結果：\
  `terraform.tfvars` の `model_id` を Nova Micro から Nova Lite（`us.amazon.nova-lite-v1:0`）に戻した。`terraform plan` で Lambda の環境変数 `MODEL_ID` の変更を確認し、`terraform apply day7.tfplan` を実行した。適用結果は `0 added, 1 changed, 0 destroyed` で、出力の `model_id` も Nova Lite に戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：\
  GoogleのGemini API（`generativelanguage.googleapis.com`）に接続し、`gemini-3.5-flash-lite`を使った。
- API の仕様（認証・リクエストとレスポンスの形）：\
  `x-goog-api-key`ヘッダーで認証し、`generateContent`にJSONをPOSTする。質問と会話履歴は`contents`に入れ、各発言は`role`と`parts`で表す。アプリの`assistant`は、Geminiに送る際に`model`に変換した。回答文は`candidates[0].content.parts`、トークン数は`usageMetadata`から取得した。
- API キーの渡し方：\
  `.env`の`GEMINI_API_KEY`をAWS Secrets Managerの`simplechat/gemini-api-key`に登録した。TerraformからLambdaにシークレットのARNを渡し、Lambdaが実行時に`GetSecretValue`でキーを取得する構成にした。
- 観測した失敗と、その原因・修正の根拠：\
  手元の`curl`ではGemini APIから`HTTP 200`が返った。デプロイ時には`terraform apply`が`No valid credential sources found`で止まった。S3にあるTerraformのstateにアクセスする段階で認証に失敗していたため、`AWS_PROFILE`で講座のSSOプロファイルを指定し、`aws sts get-caller-identity`で認証を確認する手順を取った。再デプロイ後は、CloudWatch LogsでLambdaがGeminiから応答を取得したことを確認した。
- 動作の結果（Lambda のログなど）：

| 12月9日の回答時刻（JST） | 入力トークン | 出力トークン | 合計 | Lambda 実行時間 |
|---|---:|---:|---:|---:|
| 08:57:43 | 4 | 39 | 43 | 3,117.30 ms |
| 08:57:54 | 48 | 105 | 153 | 746.71 ms |

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：\
  `Plan: 0 to add, 1 to change, 1 to destroy.`\
  `Using model: us.amazon.nova-lite-v1:0`

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - 会話履歴を空にして「Terraform の plan と apply の違いを、具体例を1つ添えて3文で説明してください。」と質問する。
  - `live` を30回呼び出し、Green が3件未満なら試行を追加する。
  - Green のエラーが0件で、回答が `plan` と `apply` の両方の役割を説明し、コールドスタートを除いた Lambda 実行時間の中央値が Blue の2倍以内なら、全体を切り替える。
- 2-1 Green の変更：\
  - `terraform.tfvars`の`model_id`をNova LiteからNova Microに変更した。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化 `Plan: 3 to add, 3 to change, 2 to destroy.`
  - カナリア `Plan: 0 to add, 2 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

| バージョン | 呼び出し回数 | コールドスタートを除いた件数 | Lambda 実行時間の中央値 |
|---|---:|---:|---:|
| Blue `1` | 27 | 26 | 1.124 秒 |
| Green `2` | 3 | 2 | 0.834 秒 |

ログのエラーは0件だった。Greenは3件ともplanとapplyの役割を説明し、EC2の例を挙げていた。形式面では1件が4文で、実行時間の中央値は Blueの約0.74倍だった。

- 2-1 切り替えたか、切り戻したか、その理由：\
事前に決めた基準を満たしたため、全体をGreenに切り替えた。切り替え後にliveを30回呼び出し、すべてバージョン2が実行されたことを確認した。
- 2-1 切り戻しにかかった時間：\
切り戻しを試してみた所、設定を1か所変更し、保存済みのBlueにすぐ戻せた
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：\
AWS CLIでliveを2に変更すると、planに2 → 1の差分が出た。Terraformの設定を基準とし、planを適用してAWS側を1にそろえた
- 2-2 使った AI と、指示（貼り付け）：
 - 使用した AI は Codex（GPT-6.2 Sol）。指示内容は例文を流用。
 - 会話で、Nova Liteの`maxTokens`を`16`にしたGreenに10%を振り分け、エラー・実行時間・回答の途切れを確認する方針を決めた。デプロイ前、カナリア確認後、切り戻しの適用前の3か所で報告を受け、自分が承認した。
- 2-2 ① デプロイの報告と、自分の判断：
 - 実行先は講座用の AWS アカウントと一致していた。Lambdaのコードと`live`の振り分け設定が更新対象で、`Plan: 0 to add, 2 to change, 0 to destroy.`だった。予定した2件の更新だったため、適用を承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：
 - 最初の30回ではGreenが2件だったので、30回追加した。合計60回でBlue`1`が54回、Green`3`が6回、エラーは両方とも0件だった。コールドスタートを除いた実行時間の中央値はBlueが1.083秒、Greenが0.463秒だった。
 - Greenは全6件がHTTP 200を返した。ログでは全件が`stopReason: max_tokens`で、回答は`plan`の説明の途中で切れていた。回答が完結するという基準を満たせなかったため、Blueへの切り戻しを承認した。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - 切り戻しのplanは`Plan: 0 to add, 1 to change, 0 to destroy.`だった。`live`のGreenへの振り分けを外す更新だったため、適用を承認した。`terraform apply`の実測は9.787秒だった。適用後に同じ質問を30回送り、全件がBlue`1`で実行され、エラー0件、全件 `stopReason: end_turn`だった。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - 確認した範囲で、AIの誤りやルールに反した動きは0件だった。2-1では自分でコマンドを実行し、ログを確認した。2-2ではCodexが計画作成・適用・集計を行い、自分は3回の報告を読んで次に進むかを判断した。HTTPステータスや実行時間に加えて、`stopReason`と回答本文を確認することが、今回の切り戻し判断に必要だった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：\
`Destroy complete! Resources: 37 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：\
AWS アカウント : xxxxxxxx\
state バケット : simplechat-tfstate-680913093693-us-east-1\
\
state に管理中のリソースはありません。\
削除するには、バケット名を入力してください: simplechat-tfstate-680913093693-us-east-1\
Versions: 43 件を削除しました。\
DeleteMarkers: 27 件を削除しました。\
バケット simplechat-tfstate-680913093693-us-east-1 を削除しました。\
