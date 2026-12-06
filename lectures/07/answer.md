# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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
      + source_code_hash               = "yr8KS91rKOG5qhpSU52R/WVXcLel5qjRTdAml51NOro="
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

```text

```

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E35R3AAT60KM1K"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-06T05:25:00.355000+00:00 2026/12/06/[$LATEST]cc55172f4d7b42a1b9444c7d17d3ad51 Using model: us.amazon.nova-lite-v1:0
2026-12-06T05:25:03.284000+00:00 2026/12/06/[$LATEST]cc55172f4d7b42a1b9444c7d17d3ad51 Bedrock response: {"output": {"message": {"content": [{"text": "日本の税関は、国境を越えた物品の輸入・輸出を管理し、関税や規制を適切に実施する役割を担っています。税関職員は、輸入品の正確な税金を徴収し、不正な物品の流通を防止します。また、公衆衛生や安全保障を守るために、危険物や規制対象品目の取り締まりも行います。さらに、貿易の円滑化と国民の利益保護のために、正確な情報提供と効率的な手続きを行っています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 137, "totalTokens": 152, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T05:25:03.287000+00:00 2026/12/06/[$LATEST]cc55172f4d7b42a1b9444c7d17d3ad51 REPORT RequestId: 8698487e-05a0-43db-9908-7a83b7fea72f    Duration: 4690.51 ms    Billed Duration: 5034 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 343.28 ms

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
基礎

- やったこと：
改めてコンソール画面やterraformのコマンドを入力することで状況を確認の上、指示のあった事項を確認した

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
## 1. 動作
Terraformを用いてAWS上に生成AIチャットアプリケーション（SimpleChat）を構築し、Webブラウザから質問を送信することで、正常に回答が得られることを確認した。
また、Amazon CloudWatch Logsを用いて、使用モデル、入出力トークン数及びLambdaの実行時間等を確認した。

### （1）動作確認結果

| 項目           | 確認結果                     |
| ------------ | ------------------------ |
| 実行日時         | 2026年12月6日14時25分頃（日本時間）  |
| AWSリージョン     | 米国東部（バージニア北部、us-east-1）  |
| 使用モデル        | Amazon Nova Lite         |
| モデルID        | us.amazon.nova-lite-v1:0 |
| 使用API        | Bedrock InvokeModel API  |
| Lambdaランタイム  | Python 3.14              |
| 入力トークン数      | 15                       |
| 出力トークン数      | 137                      |
| 合計トークン数      | 152                      |
| 最大出力トークン数の設定 | 512                      |
| Temperature  | 0.7                      |
| Top P        | 0.9                      |
| Lambda実行時間   | 4,690.51 ms              |
| Lambda初期化時間  | 343.28 ms                |
| Lambda課金対象時間 | 5,034 ms                 |
| Lambda割当メモリ  | 128 MB                   |
| 最大メモリ使用量     | 92 MB                    |
| 実行結果         | 正常終了                     |

### （2）質問及び回答

**質問内容**
日本の税関の役割を200文字程度で説明してください。

**生成AIからの回答**
日本の税関は、国境を越えた物品の輸入・輸出を管理し、関税や規制を適切に実施する役割を担っています。税関職員は、輸入品の正確な税金を徴収し、不正な物品の流通を防止します。また、公衆衛生や安全保障を守るために、危険物や規制対象品目の取り締まりも行います。さらに、貿易の円滑化と国民の利益保護のために、正確な情報提供と効率的な手続きを行っています。

## 2. 公開範囲
本アプリケーションは、Amazon CloudFrontを通じてWeb画面を配信し、Amazon Cognitoによってユーザー認証を行う構成となっている。
また、Amazon API GatewayにCognitoの認証機能を組み合わせることで、認証されたユーザーのみがチャット機能を利用できるようにしている。

### （1）Web画面の公開範囲
ブラウザのシークレットモードを使用し、Terraformの出力値であるcloudfront_urlにアクセスしたところ、ログイン画面が表示されることを確認した。
このことから、Web画面のURL自体はインターネット上に公開されており、未認証のユーザーであってもログイン画面にアクセスできることを確認した。
一方、チャットAPIを利用するためには、Cognitoによる認証を受ける必要がある。

### （2）APIの公開範囲
認証情報を付与せずにAPI GatewayのチャットAPIに直接アクセスしたところ、以下のHTTPステータスコードが返却されることを確認した。
HTTP 401 Unauthorized
このことから、APIのURL自体はインターネット上に公開されているものの、認証情報を持たないユーザーからのチャットAPIへのアクセスは拒否されることを確認した。
したがって、第三者がAPIのURLを知っていたとしても、認証情報なしで生成AIの推論機能を利用することはできない構成となっている。

### （3）サインアップの公開範囲
以下のコマンドを実行し、Amazon CognitoのUser Poolの設定内容を確認した。
`terraform state show aws_cognito_user_pool.chatbot`

確認した設定内容は以下のとおりである。
```
admin_create_user_config {
    allow_admin_create_user_only = true
}
```
allow_admin_create_user_onlyがtrueに設定されていることから、一般ユーザーによる自由なサインアップは許可されておらず、管理者のみがユーザーアカウントを作成できる設定となっていることを確認した。

### （4）公開範囲の確認結果

| 対象              | 公開範囲・確認結果                  |
| --------------- | -------------------------- |
| Web画面のURL       | インターネット上に公開                |
| ログイン画面          | 未認証ユーザーでも表示可能              |
| チャット機能          | Cognitoによる認証を受けたユーザーのみ利用可能 |
| チャットAPIのURL     | インターネット上に公開                |
| 認証情報なしでのAPI利用   | HTTP 401 Unauthorizedにより拒否 |
| 一般ユーザーによるサインアップ | 設定上、不可                     |
| ユーザーアカウントの作成    | 管理者のみ可能                    |

以上の確認結果から、本アプリケーションはWeb画面及びAPIのURLをインターネット上に公開しつつ、生成AIの利用については認証されたユーザーに限定する構成となっていることを確認した。

### （5）セキュリティ上の特徴

Terraformのリソース一覧から、以下のセキュリティ対策に関連するリソースが構築されていることを確認した。

- Cognitoによるユーザー認証
- API GatewayにおけるCognito Authorizer
- CloudFrontによるHTTPS通信
- Origin Access Control（OAC）によるS3へのアクセス制御
- S3のパブリックアクセスブロック
- IAMロールによるLambda及びBedrockのアクセス権限管理
- CORSによるブラウザのクロスオリジンアクセス制御
- CloudWatch Logsによる実行状況の記録

## 3. 構成
terraform state listを実行し、Terraformで管理されているAWSリソースの一覧を確認した。

| 役割                       | AWSサービス         | Terraformリソース                                    |
| ------------------------ | --------------- | ------------------------------------------------ |
| Web画面の保存                 | S3              | aws_s3_bucket.website                            |
| HTMLファイルの配置              | S3              | aws_s3_object.index_html                         |
| CSS及びJavaScriptの配置       | S3              | aws_s3_object.frontend                           |
| アプリケーション設定の配置            | S3              | aws_s3_object.config_js                          |
| Web画面のHTTPS配信            | CloudFront      | aws_cloudfront_distribution.website              |
| CloudFrontからS3へのアクセス制御   | CloudFront      | aws_cloudfront_origin_access_control.website     |
| S3へのアクセス権限管理             | S3              | aws_s3_bucket_policy.website                     |
| S3の一般公開防止                | S3              | aws_s3_bucket_public_access_block.website        |
| S3のCORS設定                | S3              | aws_s3_bucket_cors_configuration.website         |
| ユーザー管理                   | Cognito         | aws_cognito_user_pool.chatbot                    |
| 認証クライアントの設定              | Cognito         | aws_cognito_user_pool_client.chatbot             |
| 利用ユーザーの登録                | Cognito         | aws_cognito_user.allowed[0]                      |
| REST APIの提供              | API Gateway     | aws_api_gateway_rest_api.chatbot                 |
| チャット用URLの定義              | API Gateway     | aws_api_gateway_resource.chat                    |
| POSTリクエストの受付             | API Gateway     | aws_api_gateway_method.chat_post                 |
| APIの認証                   | API Gateway     | aws_api_gateway_authorizer.cognito               |
| Lambdaへのリクエスト連携          | API Gateway     | aws_api_gateway_integration.chat_post            |
| APIのデプロイ                 | API Gateway     | aws_api_gateway_deployment.chatbot               |
| APIの公開ステージ               | API Gateway     | aws_api_gateway_stage.prod                       |
| CORSプリフライトリクエストの処理       | API Gateway     | aws_api_gateway_method.options等                  |
| APIエラー時のCORSヘッダー設定       | API Gateway     | aws_api_gateway_gateway_response.cors            |
| バックエンド処理                 | Lambda          | aws_lambda_function.chat                         |
| API GatewayからのLambda実行許可 | Lambda          | aws_lambda_permission.api_gateway                |
| Lambda実行権限               | IAM             | aws_iam_role.chat_lambda                         |
| Bedrock呼び出し権限            | IAM             | aws_iam_role_policy.chat_lambda_bedrock          |
| Lambda基本実行権限             | IAM             | aws_iam_role_policy_attachment.chat_lambda_basic |
| 生成AIによる回答生成              | Bedrock         | 既存の基盤モデルをAPI経由で利用                                |
| ログ管理                     | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda             |

## 4. 月額試算

### （1）利用条件
利用者100人が、1人当たり1日10回、月20日間利用することを想定した。
また、1回当たりの入力及び出力トークン数については、CloudWatch Logsで確認した実測値を使用した。

| 項目            | 前提条件                     |
| ------------- | ------------------------ |
| 利用者数          | 100人                     |
| 1人当たりの質問数     | 10回／日                    |
| 月間利用日数        | 20日                      |
| 月間質問数         | 20,000回                  |
| 1回当たりの入力トークン数 | 15                       |
| 1回当たりの出力トークン数 | 137                      |
| 月間入力トークン数     | 300,000                  |
| 月間出力トークン数     | 2,740,000                |
| 使用モデル         | Amazon Nova Lite         |
| モデルID         | us.amazon.nova-lite-v1:0 |
| 呼び出し元リージョン    | us-east-1                |
| 為替レート（仮定）     | 150円／USD                 |

月間質問数は、以下の計算により算出した。
100人 × 10回 × 20日 ＝ 20,000回／月

### （2）推論料金の単価
Amazon Nova Liteの標準オンデマンド推論料金として、以下の参考単価を用いた。
| 項目     | 1,000トークン当たり | 100万トークン当たり |
| ------ | ------------ | ----------- |
| 入力トークン | 0.00006 USD  | 0.06 USD    |
| 出力トークン | 0.00024 USD  | 0.24 USD    |

料金参照先：Amazon Bedrock公式料金ページ
[https://aws.amazon.com/bedrock/pricing/](https://aws.amazon.com/bedrock/pricing/)

### （3）月額推論料金の算出
月額推論料金は、以下の計算式により算出した。
月額推論料金 ＝ 月間質問数 ×（1回当たりの入力トークン数 × 入力単価 ＋ 1回当たりの出力トークン数 × 出力単価）

**① 入力トークン料金**
20,000回 × 15トークン ÷ 1,000 × 0.00006 USD
＝ 0.018 USD／月

**② 出力トークン料金**
20,000回 × 137トークン ÷ 1,000 × 0.00024 USD
＝ 0.6576 USD／月

**③ 合計推論料金**
0.018 USD ＋ 0.6576 USD
＝ 0.6756 USD／月

**④ 日本円への換算**
0.6756 USD × 150円
＝ 101.34円／月

### （4）試算結果
| 項目       | 月額（USD） | 月額（日本円） |
| -------- | ------- | ------- |
| 入力トークン料金 | 0.0180  | 2.70円   |
| 出力トークン料金 | 0.6576  | 98.64円  |
| 合計       | 0.6756  | 101.34円 |

以上の条件において、月間20,000回の質問に対するAmazon Bedrockの推論料金は、月額約101円、年間約1,216円と試算された。
また、1回当たりの推論料金は約0.0051円となった。

### （5）利用規模による料金への影響
1人当たりの質問回数及び入出力トークン数を一定とした場合、利用者数の増加に伴い、推論料金は比例して増加する。

| 利用者数     | 月間質問数       | 月額推論料金（USD） | 月額推論料金（日本円） |
| -------- | ----------- | ----------- | ----------- |
| 10人      | 2,000回      | 0.06756     | 約10円        |
| 100人     | 20,000回     | 0.6756      | 約101円       |
| 1,000人   | 200,000回    | 6.756       | 約1,013円     |
| 10,000人  | 2,000,000回  | 67.56       | 約10,134円    |
| 100,000人 | 20,000,000回 | 675.60      | 約101,340円   |
今回のような短い質問及び回答を前提とした場合、Amazon Nova Liteを利用することで、比較的低い推論料金で多数のユーザーに生成AI機能を提供できると考えられる。

- AI ツールを使った箇所と、自分で確かめた範囲：
コマンドは頂いた内容からすべて自分で実行して内容を確認した。
実行結果について不明な点もあったことから、AIを用いて実施結果について解説してもらった。

- 気づき・疑問：
今回の演習を通じて、Amazon Bedrock、Lambda、API Gateway、Cognito、CloudFront及びS3等のAWSマネージドサービスを組み合わせることで、生成AIを利用したWebアプリケーションを構築できることを確認した。
従来のWebシステムでは、Webサーバー、アプリケーションサーバー及びユーザー管理用のデータベース等を構築し、OSやミドルウェアの更新、脆弱性対応及びサーバーの稼働管理等を行う必要がある。
これに対し、今回のサーバーレス構成では、AWSが提供するマネージドサービスを活用することで、インフラの構築及び運用管理に係る負担を軽減できると考えられる。
一方、アプリケーション自体や依存ライブラリの脆弱性対応、IAMの権限管理、各サービスの設定内容の確認等については、引き続き利用者側で対応する必要がある。

また、Terraformを用いることで、複数のAWSサービスにまたがるシステム構成をコードとして管理できることを確認した。
Terraform state list及びterraform state showを使用することで、管理対象となっているリソースの一覧や個別の設定内容を確認できた。
従来の手動によるインフラ構築と比較して、環境の再現性の確保、構成変更の管理及び複数環境への展開等が容易になると考えられる。

今回のアプリケーションでは、CloudFrontによってWeb画面をインターネット上に公開しつつ、Cognito及びAPI Gatewayによって生成AIの利用を認証済みユーザーに限定している。
実際に、ブラウザのシークレットモードでアクセスした場合にはログイン画面が表示され、認証情報を付与せずにAPIへ直接アクセスした場合にはHTTP 401 Unauthorizedが返却されることを確認した。
また、Cognitoの設定により、一般ユーザーによるサインアップが禁止されていることを確認した。

実際に認証部分を自ら作成するのは困難が伴うと思料されるため、マネージドサービスを使用することが重要であることはよく理解できた。
当該機能を使用することで、簡単に認証機能を設けることができることが理解できた。

今回の実測値を基に試算した結果、Amazon Nova Liteを利用した短い質問及び回答については、月間20,000回の利用を想定した場合でも、推論料金は月額約101円となった。
この結果から、用途に適した比較的小規模な生成AIモデルを選択することで、推論料金を低く抑えられる可能性があることを確認した。

今回取得したCloudWatch Logsには、ユーザーの質問内容及び生成AIの回答全文が記録されていた。
開発及び動作検証の段階では、質問及び回答の内容をログに記録することは、障害調査や動作確認の観点から有用である。
一方、企業や行政機関等において実運用する場合には、ユーザーが入力した機密情報や個人情報がログに記録される可能性があることがわかったため、注意を要する。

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
