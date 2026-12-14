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
- STEP 4 の `cloudfront_distribution_id`：`E2KAI92Z5QTXB7`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T01:05:57.308000+00:00 2026/12/14/[$LATEST]24b9b6dcb6cb42a1b6748f8c6123bbb6 Using model: us.amazon.nova-lite-v1:0
2026-12-14T01:05:58.276000+00:00 2026/12/14/[$LATEST]24b9b6dcb6cb42a1b6748f8c6123bbb6 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模言語モデルのパラメータを変更することなく、特定のタスクやスタイルに適応させるための低ランク近似技術です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 44, "totalTokens": 55, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T01:05:58.288000+00:00 2026/12/14/[$LATEST]24b9b6dcb6cb42a1b6748f8c6123bbb6 REPORT RequestId: 7d7a6412-5da5-464e-91ac-<ACCOUNT_ID>	Duration: 2679.37 ms	Billed Duration: 3029 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 349.10 ms
```

RequestIdの末尾の12桁は、アカウントIDを伏せる`sed`に一緒に置き換えられた。

- 気づき・疑問：
  - plan、apply、ログイン前の401の確認までは手順どおりに進めました。
  - 401はAPI GatewayがCognitoのトークンを確かめて返しているので、Lambdaのログには何も出なかった。どこで止まったかによって、ログが残る場所が異なりました。
  - `Init Duration: 349.10 ms`は、最初の呼び出しだけに付く起動の時間だった。応答時間を比べるときは、これを除く必要がある。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1と2-2）まで
- やったこと：
  - 基礎：初回デプロイのあと、ログで動作を確かめ、構成と月額を整理した。
  - ログインを外す変更（基礎のあと）：運営が画面を確認できるように、ログインを外した。変数`require_login`（既定は`true`）を足し、`terraform.tfvars`で`false`にしました。
  - 実装：`terraform.tfvars`の`model_id`を`nova-micro`に変えて再デプロイし、元に戻しました。
  - 発展1：LLMの接続先をGemini APIに変え、元に戻しました。
  - 発展2：2-1でBlue/Greenの切り替えと切り戻しを自分で行い、2-2で同じ作業をAIに行わせて3回承認しました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**（演習のログから）

| 時刻（UTC） | 使ったモデル | トークン数 | 実行時間 |
|---|---|---|---|
| 2026-12-14 01:05:57 | `us.amazon.nova-lite-v1:0` | 入力11・出力44 | 2679 ms（初回の呼び出し。起動の349 msは別） |
| 2026-12-14 01:06:16 | `us.amazon.nova-lite-v1:0` | 入力1・出力81 | 749 ms（2回目の呼び出し） |

**公開範囲**

| 対象 | 初回デプロイの状態 | ログインを外したあと |
|---|---|---|
| 画面のURL | ログイン後、誰でも開ける。 | 誰でも開いて、そのまま使える |
| API（`/chat`） | Cognitoのトークンが無いと401（確認済み） | トークン無しで200（確認済み）。上限を超えると429（6件を同時に送ると2件が429） |
| サインアップ | できない（Create Accountのタブも無い）。ログインできるのは`allowed_emails`のアドレスだけ | 登録画面で登録したIDがログイン可能 |

**構成**（`terraform state list`の45件を役割ごとに分けた）

| 役割 | リソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`と、そのポリシー・CORS・公開ブロックの設定。`aws_s3_object.index_html`、`config_js`、`frontend[...]` |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`、`aws_api_gateway_authorizer.cognito` |
| APIの入口 | `aws_api_gateway_rest_api.chatbot`、`resource`、`method`、`integration`、`deployment`、`stage`など。ログインを外したあとは`aws_api_gateway_method_settings.public_throttle[0]`も |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
| 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrockを呼ぶ権限。モデルIDはLambdaの環境変数） |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |

**月額試算**（推論のみ）

- 単価：`us.amazon.nova-lite-v1:0`のus-east-1のオンデマンド料金を、AWSの料金API（`aws pricing get-products`）で確かめた。入力は1,000トークンあたり0.00006ドル、出力は1,000トークンあたり0.00024ドル
- 質問数：利用者100人 × 1日10回 × 20日 = 20,000回
- 1回あたりのトークン数：ログの`usage`から、入力11・出力44とした（1往復だけの質問）
- 推論の月額：20,000 ×（11 × 0.00006 ＋ 44 × 0.00024）÷ 1,000 ＝ 約0.22ドル
- 会話を続けると、それまでの会話も入力に入る。1回あたり入力300・出力60とすると、20,000 ×（300 × 0.00006 ＋ 60 × 0.00024）÷ 1,000 ＝ 約0.65ドルになる
- Lambda、API Gateway、CloudFront、S3、CloudWatch Logsの料金と、無料利用枠の条件は、この試算には入れていない

- AI ツールを使った箇所と、自分で確かめた範囲：
  - コーディング後に、AIツールによるテストを行った。AIテストによるテスト後は、planの件数と変わるリソース、バージョンごとの`stopReason`と出力トークン数を自身でレビューした。
- 気づき・疑問：
  - 料金は、`aws pricing get-products`で一次情報として取れた。Webの検索で出てきたのは第三者の計算サイトだけだった

### 実装 の記録

- 変更したところと理由：`terraform.tfvars`の`model_id`を`us.amazon.nova-lite-v1:0`から`us.amazon.nova-micro-v1:0`に変えた。安いモデルで、回答の質と速さがどれくらい変わるかを見るため
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは`aws_lambda_function.chat`の環境変数だけだった

```text
      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
