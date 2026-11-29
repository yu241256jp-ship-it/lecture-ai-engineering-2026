# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：E4UGJRE3OB8L7
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：REPORT RequestId: 3ee9d434-d407-45cd-a3db-2c9a0f9c578c        Duration: 2535.36 msBilled Duration: 2879 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 342.68 ms

```text

```

- 気づき・疑問：AWSを使うとタイムアウトやログ管理などが簡単にできる事がわかった。

## 宿題

<!-- 基礎・実装・発展1・発展2のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

<!-- 実装に取り組んだ場合だけ書きます。 -->

- 変更したところと理由：モデル変更時に Terraform の差分がどのように表示されるか確認するため、
model_id を nova-lite から nova-micro に変更した。
- plan の差分（最後の行と、変わるリソース）：
Outputs:

api_gateway_url = "https://ecl67jhsvd.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "521713274418"
aws_region = "us-east-1"
chat_api_endpoint = "https://ecl67jhsvd.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E4UGJRE3OB8L7"
cloudfront_url = "https://d2ho3e8a6qsw5t.cloudfront.net"
model_id = "us.amazon.nova-micro-v1:0"
user_pool_client_id = "5s1pmk490our75b0a8lbal7ebq"
user_pool_id = "us-east-1_XTECrlRAO"
website_bucket_name = "simplechat-web-70b5a88ab50ec4b98d1f976364"
- 変更の前後の結果（同じ質問での違い）：
変更前：
桃太郎は日本の民話に登場する英雄で、悪い鬼を退治するために旅に出る。桃から生まれた少年で、犬・猿・雉という動物の友人たちと共に、鬼退治に挑む。最後には鬼たちを倒し、平和を取り戻すとともに、農民の生活を豊かにした。


変更後：
桃太郎は、日本の民話に登場する英雄です。彼は桃から生まれ、悪 spirits（鬼たち）が支配する鬼ヶ島を征伐するために旅に出ます。そこで出会った猿、犬、キジの仲間たちと協力して鬼たちを倒し、平和を取り戻します。

- 戻し方（実際に戻した場合はその結果）：
桃太郎は日本の民話に登場する英雄で、悪い鬼を退治するために旅に出る。桃から生まれた少年で、犬・猿・雉という動物の友人たちと共に、鬼退治に挑む。最後には鬼たちを倒し、平和を取り戻すとともに、農民の生活を豊かにした。
### 発展1 の記録

<!-- 発展1 に取り組んだ場合だけ書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：

### 発展2 の記録

<!-- 発展2 に取り組んだ場合だけ書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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
