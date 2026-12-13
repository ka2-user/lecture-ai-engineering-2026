# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-a692c916c154b5a0643bff91a7"
- STEP 4 の `cloudfront_distribution_id`：ENIMOS4M05BWB
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-13T07:02:45.781000+00:00 2026/12/13/[$LATEST]b278e22ce2d84bf9b63e0c25f87f9e72 Using model: us.amazon.nova-lite-v1:0
2026-12-13T07:02:50.214000+00:00 2026/12/13/[$LATEST]b278e22ce2d84bf9b63e0c25f87f9e72 Bedrock response: {"output": {"message": {"content": [{"text": "このチャットでは、さまざまなことができます。以下にいくつかの例を挙げます：\n\n1. **情報提供**: 一般的な知識、科学、歴史、技術など幅広いトピックに関する質問に答えることができます。\n\n2. **学習サポート**: 数学、物理、化学、言語学習など、学問的な質問や問題の解説をお手伝いします。\n\n3. **プログラミングの質問**: プログラミング言語（Python、JavaScript、C++など）に関する質問やコードのデバッグ、アルゴリズムの説明などをサポートします。\n\n4. **アドバイス**: キャリアのアドバイス、時間管理、生産性の向上など、日常生活におけるアドバイスを提供します。\n\n5. **クリエイティブなサポート**: 文章の書き方、アイデア出し、物語のプロット構想など、クリエイティブな活動に関するサポートをします。\n\n6. **エンターテイメント**: 映画、音楽、本、ゲームに関する情報やおすすめを共有します。\n\n7. **翻訳**: いくつかの言語での翻訳を支援します。\n\n8. **趣味や興味に関する話題**: スポーツ、旅行、料理、ガーデニングなど、様々な趣味や興味に関する情報や話題を提供します。\n\n質問やトピックがあれば、お気軽にお知らせください。できるだけお手伝いします！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 305, "totalTokens": 313, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T07:02:50.216000+00:00 2026/12/13/[$LATEST]b278e22ce2d84bf9b63e0c25f87f9e72 REPORT RequestId: 082e4d52-9cc7-43f0-8484-2db63ea9ce7f     Duration: 6376.67 ms    Billed Duration: 6727 ms        Memory Size: 128 MB     Max Memory Used: 92 MB   Init Duration: 350.28 ms
```text

```

- 気づき・疑問：AWSの基本的な流れについて学ぶことができた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWSの基本的な流れについて学んだ
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作範囲まで行うことができた。公開範囲についても指定通り確認を実施。
月額の費用は利用状況によるが、今回の結果から入力を8トークン、出力を300トークンとし、月間1万回利用と仮定すると、入力と出力で毎月約１ドル。S3の利用やCloudFromtの利用は無料枠の範囲内に収めることができるので、月額としては合計して１ドル程度と試算する。
- AI ツールを使った箇所と、自分で確かめた範囲：今回は検索にはAIを使用したが、動作状況は自分で確かめた。
- 気づき・疑問：AWSの動作については一通り確認することができた。コーディングに活用するなどしていけば当然トークン量は急激に増えていくことになるので、利用状況のチェックが必要となる。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット [ID] を削除しました。 