```

- 変更の前後の結果（同じ質問での違い）：質問は"LoRAとは何か、1文で教えて"

| | nova-lite（変更前） | nova-micro（変更後） |
|---|---|---|
| 回答 | 大規模言語モデルのパラメータを変更することなく、特定のタスクやスタイルに適応させるための低ランク近似技術 | 機械学習モデルの微調整を効率化するための手法で、低ランク行列の追加を通じて既存のモデルに新しい能力を付加する |
| トークン数 | 入力11・出力44 | 入力11・出力49 |
| 実行時間 | 2679 ms（初回） | 2735 ms（初回） |

どちらも1文で答えた。nova-liteの"パラメータを変更することなく"は、元の重みを固定して小さな行列を学習するという仕組みとは少しずれていて、nova-microのほうが正確だった。どちらも初回の呼び出しなので、実行時間には大きな差が出なかった。

- 戻し方と、戻した結果：`terraform.tfvars`はGitに入っていないので、`model_id`を手で`us.amazon.nova-lite-v1:0`に書き直し、planとapplyをした（`Plan: 0 to add, 1 to change, 0 to destroy.`）。そのあとの`terraform plan`は`No changes.`だった

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（`gemini-3.5-flash-lite`）
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：ヘッダー`x-goog-api-key`にAPIキーを入れる
  - リクエスト：`POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`。本文は`{"contents":[{"role":"user","parts":[{"text":...}]}],"generationConfig":{"maxOutputTokens":...,"temperature":...,"topP":...}}`
  - レスポンス：回答は`candidates[0].content.parts[0].text`、終わった理由は`candidates[0].finishReason`、トークン数は`usageMetadata`。最初の1リクエストでは、`finishReason`が`STOP`、`usageMetadata`が`promptTokenCount: 9`・`candidatesTokenCount: 37`だった
  - Bedrockとの違い：会話の役割が`assistant`ではなく`model`、本文が`content`ではなく`parts`、生成の設定が`inferenceConfig`ではなく`generationConfig`
- API キーの渡し方：
  - AWS CLIで、Secrets Managerに`simplechat/gemini-api-key`として保存した。キーはコマンドの引数に書かず、`--secret-string file://`で一時ファイルから渡し、そのファイルはすぐに消した
  - Terraformでは`data "aws_secretsmanager_secret"`で名前からARNだけを読み、そのシークレットだけを対象にした`secretsmanager:GetSecretValue`の権限をLambdaの実行ロールに付けた。Lambdaの環境変数には、キーではなくARNを渡した
  - `index.py`は、初回だけ`get_secret_value`でキーを読み、グローバル変数に持つ。HTTPの呼び出しは標準ライブラリの`urllib.request`で書いた
  - planは`Plan: 1 to add, 1 to change, 0 to destroy.`（シークレットを読む権限の追加と、Lambdaの`source_code_hash`・環境変数の更新）
- 観測した失敗と、その原因・修正の根拠：
  - 間違ったキーを送ると、401や403ではなく400（`API key not valid. Please pass a valid API key.`）が返った。課題の表では、認証の失敗は401・403とされているが、Gemini APIでは400として返る。ステータスコードだけで原因を決めず、本文の`message`を読む必要がある。そこで`index.py`では、HTTPのエラーのときに本文の先頭500文字をログに書くようにした
  - 役割の`assistant`を`model`に直さずに送ってみたが、エラーにはならず、普通に回答が返った。問題なく通ったものの、仕様にない値なので、今後の版でエラーになるおそれがある。仕様どおり`model`に変えて送る
  - 安全性のフィルタなどで止まると、`parts`が無い応答が返ることがある。その場合は`finishReason`をエラーとしてログに書くようにした
