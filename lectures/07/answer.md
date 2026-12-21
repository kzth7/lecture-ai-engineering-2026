# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： "E3QJXEDAGB4MHI"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
2026-12-06T09:30:48.938000+00:00 2026/12/06/[$LATEST]3b0fe1db947b4e34b9016dbe7f368266 Using model: us.amazon.nova-lite-v1:0
2026-12-06T09:30:53.173000+00:00 2026/12/06/[$LATEST]3b0fe1db947b4e34b9016dbe7f368266 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! Ho
w can I help you today? If you have any questions or need assistance with a topic, feel free to let me know. Whether it's about information, advice, or something else, I'm here to help. If you're looking for recommendations or want to discuss a specific subject, just ask. What would you like to talk about?"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 75, "totalTokens": 76, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T09:30:53.176000+00:00 2026/12/06/[$LATEST]3b0fe1db947b4e34b9016dbe7f368266 REPORT RequestId: b9ac038a-706d-43ec-a24a-9b494bd6ec52	Duration: 5979.33 ms	Billed Duration: 6330 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 350.50 ms
```
- 気づき・疑問：
  - STEP1-5 で `ThrottlingException`（`Too many tokens per day`） が出た。自分のアカウントはまだAWS側で確認が終わっていないものだった。
  - STEP3-2 で `allowed_account_ids` に誤記入してしまったことで、Terraform がエラーで止まることを確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎、実装、発展1
- やったこと： 演習時とは別のブラウザ（Firefox）で公開 URL に再アクセスしてログインし、質問して回答が返ることを確かめた。CLI で Lambda のログを表示して動作を確かめ、`terraform state list` の結果を「演習で作るアプリ」の表の役割に対応づけた。Bedrock の料金ページで Nova Lite の単価を確かめ、推論の月額を試算した。あわせて、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金ページで単価と無料利用枠を確かめ、推論以外の月額も試算した。実装では、`simplechat/lambda/index.py` の `temperature` を 0.7 から 0.1 に変更し、plan で差分（`aws_lambda_function.chat` の `source_code_hash` の更新だけ）を読んでから apply した。同じ質問を変更の前後で 3 回ずつ画面から送って回答を比べ、その後、変更を元に戻して plan と apply をやり直した。発展1 では、LLM の接続先を Bedrock から Gemini API（`gemini-3.5-flash-lite`）に変えた。先に `curl` で最小の 1 リクエストを通し、API キーを Secrets Manager（Terraform の管理外）に保存して、Lambda に最小権限の読み取りを付け、`index.py` を書き換えて plan で差分を読んでから apply した。画面から会話（履歴付き）で質問して回答が返ることをログで確かめ、存在しないモデル名で 404 を起こして原因を確かめてから、元のモデル名に戻した。発展2 に進むため、`index.py`・`lambda.tf`・`model_id` を元に戻し、plan と apply をやり直して、元のモデルで回答が返ることを確かめた。発展2 は時間が足りず取り組めなかったので、ここで AWS のリソースを片付けた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：\
基礎の宿題のために実施した結果を以下にまとめている。動作・公開範囲は演習時とは異なるブラウザFirefox（演習時はBrave）で確かめ、構成は `terraform state list` の結果から、月額試算は料金ページの単価から作成した。
  - 動作: Firefox で質問した 1 回分の Lambda のログ（STEP 5 の手順 7 のコマンドで表示した行。下に貼付）から、次のことを確かめた。
    - 時刻：2026-12-07 00:58:21 UTC（日本時間 09:58:21）
    - 使ったモデル：`us.amazon.nova-lite-v1:0`
    - トークン数：入力 9、出力 74（合計 83）
    - 実行時間：6600.42 ms（`Duration`）。初回起動の 339.98 ms（`Init Duration`）を足した 6941 ms が課金対象（`Billed Duration`）。メモリ使用量は 92 MB / 128 MB
    - 回答は途中で切れていない（`stopReason` が `end_turn`）

    ``` text
    2026-12-07T00:58:21.135000+00:00 2026/12/07/[$LATEST]4b5d0f1d4c6f4f86a4bcefaa386d99e1 Using model: us.amazon.nova-lite-v1:0
    2026-12-07T00:58:25.909000+00:00 2026/12/07/[$LATEST]4b5d0f1d4c6f4f86a4bcefaa386d99e1 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムのデータにアクセスする機能がありません。東京の天気を確認するには、天気予報ウェブサイトやアプリを利用するか、ニュースチャンネルをチェックすることをお勧めします。いくつかの人気のある天気情報サイトには、Yahoo!天気、Weather.com、または日本の気象庁のウェブサイトなどがあります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 74, "totalTokens": 83, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
    2026-12-07T00:58:25.916000+00:00 2026/12/07/[$LATEST]4b5d0f1d4c6f4f86a4bcefaa386d99e1 REPORT RequestId: e8ca702a-f4e0-4c7d-952c-a7ee1c0bac7d	Duration: 6600.42 ms	Billed Duration: 6941 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 339.98 ms

    ```
  - 公開範囲:
    - 画面の URL（CloudFront）：URL を知っていれば誰でも開けるが、表示されるのはログイン画面まで。ログインできるのは `terraform.tfvars` の `allowed_emails` に書いたアドレスだけ。
    - API：Cognito でログインして得たトークンを付けた要求だけが通る。
    - サインアップ：誰もできない（Cognito の設定 `allow_admin_create_user_only = true` で、利用者自身によるアカウント作成を禁止。画面にも Create Account タブがない）。`allowed_emails` のユーザーは、Terraform（`aws_cognito_user.allowed`）が作り、仮パスワードの招待メールが届く。
    - ログインしないとできないこと：質問の送信と回答の取得（API の呼び出し）。ログインせずに（トークンなしで）curl で API を呼ぶと `HTTP/2 401` が返った（演習の STEP 5 で確認）。
  - 構成:\
    `terraform state list` の結果を、「演習で作るアプリ」の表の役割に対応づけた（`data.` で始まるものは下に別記）。

    | 役割 | AWS のサービス | リソース（`terraform state list` の結果） | 数 |
    |---|---|---|---|
    | 画面の配信（CDN） | Amazon CloudFront | `aws_cloudfront_distribution.website`（配信本体）、`aws_cloudfront_origin_access_control.website`（CloudFront が S3 を読むための設定） | 2 |
    | 画面ファイルの保存 | Amazon S3 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`（一般公開の禁止）、`aws_s3_bucket_policy.website`（CloudFront からの読み取りだけ許可）、`aws_s3_bucket_cors_configuration.website`、画面ファイルの `aws_s3_object.index_html`・`aws_s3_object.config_js`・`aws_s3_object.frontend["assets/index-[MASK].css"]`、`aws_s3_object.frontend["assets/index-[MASK].js"]`（cssとjsの`[MASK]`部分は具体的な値を避けるための表記） | 8 |
    | 利用者の認証 | Amazon Cognito | `aws_cognito_user_pool.chatbot`（ユーザープール）、`aws_cognito_user_pool_client.chatbot`（画面が使うクライアント）、`aws_cognito_user.allowed[0]`（`allowed_emails` のユーザー） | 3 |
    | API の入口 | Amazon API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`・`aws_api_gateway_integration.chat_post`（`POST /chat` を Lambda につなぐ）、`aws_api_gateway_authorizer.cognito`（Cognito のトークンを検証）、`aws_api_gateway_method.options`・`aws_api_gateway_integration.options`・`aws_api_gateway_method_response.options`・`aws_api_gateway_integration_response.options`（CORS の事前確認。各 `root`・`chat` の 2 件）、`aws_api_gateway_gateway_response.cors`（`DEFAULT_4XX`・`DEFAULT_5XX` の 2 件）、`aws_api_gateway_deployment.chatbot`・`aws_api_gateway_stage.prod`（API の公開）、`aws_lambda_permission.api_gateway`（API Gateway が Lambda を呼ぶ許可） | 18 |
    | アプリの処理 | AWS Lambda（Python） | `aws_lambda_function.chat`、`aws_iam_role.chat_lambda`（Lambda の実行ロール） | 2 |
    | 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | Bedrock 自体のリソースは作らない。`aws_iam_role_policy.chat_lambda_bedrock`（Bedrock を呼び出す権限）。モデル ID は `aws_lambda_function.chat` の環境変数 `MODEL_ID` | 1 |
    | ログ | Amazon CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`（ロググループと保持期間）、`aws_iam_role_policy_attachment.chat_lambda_basic`（ログを書き込む権限） | 2 |
    | 合計 | | apply の `Resources: 36 added` と一致 | 36 |

    `data.` で始まる 8 件は、新しく作るものではなく、既存の情報を読み取るもの（データソース）。`data.archive_file.chat_lambda`（`index.py` を zip にまとめる）、`data.aws_iam_policy_document.*`（権限の文書を組み立てる。3 件）、`data.aws_cloudfront_cache_policy.caching_optimized`・`data.aws_cloudfront_response_headers_policy.security_headers`（AWS が用意したキャッシュ・セキュリティヘッダーの設定を参照）、`data.aws_caller_identity.current`・`data.aws_region.current`（実行先のアカウント ID・リージョンの取得）。

  - 月額試算:
    1. 1 か月の質問数を仮定: 利用者 100 人 × 1 日 20 回 × 20 日 = 40,000 回
    2. 1 回あたりの入力・出力のトークン数: 入力 9、出力 74（前の会話のない、短い質問 1 回の値。会話を続けると、それまでの会話も入力に含まれるため、入力は増える）
    3. 使ったモデル（`us.amazon.nova-lite-v1:0`）の入力・出力の単価: 入力 $0.06/1Mトークン、出力 $0.24/1Mトークン（US East (N. Virginia)・Standard（On-Demand）の単価。出典 https://aws.amazon.com/bedrock/pricing/ 、確認日 2026-12-07）
    4. 推論の月額: 40,000 回 ×（9 × $0.06/1M ＋ 74 × $0.24/1M）= 40,000 × $0.0000183 = $0.732 ≒ **$0.73/月**（内訳：入力 0.36M トークン × $0.06 = $0.0216、出力 2.96M トークン × $0.24 = $0.7104）
    5. 推論以外の料金（無料利用枠を引く前、US East (N. Virginia)）:\
       使用量は手順 1 の仮定（利用者 100 人、40,000 回／月）から次のように置いた。画面の表示は 1 人 1 日 1 回で 2,000 回／月（1 回 4 ファイル、圧縮後 約 0.25 MB。`frontend/build` の実測から）。Lambda の課金時間は 1 回 6,941 ms（「動作」のログの `Billed Duration`。初回起動を含むので多めの値）、メモリ 128 MB。ログは 1 回 約 2 KB、API の応答は 1 回 約 1 KB（どちらも仮定）。

       | サービス | 使用量（月） | 単価 | 月額 |
       |---|---|---|---|
       | Lambda | 40,000 回、40,000 × 6.941 秒 × 0.125 GB = 34,705 GB-秒 | 実行時間 $0.0000166667/GB-秒（x86）、リクエスト $0.20/1M 回 | $0.578 ＋ $0.008 ≒ $0.59 |
       | API Gateway（REST） | POST 40,000 回 ＋ 事前確認の OPTIONS 最大 40,000 回、応答の転送 約 0.04 GB | $3.50/1M 回、転送 $0.09/GB | $0.14〜$0.28 ＋ $0.003 ≒ $0.14〜$0.28 |
       | CloudFront | 転送 約 0.46 GB（2,000 回 × 約 0.25 MB）、HTTPS リクエスト 8,000 回 | 転送 $0.085/GB（米国。無料の最初の 1 TB の次の段階）、HTTPS $0.0100/10,000 回 | $0.039 ＋ $0.008 ≒ $0.05 |
       | S3 | 保存 約 1.1 MB、GET 最大 8,000 回（CloudFront のキャッシュに当たらない場合の上限）。S3 から CloudFront への転送は無料 | 保存 $0.023/GB-月、GET $0.0004/1,000 回 | ≒ $0.003 |
       | CloudWatch Logs | 取り込み 約 0.076 GB（40,000 回 × 約 2 KB）、保存は 7 日で削除 | 取り込み $0.50/GB（Lambda のログの段階料金の最初の段階）、保存 $0.03/GB-月 | ≒ $0.04 |
       | 小計（5 サービス） | | | ≒ $0.82〜$0.96 |
       | 推論（手順 4） | | | $0.73 |
       | 合計 | | | ≒ **$1.56〜$1.70/月** |

       - 幅は、ブラウザが質問ごとに送る事前確認（OPTIONS）を数えるかどうかの差。API に事前確認の結果を覚えさせる設定（`Access-Control-Max-Age`）がないため、毎回送られる場合を上限とした。
       - Lambda の課金時間の大半は、Bedrock の回答待ち。
       - 参考（課題文の一覧外）：Cognito も課金対象。新しいユーザープールの既定は Essentials で $0.015/MAU。100 人なら $1.50/月（含めると合計 約 $3.06〜$3.20/月）。
       - state 用の S3 バケットや、デプロイ時の S3 への書き込みは、ごく少量のため含めていない。
       - 単価の出典（2026-12-07 に確認）：
         - Lambda https://aws.amazon.com/lambda/pricing/
         - API Gateway https://aws.amazon.com/api-gateway/pricing/
         - CloudFront https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/
         - S3（保存・GET） https://aws.amazon.com/s3/pricing/
         - CloudWatch Logs https://aws.amazon.com/cloudwatch/pricing/ 、 https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-cloudwatch-tiered-pricing-additional-destinations-aws-lambda-logs/
         - Cognito https://aws.amazon.com/cognito/pricing/
    6. 無料利用枠の条件（別に確認）:

       | サービス | 無料利用枠 | 期限 | 5. の使用量 |
       |---|---|---|---|
       | Lambda | 毎月 1M リクエスト ＋ 400,000 GB-秒 | なし | 収まる |
       | API Gateway | REST API の呼び出し 毎月 1M 回 | AWS への登録から 12 か月（新規の顧客のみ） | 枠が使えれば収まる |
       | CloudFront | 毎月 1 TB の転送 ＋ 10M リクエスト（"Always Free"） | なし | 収まる |
       | S3 | 料金ページには、新規アカウントのクレジット制の記載のみ（従来の 12 か月の無料枠の量は記載なし） | — | — |
       | CloudWatch Logs | 毎月 5 GB（取り込み・保存・Logs Insights の検索の合計） | なし | 収まる |
       | Cognito（参考） | 毎月 10,000 MAU（Lite・Essentials。アカウント単位または AWS Organization 単位） | なし | 収まる（Organization 単位の場合は、受講者全体で共有の可能性） |

       - 各サービスの無料利用枠は、5. の「単価の出典」の料金ページで確認。
       - 2025-07-15 以降の新規アカウントは、最大 $200 のクレジット制（Free plan は 6 か月）。30 以上のサービスの "Always free" は、Free plan・Paid plan のどちらでも使える（https://aws.amazon.com/free/ 、https://aws.amazon.com/free/free-tier-faqs/ ）。
       - 演習のアカウントは「今年度に作ったアカウント」（problem.md の STEP 1）なので、新しい制度の対象と考えられる。ただし、12 か月の無料枠（API Gateway）が使えるか、AWS Organizations のメンバーアカウントでどう扱われるかは、料金ページと FAQ に記載がなく未確認。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所:\
    AIツールは自身で契約利用しているClaude Code。
    - AWS利用上の不明な点やログ等の確認のためのAWSページの調査等
    - 「基礎の記録 構成」の対応表の作成
    - 「基礎の記録 月額試算」の手順 4 の計算と記入
    - 「基礎の記録 月額試算」の 5・6（推論以外の料金と無料利用枠）の調査・計算・記入（Web 検索と、料金ページの Web 取得を使用）
    - answer.mdへの記入補助および記入結果の確認・修正
    - 実装：変更箇所と質問の選び方の相談（`temperature` を変える案、0.1 にする案、質問の内容）、`topP` の働きの説明、画面の「会話をクリア」が履歴を消すことのソースでの確認、変更後の `index.py` の差分の確認、変更前後の結果の表と読み取れることの作成、「戻し方と、戻した結果」の記入
    - 発展1：Bedrock と Gemini API の違いの対応表の作成、`index.py`・`lambda.tf` の変更案の作成と適用（差分を先に見て承認）、`lambda.tf` の `data` と `resource` の違い・Terraform と AWS の役割の説明、plan の差分の読み取り、404 を起こす実験の提案、ログの読み取り、「発展1 の記録」の記入、戻し方（コミット済みの変更の戻し）の確認と、`git restore` の実行
    - 片付け：手順の提示（実行するブランチの確認、削除の件数と基礎の記録の照合、削除を止める設定の有無の確認、残りを確かめる CLI コマンド）、「片付け」欄の記入
  - 自分で確かめた範囲:
    - CLIコマンドでの出力結果
    - AIツールで調査したAWSページのログや価格表等の確認
    - chatのWebページでの動作確認
    - AIツールで作成させた「基礎の記録 構成」の対応表の確認
    - AIツールで作成させた「基礎の記録 月額試算」4の検算
    - AIツールで作成させた「基礎の記録 月額試算」5・6 の単価・無料利用枠を、各料金ページの表で確認
    - terraformのsrcの気になった部分だけ一部確認
    - 実装：`index.py` の変更、plan・apply・戻しの実行、plan の差分の確認、画面での質問（変更前後 3 回ずつ）、Lambda のログの取得、戻したあとのログで `"temperature": 0.7` と回答の中身の確認
    - 発展1：`curl` での API の疎通確認、Secrets Manager へのシークレットの作成、`python3 -m py_compile` での `index.py` の構文確認、plan の確認（`1 to add, 1 to change, 0 to destroy`、destroy・replace なし）と apply、画面での質問（同じ会話で 2 回）とログの確認（`Using model`、`usageMetadata`、`finishReason`）、存在しないモデル名での 404 の実験と、元のモデル名での復旧の確認、発展1 を元に戻したあとの plan（`0 to add, 1 to change, 1 to destroy`）の確認と apply、画面での質問とログ（`Using model: us.amazon.nova-lite-v1:0`）の確認
    - 片付け：`terraform plan`・`terraform plan -destroy`・`terraform destroy`・`delete-state-bucket.sh` の実行と出力の確認、CLI での各サービスの一覧が空であることの確認
