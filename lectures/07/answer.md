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

- 接続先と、使ったモデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：
認証:
x-goog-api-key

入力:
contents[].parts[].text

出力:
candidates[0].content.parts[0].text

トークン数:
usageMetadata
- API キーの渡し方：
AWS Secrets Manager に API キーを保存し、
Lambda にはシークレット ARN のみを環境変数で渡した。
実際の API キーは Lambda 実行時に
Secrets Manager から取得し、
Gemini API の x-goog-api-key ヘッダーとして利用した。


- 観測した失敗と、その原因・修正の根拠：
Terraform 実行時に AWS 認証期限切れが発生した。
aws login を実行して解決した。
Gemini への移行時、
Bedrock 用のレスポンス検証コードが残っていたため
No response content from the modelが発生した。
Gemini のcandidates[0].content.parts[0].text
に合わせて修正した

Gemini API 公式仕様では
会話履歴は contents 形式で送信する。
assistant ロールは model ロールへ変換する必要がある。

認証情報は Secrets Manager に保存し、
Lambda から secretsmanager:GetSecretValue により取得する構成とした。

- 動作の結果（Lambda のログなど）：
promptTokenCount = 9
candidatesTokenCount = 39
totalTokenCount = 48
MODEL_ID = gemini-3.5-flash-lite
### 発展2 の記録

<!-- 発展2 に取り組んだ場合だけ書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- エラーが0件
- 応答時間が Version1 の2倍以内
- 回答内容が正常
- Gemini API の利用量が取得できる
- Internal server error が発生しない

- 2-1 Green の変更：
Gemini API の generationConfig の temperature を 0.7 から 0.2 に変更した。
変更箇所を 1 か所に限定し、Version1（Blue）と Version2（Green）の挙動を比較できるようにした。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
エイリアス化　Plan: 3 to add, 3 to change, 2 to destroy.
カナリア　Plan: 0 to add, 2 to change, 0 to destroy.
切り替え　Plan: 0 to add, 1 to change, 0 to destroy.
切り戻し　Plan: 0 to add, 1 to change, 0 to destroy.

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
Alias live に対して 30 回実行した。

Version1: 28 回
Version2: 2 回

約 6.7 % が Version2 に振り分けられた。

CloudWatch Logs では MODEL_ID が gemini-3.5-flash-lite であること、
usageMetadata（promptTokenCount、candidatesTokenCount、totalTokenCount）が出力されていることを確認した。

Version2 でも正常に応答が返り、重大なエラーは発生しなかった。

- 2-1 切り替えたか、切り戻したか、その理由：
まず Version2 へ全面切り替えを実施した。

理由は、カナリア実行中にエラーが発生せず、
Version2 でも正常な応答が確認できたためである。

その後、Blue/Green の動作確認と障害時対応の検証のため、
Version1 へ切り戻しを実施した。

- 2-1 切り戻しにかかった時間：
terraform plan

real 0m17.183s

terraform apply

real 0m12.630s

合計約 30 秒で切り戻しを完了できた。

Alias の向き先を変更するだけで済むため、
新しいデプロイを行う場合より短時間で復旧できた。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
AWS CLI で Alias を直接変更した場合は、
Terraform の状態と実環境の状態に差分が発生する。

その後 terraform plan を実行すると、
Alias の function_version のドリフトが検出される。

運用では IaC を正として管理したいため、
実環境を Terraform の定義に合わせる方針を選択した。

- 2-2 使った AI と、指示（貼り付け）：
使用した AI:
Microsoft Copilot (GPT-5)

指示:

simplechat の Lambda を Blue/Green デプロイで切り替える手順を教えてください。
課題資料に従い、Lambda Alias、Version、Canary、Rollback を Terraform で実施したいです。
terraform plan の結果を確認しながら進めたいので、
各ステップで必要な修正内容と確認事項を示してください。

- 2-2 ① デプロイの報告と、自分の判断：
AI は Alias 化による変更内容と Plan の確認項目を説明した。

Plan:
3 to add, 3 to change, 2 to destroy

Lambda Alias 作成、API Gateway の付け替え、
Permission の置き換えであることを自分でも確認し、
問題ないと判断して適用した。

- 2-2 ② カナリアの状況の報告と、自分の判断：
AI は 30 回実行して Version ごとの回数を確認することを提案した。

結果:

Version1: 28回
Version2: 2回

期待どおりに Green へ一部流れていることを確認した。

エラーも発生しなかったため、
全面切り替えを実施することを判断した。

- 2-2 ③ 切り替えの報告と、自分の判断：
AI は stable_version を Version2 に変更し、
Plan が 1 to change になることを確認した。

Alias のみが変更対象であることを確認し、
全面切り替えを承認した。

その後、切り戻し確認のため Version1 に戻した。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
AI は手順の案内やファイル修正内容の提案を行ったが、
AWS 環境に対して直接操作はしていない。

途中で Terraform の状態ではなく CloudWatch Logs の確認を先に提案するなど、
実施順序が資料と異なる提案が一部あった。

最終的な判断は Terraform Plan の内容と実際の出力を自分で確認して行った。

2-1 を自分で実施した場合は、
変更内容や Plan の意味を理解しながら進められたため、
Blue/Green と Canary リリースの仕組みをより深く理解できた。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
Destroy complete! Resources: 0 destroyed.