- 動作の結果（Lambda のログなど）：

```text
Using model: gemini-3.5-flash-lite
Gemini response: {"candidates": [{"content": {"parts": [{"text": "LoRA（ロラ）とは、**AIのモデル本体を書き換えずに、追加の小さなパラメータだけを効率的に学習させることで、低コストで特定タスクに特化させる技術**のことです。", "thoughtSignature": "..."}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 10, "candidatesTokenCount": 45, "totalTokenCount": 55, ...}}
REPORT ... Duration: 6617.25 ms	Billed Duration: 6963 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 344.99 ms
```

  - 会話を続けた質問（"それを使うと、学習するパラメータはどれくらい減る？"）にも、前の発言を踏まえて"99%以上減ります。"と答えた。役割の変換は効いている
  - 実行時間は6617 msで、Bedrock（初回2679 ms）の2倍以上かかった。外部のAPIを呼ぶ分の待ち時間が加わる。Lambdaの30秒やAPI Gatewayの29秒の上限に近づかないよう、呼び出しの待ち時間の上限を25秒にした
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf`で戻し、`model_id`を`us.amazon.nova-lite-v1:0`に書き直した。planは`Plan: 0 to add, 1 to change, 1 to destroy.`（シークレットを読む権限の削除と、Lambdaの更新）。適用後のログは`Using model: us.amazon.nova-lite-v1:0`、そのあとの`terraform plan`は`No changes.`だった。Secrets Managerのシークレットは残してあり、片付けで消す

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - Greenのエラーが0件
  - Greenの応答時間（コールドスタートを除いた`Duration`の中央値）が、Blueの2倍を超えない
  - 回答が途中で切れていない（`stopReason`が`end_turn`）
  - Greenが3件未満なら、30回呼び足してから判断する
- 2-1 Green の変更：`model_id`を`us.amazon.nova-micro-v1:0`に変えた（1か所だけ）
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

| 段階 | planの最後の行 | 変わったもの |
|---|---|---|
| エイリアス化 | `Plan: 3 to add, 3 to change, 2 to destroy.` | エイリアスの作成、API Gatewayの呼び出し先と許可の付け替え、Lambdaの`publish`。最初のバージョンは1 |
| カナリア | `Plan: 0 to add, 2 to change, 0 to destroy.` | Lambdaの環境変数（バージョン2ができる）と、エイリアスの`routing_config` |
| 切り替え | `Plan: 0 to add, 1 to change, 0 to destroy.` | エイリアスの`function_version = "1" -> "2"`、`routing_config`の削除 |
| 切り戻し | `Plan: 0 to add, 1 to change, 0 to destroy.` | エイリアスの`function_version = "2" -> "1"` |

エイリアス化のapplyの直後は、30秒ほど500が返り、そのあと200になった。課題に書かれているとおり、API GatewayからLambdaを呼ぶ許可の置き換えが反映されるまでの時間だった。

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 最初の30回では、バージョン1が27回、バージョン2が3回だった。Greenは基準の3件に届いたが、コールドスタートを除くと2件しか比べられないので、30回呼び足した（バージョン1が28回、バージョン2が2回）
  - ログを集計した結果（呼び足した分を含む）

| | バージョン1（Blue） | バージョン2（Green） |
|---|---|---|
| ログの`Using model:` | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-micro-v1:0` |
| 呼び出しの回数 | 56 | 5 |
| エラー | 0 | 0 |
| `Duration`の中央値（コールドスタートを除く） | 561 ms | 491 ms |
| `Duration`の最大 | 2063 ms | 593 ms |
| `stopReason` | すべて`end_turn` | すべて`end_turn` |