- 気づき・疑問：
  - AWSでの実装が初めてだったので、Claude Code に問い合わせながら作業しないと検索だけで多くの時間を費やし、まともに演習ができなかったと思う。
  - terraform は少し勉強していたことがあるため、srcの書式やコマンド実行の流れはわかっていたが、アプリ実装が初めてだったので、srcを見ながらこんなにたくさんのことを設定する必要があるのかと思った。書式自体はシンプルなので、アプリ作成に必要な設定項目の調査に時間コストがかかるのだろうと思った。（AIを使えば書いてくれるとしても確認が必要のため。）
  - 実装：`temperature` を 0.7 から 0.1 にすると、書式・冒頭の言い回し・長さ（`outputTokens`）がそろい、指示（「1 つずつ」）からの逸脱も減った。ただし、相違点の見出しの文言や取り上げ方は毎回違い、0.1 でも決定的にはならなかった。3 回ずつなので、傾向までしか言えない。
  - 実装：画面は `conversationHistory` を毎回送るので、質問ごとに「会話をクリア」が必要だった（ソースの `App.jsx` で確認）。`inputTokens` が変更前後の 6 回とも 25 で、履歴は混ざっていなかった。
  - 実装：ログが取れなかったのは、`--since 10m` の範囲外だったため。`--since 1h` に広げて解決した。
  - 実装：コード変更は `source_code_hash` の更新だけで plan に出る。元に戻すと、`source_code_hash` も元の値に戻るので、戻せたかどうかを plan で確かめられる。
  - 疑問：`topP`、 `temperature` の両方を調整して変更したときに、ばらつきがどう変わるのだろうかと思った。
  - 発展1：画面の `500` だけでは原因が分からず、ログの `HTTP 404` と、エラー文がモデル名を指していることで、原因が分かった。ログに詳細を残し、画面には返さない作りが、切り分けに役立った。
  - 発展1：キーは、Terraform を通すと state に平文で残るので、AWS CLI で Secrets Manager に入れ、Terraform は `data` で場所（ARN）だけを探す形にした。`data` は読み取り専用で、権限を実際に付けるのは `resource`（`aws_iam_role_policy`）だと整理できた。Terraform の外で作ったシークレットは、`terraform destroy` で消えないので、片付けで手動の削除が必要になる。
  - 発展1：Gemini の役割名が `model` なので、画面の履歴の `assistant` との変換が必要だった。2 回目の質問の入力トークンが 21 から 323 に増えたことで、履歴が渡ったことを確かめられた。
  - 発展1：403（キーの誤り）と 429（無料枠の上限）は試していない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `temperature` を 0.7 から 0.1 に変更した。理由は、回答のばらつきが抑えられるか確認したいため。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat`\
以下にログを記載しておく。
``` text
% terraform show -no-color day7.tfplan | sed -E 's/[0-9]{12}/<ACCOUNT_ID>/g; s/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/<EMAIL>/g'

Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-06T09:12:01.742+0000" -> (known after apply)
      ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "5n1CwH3BicODp4E2SWxkkUlhJnroS1RaYwkXkGKF/PU="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```
- 変更の前後の結果（同じ質問での違い）：\
  ばらつきを見たいので、変更前後で同じ質問（「桃太郎と西遊記の類似点と相違点をそれぞれ1つずつあげてください。」）を3回ずつ実施。\
  ＜変更前の結果＞
  ``` text
  2026-12-08T13:20:43.878000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f Using model: us.amazon.nova-lite-v1:0
  2026-12-08T13:20:48.888000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎と西遊記は、ともに民話・神話に登場する物語ですが、それぞれ日本と中国の文化から生まれたものです。以下に、それぞれの類似点と相違点を1つずつ挙げます。\n\n### 類似 点\n\n**冒険と戦い:**  \n桃太郎と西遊記の両作品には、主人公が冒険し、悪と戦うという共通点があります。桃太郎は鬼退治に出かけ、西遊記の孫悟空は西天取経の旅で妖 怪や悪鬼と戦います。\n\n### 相違点\n\n**背景と起源:**  \n**桃太郎:**  \n- 桃太郎の物語は日本の民話で、平安時代から鎌倉時代にかけての日本に根ざしています。桃太郎は神話的要素を含む伝説的な英雄として描かれています。\n\n**西遊記:**  \n- 西遊記は中国の古典文学で、明代の小説家呉承恩によって著された「 Journey to the West 」に基づいています。西遊記は仏教の教義に基づいた物語であり、唐代の僧侶玄奘の西域への旅をモデルとしています。\n\nこれらの違いは、それぞれの文化や歴史的背景を反映しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 25, "outputTokens": 287, "totalTokens": 312, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-08T13:20:48.891000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f REPORT RequestId: faa6e056-f303-4c40-b71f-247035778152	Duration: 6735.59 ms	Billed Duration: 7076 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 340.20 ms
  2026-12-08T13:22:04.667000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f Using model: us.amazon.nova-lite-v1:0
  2026-12-08T13:22:06.937000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎と西遊記は、日本と中国の民話であり、それぞれに独特の特徴がありますが、いくつかの類似点と相違点があります。\n\n**類似点：**\n\n1. **英雄の冒険**：\n   - **桃太郎**：桃太郎は、鬼退治のために成長し、鬼ヶ島へと向かいます。\n   - **西遊記**：孫悟空たちは、仏法を広めるために西天を取経の旅に出ます。\n\n**相違点：**\n\n1. **目的**：\n   - **桃太郎**：主要な目的は鬼退治であり、自身の村や家族を守るための冒険です。\n   - **西遊記**：主な目的は仏教の経典を取り戻すことであり、これは宗教的な使命に基づいています。\n\n2. **仲間**：\n   - **桃太郎**：仲間は犬、猿、雉で構成されており、それぞれが特定の能力（忠誠、知恵、速さ）を持っています。\n   - **西遊記**：仲間は孫悟空、猪八戒、沙悟浄、そして唐僧で構成され、それぞれが独特の背景と特技を持っています。\n\nこのように、両作品は英雄の冒険という点で類似 していますが、目的や仲間の構成に違いがあります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 25, "outputTokens": 304, "totalTokens": 329, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-08T13:22:06.939000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f REPORT RequestId: 34e24a75-4542-4479-86df-6ae1020dd500	Duration: 2272.80 ms	Billed Duration: 2273 ms	Memory Size: 128 MB	Max Memory Used: 92 MB
  2026-12-08T13:22:59.419000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f Using model: us.amazon.nova-lite-v1:0
  2026-12-08T13:23:00.872000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎と西遊記には、いくつかの類似点と相違点があります。\n\n### 類似点\n1. **冒険の旅**: 両作品とも主人公が旅をし、さまざまな困難や敵に立ち向かいます。桃太郎は鬼退治 の旅に出かけ、西遊記では孫悟空たちは西天取経の旅に出ます。\n\n### 相違点\n1. **背景と目的**:\n    - **桃太郎**: 鬼退治が主な目的で、日本の民話の要素が強いです。日本の伝統的な価値観や神話的要素が組み込まれています。\n    - **西遊記**: 仏教の経典（経）を取得するという宗教的な目的が中心です。中国の仏教思想や哲学が背景にあります。\n\nこのように、両作品は主人公の冒険という点では類似していますが、背景や目的は大きく異なります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 25, "outputTokens": 212, "totalTokens": 237, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-08T13:23:00.875000+00:00 2026/12/08/[$LATEST]7c7797de591f4a0a903eb61ff28a392f REPORT RequestId: 7c284fc5-e72d-4f57-9b2e-c8f1a520f85d	Duration: 1457.01 ms	Billed Duration: 1458 ms	Memory Size: 128 MB	Max Memory Used: 92 MB
  ```
  ＜変更後の結果＞
  ``` text
  2026-12-08T14:03:53.213000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c Using model: us.amazon.nova-lite-v1:0
  2026-12-08T14:03:58.392000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c Bedrock response: {"output": {"message": {"content": [{"text": "もちろんです。桃太郎と西遊記には、いくつかの類似点と相違点があります。\n\n### 類似点\n1. **英雄の冒険**: 両作品とも、主人公が冒険をし、悪と戦うという点で共通していま す。桃太郎は鬼退治に向かい、孫悟空（西遊記の主人公）は西天取経の旅に出ます。\n\n### 相違点\n1. **背景と設定**:\n   - **桃太郎**: 舞台は日本で、桃太郎は神から 生み出された英雄として登場することが多いです。\n   - **西遊記**: 舞台は中国で、仏教の教義に基づいた物語であり、仏教の経典を求める旅が中心です。\n\nこのように 、両作品は共通のテーマを持ちつつも、文化的背景や具体的な設定に違いがあります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 25, "outputTokens": 197, "totalTokens": 222, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-08T14:03:58.414000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c REPORT RequestId: e7da8840-5369-4275-9dc1-9e3d07fc9a16	Duration: 7044.41 ms	Billed Duration: 7419 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 374.39 ms
  2026-12-08T14:04:48.072000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c Using model: us.amazon.nova-lite-v1:0
  2026-12-08T14:04:49.661000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c Bedrock response: {"output": {"message": {"content": [{"text": "もちろんです。以下に、日本の民話である「桃太郎」と中国の古典文学である「西遊記」の類似点と相違点をそれぞれ1つずつ挙げます。\n\n### 類似点\n**英雄の冒険物語**\n- **桃 太郎**：桃太郎は悪鬼を退治し、様々な困難を乗り越えて成長する物語です。\n- **西遊記**：孫悟空たちは悪鬼や妖怪を退治し、長い旅を通じて成長する物語です。\n\n### 相違点\n**物語の背景と目的**\n- **桃太郎**：桃太郎の目的は主に悪鬼を退治し、故郷を守ることです。物語は日本の田舎を舞台としています。\n- **西遊記**：西遊記の目的は仏教の経典を中国に持ち帰ることであり、物語は中国からインドまでの長い旅を描いています。\n\nこのように、両作品は英雄の冒険物語という点で類似していますが、背景や目的は大きく異なります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 25, "outputTokens": 243, "totalTokens": 268, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-08T14:04:49.663000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c REPORT RequestId: a5eff398-05ec-4701-aa30-e191bf8a3caa	Duration: 1591.08 ms	Billed Duration: 1592 ms	Memory Size: 128 MB	Max Memory Used: 92 MB
  2026-12-08T14:05:54.452000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c Using model: us.amazon.nova-lite-v1:0
  2026-12-08T14:05:56.049000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c Bedrock response: {"output": {"message": {"content": [{"text": "もちろんです。以下に、桃太郎と西遊記の類似点と相違点をそれぞれ1つずつ挙げます。\n\n### 類似点\n1. **英雄の冒険物語**:\n   - **桃太郎**: 桃太郎は悪鬼退治のために旅に出ます。\n   - **西遊記**: 唐僧（玄奘）は仏典を求めるために西天（インド）に旅します。\n\n### 相違点\n1. **目的の違い**:\n   - **桃太郎**: 主な目的は悪鬼退治であり、日本の平和を取り戻すことです。\n   - **西遊記**: 主な目的は仏教の経典を求めることであり、仏教の普及が目的です。\n\nこのように、両者は英雄の冒険物語という 点で類似していますが、それぞれの物語が持つ文化的・宗教的背景が大きく異なります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 25, "outputTokens": 206, "totalTokens": 231, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-08T14:05:56.053000+00:00 2026/12/08/[$LATEST]845337d586f74702977cc79614d3253c REPORT RequestId: 018ce4a6-846c-423a-9201-d39ce99cd018	Duration: 1603.44 ms	Billed Duration: 1604 ms	Memory Size: 128 MB	Max Memory Used: 92 MB
  ```

  - 変更前後の結果のまとめ：

    | | 回 | 類似点 | 相違点（見出し数） | `outputTokens` | 冒頭 |
    |---|---|---|---|---|---|
    | 変更前（0.7） | 1 | 冒険と戦い | 背景と起源（1） | 287 | 説明文から開始 |
    | | 2 | 英雄の冒険 | 目的、仲間（**2**） | 304 | 説明文から開始 |
    | | 3 | 冒険の旅 | 背景と目的（1） | 212 | 説明文から開始 |
    | 変更後（0.1） | 1 | 英雄の冒険 | 背景と設定（1） | 197 | 「もちろんです。」 |
    | | 2 | 英雄の冒険物語 | 物語の背景と目的（1） | 243 | 「もちろんです。以下に〜」 |
    | | 3 | 英雄の冒険物語 | 目的の違い（1） | 206 | 「もちろんです。以下に〜」 |

    - 変更前後の 6 回とも `inputTokens` は 25 で、会話の履歴は混ざっていない。
    - 「1 つずつ」の指示は、相違点の見出し数で数えると、変更前は 3 回中 1 回で外れ（2 点）、変更後は 0 回だった。
    - 書式は、変更後のほうがそろった（類似点は「英雄の冒険（物語）」、相違点は 1 見出し）。冒頭も、変更後は 3 回とも「もちろんです。」で始まった（変更前は 3 回とも違う始まり）。
    - `outputTokens` は、変更前が 212〜304（幅 92、平均 約 268）、変更後が 197〜243（幅 46、平均 約 215）で、幅も平均も小さくなった。
    - 変更後も、相違点の見出しの文言や取り上げ方は毎回違い（背景と設定／物語の背景と目的／目的の違い）、文面も同一ではなかった。ただし 2 回目と 3 回目は、どちらも目的の対比で中身はほぼ同じだった。0.1 でも、決定的にはならない。
    - 3 回ずつの結果なので、「ばらつきが減る傾向がある」までしか言えない。
    - `Duration` は、各回の最初がコールドスタート（`Init Duration` あり）で遅いため、比較から除いた。コールドスタートでない回は、変更前後とも約 1.5〜2.3 秒で、大きな差はなかった。

- 戻し方と、戻した結果：
  - 戻し方：`git restore simplechat/lambda/index.py` で `temperature` を 0.7 に戻し、`terraform plan -out=day7.tfplan`、`terraform apply day7.tfplan` を実行した。
  - plan：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat` の `source_code_hash`（`5n1CwH...` → `brxEaw...`）と `last_modified` だけ。`brxEaw...` は演習 STEP 3 の plan と同じ値で、コードが元に戻ったことが分かる。\
  以下にログを記載しておく。

``` text
% terraform show -no-color day7.tfplan | sed -E 's/[0-9]{12}/<ACCOUNT_ID>/g; s/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/<EMAIL>/g'

Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-08T13:37:45.000+0000" -> (known after apply)
      ~ source_code_hash               = "5n1CwH3BicODp4E2SWxkkUlhJnroS1RaYwkXkGKF/PU=" -> "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

```

  - apply：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - 確認：戻したあとに質問し、回答が返ること（回答の中身も確認）と、Lambda のログに `"temperature": 0.7` が出ることを確かめた。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - 接続先：Gemini API（Google）。Lambda（`index.py`）から HTTPS で呼ぶ。HTTP の呼び出しは標準ライブラリの `urllib.request` で書き、追加パッケージはない。Bedrock は呼ばなくなる（Bedrock の権限と共有ロールの設定は、戻しやすいように残した）。
  - モデル：`gemini-3.5-flash-lite`（`terraform.tfvars` の `model_id` → Lambda の環境変数 `MODEL_ID`）。
  - 変更したファイル：`simplechat/lambda/index.py`（Gemini を呼ぶ関数の追加と、`lambda_handler` の呼び出し部分の差し替え）、`simplechat/terraform/lambda.tf`（Secrets Manager の読み取り権限と環境変数の追加）、`terraform.tfvars`（`model_id`。Git に入っていない）。
  - 先に `curl` で最小の 1 リクエスト（「桃太郎の話を3行で教えて」）を送り、200 で回答が返ること、`finishReason` が `STOP` であること、トークン数（入力 9、出力 77、合計 86）を確かめてから、`index.py` を書き換えた。
  - 外部の API に送った質問は Google に送られる（無料枠では、サービスの改善に使われることがある）。質問に個人情報や秘密の情報は入れていない。なお、質問と回答は Lambda のログにも残る。
- API の仕様（認証・リクエストとレスポンスの形）：
  - エンドポイント：`v1beta` の `models/<モデル>:generateContent` に POST（`<モデル>` は `MODEL_ID`）。URL にモデル名が入るので、モデル名の誤りは 404 になる。
  - 認証：ヘッダー `x-goog-api-key`（Bedrock は Lambda の実行ロール）。

    | 項目 | Bedrock（Nova、元のコード） | Gemini API（今回） |
    |---|---|---|
    | 役割 | `user` / `assistant` | `user` / `model` |
    | 本文 | `content: [{"text": ...}]` | `parts: [{"text": ...}]` |
    | 会話の履歴 | `messages` | `contents` |
    | 生成の設定 | `inferenceConfig`（`maxTokens`） | `generationConfig`（`maxOutputTokens`） |
    | 回答 | `output.message.content[0].text` | `candidates[0].content.parts[0].text` |
    | トークン数 | `usage` | `usageMetadata` |

  - 画面とやりとりする `conversationHistory` の役割は `assistant` のままにし、Gemini に送るときだけ `model` に変えた（画面と `parse_request` は変えていない）。
  - `maxOutputTokens` は 512、`temperature` は 0.7、`topP` は 0.9（元の設定と同じ値）。
  - 回答の取り出し：`candidates` が空、`parts` が空、本文が空のいずれかのときは、`finishReason` などを付けたエラーにする。思考の部分（`thought: true`）は本文から除く。今回のログでは `parts` に `thought: true` は付いておらず、`thoughtSignature` だけが付いていた。
  - タイムアウト：Gemini への要求は 25 秒で打ち切る（API Gateway の上限 29 秒、Lambda の 30 秒より短い）。
  - エラー：HTTP のエラーは `Gemini API returned HTTP <コード>: <本文の先頭 500 文字>` にして、ログにだけ出す。画面には詳細を返さない（元のコードと同じ）。
- API キーの渡し方：
  - キーは、Terraform を通さずに AWS CLI で Secrets Manager に保存した（`aws secretsmanager create-secret --name simplechat/gemini-api-key ...`。値は `.env` から読み、画面・ログ・Git には出していない）。Terraform の変数や `aws_secretsmanager_secret_version` で渡すと、キーが state（S3）に平文で残るため。
  - Terraform（`lambda.tf`）：`data "aws_secretsmanager_secret"` でシークレットを名前から探す（ARN などだけを読み、値は state に入らない）／このシークレットだけを対象にした `secretsmanager:GetSecretValue` の権限を Lambda の実行ロールに付ける（`aws_iam_role_policy.chat_lambda_gemini_secret`）／Lambda の環境変数 `GEMINI_SECRET_ARN` にシークレットの ARN だけを渡す。
  - `index.py`：`boto3.client("secretsmanager").get_secret_value(...)["SecretString"]` で読み出し、グローバル変数に入れて、2 回目以降は読み直さない。
  - シークレットは Terraform の管理外なので、`terraform destroy` では消えない。片付けのときに CLI で削除する（保存している間、1 件あたり月 $0.40）。
  - plan（`terraform show` の結果。適用前に、追加が権限のポリシー 1 件、更新が `aws_lambda_function.chat` だけで、destroy・replace がないことを確かめてから apply した）：

    ``` text
    % terraform show -no-color day7.tfplan | sed -E 's/[0-9]{12}/<ACCOUNT_ID>/g; s/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/<EMAIL>/g'

    Terraform used the selected providers to generate the following execution
    plan. Resource actions are indicated with the following symbols:
      + create
      ~ update in-place

    Terraform will perform the following actions:

      # aws_iam_role_policy.chat_lambda_gemini_secret will be created
      + resource "aws_iam_role_policy" "chat_lambda_gemini_secret" {
          + id          = (known after apply)
          + name        = "gemini-secret-read"
          + name_prefix = (known after apply)
          + policy      = jsonencode(
                {
                  + Statement = [
                      + {
                          + Action   = "secretsmanager:GetSecretValue"
                          + Effect   = "Allow"
                          + Resource = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-3OPy2G"
                        },
                    ]
                  + Version   = "2012-10-17"
                }
            )
          + role        = "simplechat-chat-lambda-role"
        }

      # aws_lambda_function.chat will be updated in-place
      ~ resource "aws_lambda_function" "chat" {
            id                             = "simplechat-chat"
          ~ last_modified                  = "2026-12-08T14:22:00.000+0000" -> (known after apply)
          ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "7CCeBiyHY8FCCTNuds086yOG3Um8md4VeF95qoQEoX8="
            tags                           = {}
            # (30 unchanged attributes hidden)

          ~ environment {
              ~ variables = {
                  + "GEMINI_SECRET_ARN"       = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-3OPy2G"
                  ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "gemini-3.5-flash-lite"
                    # (1 unchanged element hidden)
                }
            }

            # (3 unchanged blocks hidden)
        }

    Plan: 1 to add, 1 to change, 0 to destroy.

    Changes to Outputs:
      ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "gemini-3.5-flash-lite"
    ```

  - apply：`Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 観測した失敗と、その原因・修正の根拠：
  - 起こした失敗：`terraform.tfvars` の `model_id` を、存在しないモデル名 `gemini-3.5-flash-lite-xx` に変えて、plan（`Plan: 0 to add, 1 to change, 0 to destroy.`）と apply をし、画面から質問した。
  - 画面の表示：`Request failed with status code 500`。画面の表示だけでは、原因が分からない。
  - ログ（`--filter-pattern` なしで取得。`INIT_START`・`START`・`END` の行は省略）：

    ``` text
    2026-12-12T08:45:15.274000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 Using model: gemini-3.5-flash-lite-xx
    2026-12-12T08:45:16.103000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 Error: Gemini API returned HTTP 404: {
    2026-12-12T08:45:16.103000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 "error": {
    2026-12-12T08:45:16.103000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 "code": 404,
    2026-12-12T08:45:16.103000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 "message": "models/gemini-3.5-flash-lite-xx is not found for API version v1beta, or is not supported for generateContent. Call ModelService.ListModels to see the list of available models and their supported methods.",
    2026-12-12T08:45:16.103000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 "status": "NOT_FOUND"
    2026-12-12T08:45:16.103000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 }
    2026-12-12T08:45:16.103000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 }
    2026-12-12T08:45:16.106000+00:00 2026/12/12/[$LATEST]3f171c85a5d34205810a78144d5fdfa9 REPORT RequestId: f1703de7-8d21-47b8-9485-d878f17f8e34    Duration: 2560.92 ms    Billed Duration: 2902 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 340.15 ms
    ```

  - 「合わせること」の表のどの行か：**接続（URL・パス）**。手がかりは 404。モデル名が URL の一部（`models/<モデル>:generateContent`）になっているため、モデル名が違うと 404 になる。
  - 原因と修正の根拠：エラー文が `models/gemini-3.5-flash-lite-xx is not found ...`（`NOT_FOUND`）と、モデル名を指している。`curl` の最小のリクエストは、同じ `v1beta`・`generateContent` で成功していて、違いはモデル名だけだった。そのため、直すのはモデル名（`model_id`）と判断した。Lambda は 25 秒のタイムアウトを待たずに約 0.8 秒で 404 を受け取り、ログに残している。
  - 修正：`model_id` を `gemini-3.5-flash-lite` に戻して plan（`Plan: 0 to add, 1 to change, 0 to destroy.`）と apply をした。画面から質問して回答が返ること、ログに `Using model: gemini-3.5-flash-lite` が出て、`Gemini response`（`finishReason` は `STOP`、入力 21、出力 138 トークン）が出ることを確かめた。
  - 試さなかったもの：キーの誤り（401・403）と、無料枠の上限（429）。どちらも観測していない（起きなかったのではなく、試していない）。
- 動作の結果（Lambda のログなど）：
  - 画面から同じ会話の中で 2 回質問し、どちらも回答が画面に表示された（`--filter-pattern '?"Using model" ?"Gemini response" ?REPORT ?Error'` で取得）。`Error` の行は出ていない。回答の本文と `thoughtSignature`・`responseId` は、`…` に省略した。
  - 1 回目（「桃太郎と西遊記の類似点と相違点をそれぞれ1つずつあげてください。」）：`Using model: gemini-3.5-flash-lite`、`finishReason` は `STOP`、トークン数は入力 21、出力 286、合計 307（`maxOutputTokens` の 512 に収まった）。コールドスタートで、`Init Duration` は 339.99 ms、`Duration` は 3935.05 ms。
  - 2 回目（続けて「その 2 つの物語の共通点を、1 行で」）：入力が 323 トークンになった。1 回目の質問と回答が入力に含まれたため（`assistant` → `model` の変換を通って、履歴が Gemini に渡った）。回答は 1 回目の内容を踏まえていた。ウォームスタートで、`Init Duration` はなく、`Duration` は 648.23 ms。

    ``` text
    2026-12-12T08:32:18.008000+00:00 2026/12/12/[$LATEST]46ae0a84cf4e4df0afe8a5f7b2723870 Using model: gemini-3.5-flash-lite
    2026-12-12T08:32:20.168000+00:00 2026/12/12/[$LATEST]46ae0a84cf4e4df0afe8a5f7b2723870 Gemini response: {"candidates": [{"content": {"parts": [{"text": "…", "thoughtSignature": "…"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 21, "candidatesTokenCount": 286, "totalTokenCount": 307, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 21}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "…"}
    2026-12-12T08:32:20.189000+00:00 2026/12/12/[$LATEST]46ae0a84cf4e4df0afe8a5f7b2723870 REPORT RequestId: a2c57144-bb5b-4d8b-80e5-3df1ee95a134    Duration: 3935.05 ms    Billed Duration: 4276 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 339.99 ms
    2026-12-12T08:35:39.208000+00:00 2026/12/12/[$LATEST]46ae0a84cf4e4df0afe8a5f7b2723870 Using model: gemini-3.5-flash-lite
    2026-12-12T08:35:39.819000+00:00 2026/12/12/[$LATEST]46ae0a84cf4e4df0afe8a5f7b2723870 Gemini response: {"candidates": [{"content": {"parts": [{"text": "…", "thoughtSignature": "…"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 323, "candidatesTokenCount": 24, "totalTokenCount": 347, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 323}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "…"}
    2026-12-12T08:35:39.821000+00:00 2026/12/12/[$LATEST]46ae0a84cf4e4df0afe8a5f7b2723870 REPORT RequestId: 8c8fa42a-ebe0-4480-88cf-8bca6ad67bcf    Duration: 648.23 ms    Billed Duration: 649 ms    Memory Size: 128 MB    Max Memory Used: 92 MB
    ```

  - 元のコード（Bedrock、基礎の記録）との違い：回答の取り出し先と、トークン数の名前（`usage` → `usageMetadata`）が変わった。Gemini のログには、`stopReason` の代わりに `finishReason` が出る。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - 戻し方：発展1 の変更はコミット済みだったので、`git log` で発展1 の前のコミット（`b7778b7`、第7回 宿題（実装））を確かめ、`git restore --source=b7778b7 -- simplechat/lambda/index.py simplechat/terraform/lambda.tf` で戻した（`git diff b7778b7` で差分がないことを確認）。`terraform.tfvars`（Git に入っていない）の `model_id` は、手で `"us.amazon.nova-lite-v1:0"` に書き直した。そのあと、`terraform plan -out=day7.tfplan` と `terraform apply day7.tfplan` を実行した。
  - plan の最後の行：`Plan: 0 to add, 1 to change, 1 to destroy.`
    - destroy は `aws_iam_role_policy.chat_lambda_gemini_secret`（発展1 で加えた Secrets Manager の読み取り権限。`is not in configuration` のため）だけ。
    - update in-place は `aws_lambda_function.chat` だけ。`source_code_hash` が `7CCeBi...` → `brxEaw...`（演習 STEP 3・実装の戻しと同じ値で、コードが元に戻ったことが分かる）、環境変数 `GEMINI_SECRET_ARN` が消え、`MODEL_ID` が `gemini-3.5-flash-lite` → `us.amazon.nova-lite-v1:0` に戻る。
    - Bedrock の権限と、ほかのリソースの destroy・replace はなかった。
  - apply：`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`（plan の件数と一致）
  - 戻したあとの `terraform plan`：`No changes. Your infrastructure matches the configuration.`
  - 確認：画面から質問して、回答が返ることを確かめた。ログに、元のモデルの `Using model:` と `Bedrock response` が出ている（`--filter-pattern '?"Using model" ?"Bedrock response" ?REPORT ?Error'`。回答の本文は省略）。

    ``` text
    2026-12-12T09:48:09.943000+00:00 2026/12/12/[$LATEST]cb6d0bf7a04d4f86b55fb8fdf3f69b30 Using model: us.amazon.nova-lite-v1:0
    2026-12-12T09:48:14.327000+00:00 2026/12/12/[$LATEST]cb6d0bf7a04d4f86b55fb8fdf3f69b30 Bedrock response: {"output": {"message": {"content": [{"text": "…"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 25, "outputTokens": 257, "totalTokens": 282, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
    2026-12-12T09:48:14.345000+00:00 2026/12/12/[$LATEST]cb6d0bf7a04d4f86b55fb8fdf3f69b30 REPORT RequestId: 916735bb-6335-4677-9538-e66ccf093df3    Duration: 6177.09 ms    Billed Duration: 6530 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 352.58 ms
    ```

  - Secrets Manager のシークレット（`simplechat/gemini-api-key`）は、Terraform の管理外なので、戻しても残る。発展2 では使わないので、2026-12-12 に削除した：`aws secretsmanager delete-secret --secret-id simplechat/gemini-api-key --force-delete-without-recovery`（`DeletionDate` は実行時刻と同じで、即時削除）。削除直後の `describe-secret` は本文を返したが、少し後に実行した `list-secrets`（該当なし）と `describe-secret`（`ResourceNotFoundException`）で、削除を確かめた。片付けのときに、シークレットを削除する作業は残っていない。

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

- 片付けの状況：済（2026-12-21）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- Secrets Manager のシークレット：発展1 を元に戻したとき（2026-12-12）に削除済み（発展1 の記録「元に戻した結果」を参照）。今回の `list-secrets` でも空だった。
- 確かめたこと：`main` には発展1（Gemini）のコードが残っているので、AWS 上と同じコード（発展1 を戻した `lec07`）で実行した。削除の前に、`terraform plan` が `No changes.`、`terraform plan -destroy` が `Plan: 0 to add, 0 to change, 36 to destroy.`（基礎の記録の構成の 36 件と一致）であることを確かめた。削除のあと、AWS CLI で S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・Secrets Manager の一覧を取り、どれも空であることを確かめた。
