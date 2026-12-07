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
- STEP 4 の `cloudfront_distribution_id`：`E1FMOQGKK5SQUO`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T03:01:23.283000+00:00 2026/12/07/[$LATEST]abb4edefc7934512a74c03b2ab712c83 Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:01:24.515000+00:00 2026/12/07/[$LATEST]abb4edefc7934512a74c03b2ab712c83 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドにおけるサーバーレスは、運用管理の負担を軽減し、開発者がアプリケーションのコードに集中できることを可能にします。また、アプリケーションのスケーリングが容易で、コスト効率が高くなり、必要なリソースに応じて自動的に計算資源を調整できるため、柔軟性が向上します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 18, "outputTokens": 79, "totalTokens": 97, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:01:24.524000+00:00 2026/12/07/[$LATEST]abb4edefc7934512a74c03b2ab712c83 REPORT RequestId: ef201cee-69df-44b9-a204-2907ca511066	Duration: 3232.15 ms	Billed Duration: 3590 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 357.12 ms
```

- 気づき・疑問：`terraform show -no-color day7.tfplan` に `sed` を通すことで、アカウント ID やメールアドレス等の機密情報を抜いた安全な形で作成予定リソース・IAM 権限・環境変数（`MODEL_ID` や `SHARED_BEDROCK_ROLE_ARN`）を確認できた。未認証 API 呼び出しは API Gateway の Cognito Authorizer で `HTTP/1.1 401 Unauthorized` となり、Lambda 自体が起動されないこともログから確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：基礎（初回デプロイ・認証・ログ・構成対応・月額試算）→ 実装（system プロンプト追加の1か所変更・前後比較・復元）→ 発展1（Gemini API＋Secrets Manager 接続・契約不一致400観測・Bedrock復元）→ 発展2-1（手動 Blue/Green・10%カナリア・全体切替・時間計測付き切り戻し・CLI直接変更ドリフト検証）→ 発展2-2（AI 実行＋人間 3 段階承認ゲートでのカナリア比較と切り戻し完了）まで全段階を実機 AWS で実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：`2026-12-07T03:01:23Z` に実行。モデル `us.amazon.nova-lite-v1:0`（自アカウント Bedrock を直接呼出し、共有ロール切替なし）で応答し、`inputTokens: 18`・`outputTokens: 79`・`totalTokens: 97`、Lambda 実行時間 `Duration: 3232.15 ms`（`Billed Duration: 3590 ms`、`Memory Size: 128 MB`、`Max Memory Used: 90 MB`、`Init Duration: 357.12 ms`）を確認。
  - **公開範囲**：画面 URL（CloudFront）自体は公開配信だが、チャット機能および API Gateway（`POST /chat`）は Cognito Authorizer（`COGNITO_USER_POOLS`）により認証必須。セルフサインアップ無効（`hideSignUp`・`allow_admin_create_user_only = true`）のため、`allowed_emails` 登録者以外はサインアップもログインも不可。未ログイン時の API 呼出しは `HTTP/1.1 401 Unauthorized` で遮断され、Lambda は起動しない。
  - **構成（`terraform state list` 44項目＝管理リソース36件＋データソース8件と役割の対応）**：
    - 画面配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面保存（S3）：`aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_bucket_policy.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`
    - 利用者認証（Cognito）：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API 入口（API Gateway）：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_method.options[chat/root]`、`aws_api_gateway_integration.options[chat/root]`、`aws_api_gateway_method_response.options[chat/root]`、`aws_api_gateway_integration_response.options[chat/root]`、`aws_api_gateway_gateway_response.cors[DEFAULT_4XX/5XX]`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`
    - アプリ処理（Lambda / IAM）：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`、`aws_iam_role_policy.chat_lambda_bedrock`
    - ログ（CloudWatch Logs）：`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算（前提：100人 × 10回/日 × 20日 = 月 20,000 回、`us-east-1` オンデマンド・無料利用枠控除前）**：
    - 推論（Amazon Nova Lite：入力 `$0.06 / 1M`・出力 `$0.24 / 1M`）：STEP 5 単発実測（18 in / 79 out）基準で `20,000 × (18×0.06 + 79×0.24) / 10^6 = $0.4008 / 月`（会話履歴込み平均 2,000 in / 200 out 想定なら `$3.36 / 月`）。
    - Lambda（128 MB、3.59 s/回 → `8,975 GB-s/月`）：`$0.004 + $0.150 = 約 $0.15 / 月`（月100万回・40万GB-s の常時無料枠内）。
    - API Gateway REST（`$3.50 / 1M`）：`$0.07 / 月`（初回12か月のみ月100万回無料枠）。
    - CloudFront（月2,000回初回ロード × 約1.1MB ≒ 2.2GB、`$0.085/GB`＋HTTPSリクエスト）：約 `$0.19 / 月`（月1TB転送・1,000万リクエストの常時無料枠内）。
    - S3 Standard（約1.1MB保管＋少数リクエスト）および CloudWatch Logs（約20MB取込、`$0.50/GB`）：各 `$0.01 / 月` 未満〜約 `$0.01 / 月`（Logs は月5GB無料枠内）。
    - 無料利用枠控除前の合計目安：STEP 5 実測ベースで **約 `$0.82 / 月`**（履歴込み想定で **約 `$3.78 / 月`**）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所**：Terraform / Lambda の変更文案作成、発展1 の Gemini API 接続コード実装、発展2-2（Green `maxTokens=16` の配備・30回カナリア集計・切り戻し `plan` 作成）の自動実行。
  - **自分で確かめた範囲**：AWS SSO デバイス認証の承認、各段階の `terraform plan` / `terraform show`（`sed` マスク後の差分・変更件数・削除有無）、発展2-2 の 3 か所の承認ゲート（①カナリア配備前 `plan`、②`stopReason` と回答切れの比較表・切り戻し判断、③切り戻し `plan`）、および片付けコマンドの適用。
- 気づき・疑問：実測した `20,000` 回規模では、Lambda や CloudFront 等よりも（特に会話履歴が増えた場合や上位モデル利用時の）LLM トークン料金が支配的になることが定量計算から明確になった。また、Cognito Authorizer と API Gateway の `DEFAULT_4XX` CORS ヘッダー設定が別リソースとして組まれている理由も、401 実測を通じて理解できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `request_payload` に `"system": [{"text": "専門用語をかみ砕き、必ず3行以内の箇条書きで答えてください。"}]` を 1 か所追加し、コード変更によるアプリ応答形式の制御とデプロイ差分を確認した。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_function.chat` の `source_code_hash` のみ in-place 更新、削除・置き換えなし）。
- 変更の前後の結果（同じ質問での違い）：同一質問「クラウドにおけるサーバーレスの利点を2文で教えてください。」に対し、変更前は通常段落2文（`inputTokens: 18`, `outputTokens: 79`, `Duration: 3232.15 ms`）だったのに対し、変更後は `- ...` の箇条書き2行に変化し、system 指示追加により `inputTokens: 44`（+26）、簡潔化により `outputTokens: 61`（-18）、`Duration: 2626.35 ms` となった。
- 戻し方と、戻した結果：リポジトリ直下で `git restore simplechat/lambda/index.py` を実行して `terraform plan -out=day7_impl_revert.tfplan`（`Plan: 0 to add, 1 to change, 0 to destroy.`）→ `terraform apply` を適用し、再度の `terraform plan` が `No changes.` に戻ることを確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API（`https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`）、使用モデル `gemini-3.5-flash-lite`。
- API の仕様（認証・リクエストとレスポンスの形）：認証はヘッダー `x-goog-api-key`。リクエストは `contents`（`role: "user" | "model"`、`parts: [{"text": ...}]`）と `generationConfig`（`maxOutputTokens`、`temperature`、`topP`）。レスポンスは `candidates[0].content.parts[0].text` と `usageMetadata`（`promptTokenCount`、`candidatesTokenCount`、`totalTokenCount`）。Lambda からは Python 標準ライブラリ `urllib.request` で呼び出した。
- API キーの渡し方：Terraform 外で `aws secretsmanager create-secret --name simplechat/gemini-api-key` により Secrets Manager へ保存し、`lambda.tf` で `data "aws_secretsmanager_secret"` を参照して対象シークレット ARN のみに絞った `secretsmanager:GetSecretValue` 権限を付与、環境変数 `GEMINI_API_KEY_SECRET_ARN` 経由で `index.py` のグローバルキャッシュに読み込んだ（state やログへ平文を残さない構成）。
- 観測した失敗と、その原因・修正の根拠：最小リクエスト疎通（`status=200`、`usageMetadata: 9/46/55`）に加え、Bedrock 形式のフィールド名（`contents[0].content` と `inferenceConfig`）のまま送信したところ HTTP `400`（`INVALID_ARGUMENT`: `Unknown name "content" at 'contents[0]'` / `Unknown name "inferenceConfig"`）が返ることを実測した。これにより `index.py` 側で Bedrock 形式から Gemini 形式（`parts`、`role="model"`、`generationConfig`）へ変換して送信する設計根拠を確認した。
- 動作の結果（Lambda のログなど）：`Plan: 1 to add, 1 to change, 0 to destroy.`（`aws_iam_role_policy.chat_lambda_secrets` 追加＋`aws_lambda_function.chat` 更新）を適用後、公開 UI からの同一質問に対して正常応答し、CloudWatch Logs で `Using model: gemini-3.5-flash-lite`、`Gemini response:` 内 `usageMetadata`（`promptTokenCount: 14`, `candidatesTokenCount: 67`, `totalTokenCount: 81`）、`Duration: 3773.36 ms` を確認した。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` と `terraform.tfvars` の `model_id` 復元後の `plan` 最終行は `Plan: 0 to add, 1 to change, 1 to destroy.`（`chat_lambda_secrets` 削除＋Lambda 更新）。適用後の再実行ログは `Using model: us.amazon.nova-lite-v1:0`、続く `terraform plan` は `No changes.`。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：①エラー（5xx/例外）が `0` 件、②コールドスタート（`Init Duration` 行）を除いた平均 `Duration` が Blue の `2` 倍以内、③回答内容が質問に沿っていること（30回呼び出しで Green が 3 件未満なら 30 回追加実行）。
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"`（バージョン `1`）から `"us.amazon.nova-micro-v1:0"`（バージョン `2`）へ変更し、`canary_weight = 0.1` で 10% 振り分け。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（`aws_lambda_alias.live` 作成、API Gateway の統合先・権限の付け替え）
  - カナリア（10%）：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 全体切り替え（v2 へ 100%）：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 切り戻し（v1 へ 100%）：`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30 回呼び出しの `ExecutedVersion` は **バージョン `1`（Blue）: `27` 回 / バージョン `2`（Green）: `3` 回**。CloudWatch Logs では `[1]` が `us.amazon.nova-lite-v1:0`（warm 27件平均 `606.93 ms`、エラー `0` 件）、`[2]` が `us.amazon.nova-micro-v1:0`（warm 2件平均 `390.17 ms`、cold 1件 `2444.08 ms`、エラー `0` 件）で、軽量モデルである Green の方が応答が高速かつ正常だった。
- 2-1 切り替えたか、切り戻したか、その理由：事前基準3項目をすべて満たしたため、まずバージョン `2` へ 100% 切り替え（10回連続 `2` を確認）を実施し、続けて手順6の検証としてバージョン `1` への切り戻しを実施した。
- 2-1 切り戻しにかかった時間：`terraform plan` + `terraform apply` 合計 **`41` 秒**。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` 実行直後の `terraform plan` で `aws_lambda_alias.live` に `~ function_version = "2" -> "1"`（`Plan: 0 to add, 1 to change, 0 to destroy.`）のドリフトが検出された。緊急復旧後に構成管理の一貫性を保つため、コード側（Terraform の `stable_version` と `terraform apply`）にそろえて差分を解消し、`2-2` 用に `nova-lite`（バージョン `3`）で `No changes.` とした。
- 2-2 使った AI と、指示（貼り付け）：Antigravity（実行モデル＋計画モデルによる 2 段階承認実行）。`problem.md` 2-2 の例に準拠し、Green 変更を「`index.py` の `maxTokens` を `512` → `16` に縮小」、判断基準を「エラー `0` 件・cold 除外平均 `Duration` が Blue の 2 倍以内・ログの `stopReason` が `max_tokens`（途中切れ）でないこと」と指定し、①Green 配備 `apply` 前、②カナリア確認後、③切り替え/切り戻し `apply` 前の 3 か所で必ず停止して「承認」を待つこと、`-auto-approve`・`destroy`・state 操作禁止、機密情報非出力を指示した。
- 2-2 ① デプロイの報告と、自分の判断：AI は実行先一致（ID 非出力）、`Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` と `aws_lambda_alias.live` の更新のみ・削除/置換なし）、マスク済み `terraform show` 抜粋を提示して停止。plan 差分が想定どおりだったため **「承認」** した。
- 2-2 ② カナリアの状況の報告と、自分の判断：30 回呼び出しで Blue（v3）`26` 回（Logs 25件：warm 24件平均 `613.76 ms`, cold 1件 `2961.52 ms`, エラー `0`, `stopReason: "end_turn"` 25件）に対し、Green（v4）は `4` 回（warm 3件平均 `401.52 ms`, cold 1件 `2395.08 ms`, エラー `0`）ながら **`4/4` 件が `stopReason: "max_tokens"` となり `"Hello! How can I assist you today? If you have any questions or need"` で途中切断**。AI が基準③不合格として **切り戻し（Rollback to Blue）** を提案したため、ログ抜粋と表を確認の上 **「承認」** した。
- 2-2 ③ 切り替えの報告と、自分の判断：AI は `canary_weight = 0`（`stable_version = "3"` 維持）の `day7_2_2_rollback.tfplan`（`Plan: 0 to add, 1 to change, 0 to destroy.`、`aws_lambda_alias.live` の `routing_config` 削除のみ）とマスク済み `terraform show` 全文を提示して停止。内容に問題がないため **「承認」** し、適用後 `:live` の 10 回呼び出しが `10/10` 回バージョン `3`（全文回答）へ復旧したことを確認した。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：今回の 3 段階ゲートでは AI は `-auto-approve` を使わず 3 か所すべてで正確に停止し、マスクや禁止コマンド遵守も徹底された。一方、2-1 では自分がコマンド出力を逐次確認して判断したが、2-2 では「エラー率 0 件・応答時間高速」だけを見ると一見合格に見えるバグ（`maxTokens=16` の途中切れ）でも、事前に `stopReason` と実出力という定性・仕様基準を人が定義し、承認ゲートで出力そのものを照合することの重要性を実感した。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（※発展1で作成した Secrets Manager シークレット `simplechat/gemini-api-key` も `--force-delete-without-recovery` で即時削除し、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・Secrets Manager すべて残存 0 件を確認済み）