- 2-1 切り替えたか、切り戻したか、その理由：切り替えた。Greenはエラーが0件で、応答時間の中央値はBlueより短く、回答も途中で切れていなかった。3つの基準をすべて満たした。切り替えたあと、30回の呼び出しはすべてバージョン2だった
- 2-1 切り戻しにかかった時間：Terraformで`stable_version`を`"1"`に戻すのに46.0秒かかった（planが23.7秒、applyが22.3秒）。そのあとの10回の呼び出しは、すべてバージョン1だった。古いバージョンは消えずに残っているので、作り直さずに戻せた
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2`は3.4秒で終わった（Terraformの13分の1ほど）
  - そのあとの`terraform plan`には、`function_version = "2" -> "1"`（`Plan: 0 to add, 1 to change, 0 to destroy.`）と、実物とコードのずれが出た
  - コードのほう（バージョン1）にそろえた。`terraform.tfvars`の`stable_version`が、承認した状態の記録だからである。ずれを残すと、次に誰かが別の目的でapplyしたときに、気づかないうちにバージョン1へ戻ってしまう。緊急時にCLIで戻した場合も、すぐにコードの値を同じに直すか、applyでコードの値に戻して、ずれを残さないのがよいと考えた。そろえたあとの`terraform plan`は`No changes.`だった
- 2-2 使った AI と、指示（貼り付け）：コマンドを実行する前に確認を求めるAIのコーディングエージェント（自動承認は使っていない）。課題の指示の例を、次の内容で使った

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

Green の変更：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：
  - 報告：実行先は`allowed_account_ids`と同じアカウントで、ロールはStudent。変更は`index.py`の1行（`maxTokens`を512から16）と`terraform.tfvars`。`model_id`は2-1のGreen（nova-micro）が残っていたので、Blueと同じnova-liteに戻した（Blueとの違いを1か所にするため）。planは`Plan: 0 to add, 2 to change, 0 to destroy.`で、Lambdaの`source_code_hash`と`MODEL_ID`の更新（バージョン3ができる）と、エイリアスの`additional_version_weights`の追加。削除と置き換えは無し
  - 判断：承認した。削除と置き換えが無く、変わるのはLambdaとエイリアスだけだった
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - 報告：最初の30回ではGreenが1件だったので、基準どおり30回ずつ2回呼び足した。集計は次のとおり。エラー0件と応答時間の基準は満たすが、Greenの5件すべてが`stopReason: max_tokens`で、出力が16トークンで止まっている（"…If you have any questions or need"で文の途中で切れる）。基準を満たさないので、切り戻しを提案する

| | バージョン1（Blue） | バージョン3（Green） |
|---|---|---|
| 呼び出しの回数 | 85 | 5 |
| エラー | 0 | 0 |
| `Duration`の中央値・最大（コールドスタートを除く） | 554 ms・1564 ms | 430 ms・682 ms |
| `stopReason` | すべて`end_turn` | すべて`max_tokens` |
| 出力トークン数 | 31〜55 | すべて16 |

  - 判断：切り戻しにした。エラーの件数と応答時間だけを見ると、Greenはむしろ速く見える。回答の中身と`stopReason`を見て、初めて失敗だと分かった
- 2-2 ③ 切り替えの報告と、自分の判断：
  - 報告：`canary_weight`を0にする切り戻しのplanは`Plan: 0 to add, 1 to change, 0 to destroy.`で、エイリアスの`routing_config`（`"3" = 0.1`）が消えるだけ。Lambdaの関数は変わらない
  - 判断：承認した。applyは13.9秒で終わり、エイリアスは`"FunctionVersion": "1"`で振り分けが無くなった。30回の呼び出しは、すべてバージョン1だった。これで完了とした
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - 3回とも、AIは承認の前で止まり、承認したplanのファイルだけを`terraform apply`に渡した。`-auto-approve`やdestroyは使わなかった
  - ルールの解釈で1か所、自分の判断を入れた点があった。AIは①の前に、`model_id`をnova-microからnova-liteに書き戻した。Greenの変更を1か所にするためで、`terraform.tfvars`の変更はルールで許されている。①の報告に書かれていたので、そこで確かめた
  - Greenが1件だけのときに、AIは止まらずに30回呼び足した。基準に"3件未満なら呼び足す"と書いていたためで、基準を先に決めておくと、AIの動きも予想どおりになった
  - 2-1との違いは、判断の材料を自分で集めるか、報告として受け取るかである。報告の表は見やすかったが、`stopReason`の行が無ければ、エラー0件・速いという数字だけで切り替えを承認していたと思う。AIに報告させるときは、何を報告の表に入れさせるかまで、人が決める必要がある

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 38 destroyed.`（`terraform plan -destroy -out=destroy.tfplan`で削除の対象が38件すべて削除だけであることを確かめてから、その計画を`terraform apply destroy.tfplan`で適用したので、`Destroy complete!`ではなくこの表示になった。）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（Versionsが50件、DeleteMarkersが33件）
- そのほか：発展1でSecrets Managerに保存した`simplechat/gemini-api-key`を、`aws secretsmanager delete-secret --force-delete-without-recovery`で削除した。最後に、S3・CloudFront（ディストリビューションとOAC）・Lambda・API Gateway・Cognito・CloudWatch Logs・IAMロール・Secrets Managerに、`simplechat`のリソースが0件であることをAWS CLIで確かめた
