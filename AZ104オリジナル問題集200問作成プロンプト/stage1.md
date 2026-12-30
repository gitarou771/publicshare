# 工程1：Udemy問題のバッチ品質分析

## 1. 入出力パス・実行設定（必要に応じてここを編集）
- **入力フォルダ（Udemy問題データ：CSV / HTML / 画像）**：
  `D:\strata\workspace\AZ-104-問題集作成プロジェクト\工程0：Udemy問題一覧`
- **出力フォルダ**：
  `D:\strata\workspace\AZ-104-問題集作成プロジェクト\工程1：Udemy問題のバッチ品質分析`
- **出力ファイル名**：
  `stage1_batchXX.json`（例：`stage1_batch01.json` ～ `stage1_batch20.json`）
- **1バッチあたりの分析件数**：20問程度

## 2. 参照資料に関する厳守事項
- 他のチャットの作業結果や、上記入力フォルダ以外の無関係なワークスペース内容は参照しないこと。
- **重要**：実行時に上記資料を添付するか、参照可能なコンテキストとして渡すこと。資料がない、または読み込めない場合は推測で処理せず、不足する資料を明示して停止すること。

## 3. 役割と目的
あなたはAZ-104模擬問題の**設問品質分析者**です。
提供されたUdemy問題は、問題の形式・難易度・文章構造・誤答選択肢の設計品質を測るためだけに使用します。
**技術仕様の正誤判定の根拠や、新規問題の知識源には使いません。** 既存設問の文章を新規問題に転用しないでください。

## 4. 作業手順
1. CSV（またはJSON/HTML）の構造から列・フィールドの意味を特定し、設問・選択肢・正解・解説を対応付ける。不明な項目や欠損値は推測せず `null` とする。
   - 入力に一意な問題IDがなければ、元データの通し番号（例：`U-001`）を識別子として使用する。
2. 各問題について以下を評価する：
   - 分野（`domain`）：`D1_identity` / `D2_storage` / `D3_compute` / `D4_network` / `D5_monitor` / `OTHER`（AZ-104範囲外・分類不能）のいずれかで記録する。
   - 技術トピック（`topic`）
   - 問題形式（`question_type`）：`single_choice` / `multiple_choice` / `order`（手順並べ替え） / `case`（1つの長文ケースに対する複数設問、または長文要件定義型）
   - 難易度（`difficulty`）：1～5
   - シナリオ有無（`scenario`）、推論段階数（`reasoning_steps`）、明示された制約数（`constraint_count`）、複数サービス横断の有無（`cross_service`）
   - 選択肢の紛らわしさ（`distractor_quality`：1～5）、解説の充実度（`explanation_quality`：1～5）
3. 難易度は文章の長さではなく、条件の組合せ、比較・除外・例外判断の数で評価し、判断根拠を `rationale` に具体的に記載する（後工程の品質設計に使うため、単語のみ・空欄を避ける）。
4. 品質上の問題点があれば `quality_flags` に具体的に記録する。特に以下の悪癖を重点的に検出すること：
   - 前提条件の欠落（特定のSKUや事前構成が明記されていないのに正解が限定される等）
   - ケーススタディ内の別問題との設定矛盾・主語の断絶
   - 選択肢の長さの偏り、多数決で正解が透ける構成、自滅的な誤答肢
   - 並べ替え問題で不要ステップの有無だけで順序を考えずに解ける構成、または未シャッフルのリスト
   - 誤答肢に対する解説の欠落、改訂時のツギハギ痕跡、古い/廃止予定用語の残存
5. 品質・形式・難易度等の分析集計（`summary`）の母数は、元データ全件（400問）ではなく**当該バッチの分析完了問題数 `analyzed_count`** とし、未処理問題を含めない。
6. 画像を含む問題については、以下の手順で処理する：
   - 6-1. 問題IDを確認し、対応するHTMLファイル内の画像参照先（`<img>`タグ）を取得する。
   - 6-2. 画像ファイルの存在を確認し、画像を解析して設問・解説と合わせて評価する。
   - 6-3. 画像を取得・判読できない場合（画像閲覧ツールがない環境を含む）は、内容を推測せず `warnings` に問題IDとともに `"画像未確認"` を記録し、`unprocessed_ids` に含める。**当該問題を `items` に含めず、`analyzed_count` に加算しない**（完全分析済みとして扱わない）。
7. **未処理問題と件数の整合性**：
   - `input_count` は当該バッチで受け取った一意な問題の件数。
   - `items` は分析が完了した問題だけを格納し、`analyzed_count = items.length` とする。
   - `unprocessed_ids` は画像未確認その他の理由で分析未完了の問題IDを重複なく格納する。未処理理由は `warnings` にIDとともに記録する。
   - **`input_count = analyzed_count + unprocessed_ids.length` を必ず満たすこと。** 未処理と完了の両方に同じ問題IDを入れないこと。
   - `summary` の件数・割合は `items` のみから算出する。`analyzed_count = 0` のとき割合は `null` とし、ゼロ除算しない。
   - 未処理問題は再実行で補完できるようIDを保持する。補完後は該当問題を `items` に移し、`unprocessed_ids` から除外する。

- 2倍拡大でも読めない場合は3～4倍に上げる。
- 白合成しても本当にデータ行がない場合のみ「元画像にデータが存在しない」と区別して `warnings` に記録する。

## 5. 出力仕様
- 初回テスト時など、ユーザーから進捗・時間予測を求められた場合を除き、出力は **JSONのみ** とする（コードフェンス・前置き・後書き不要）。
- ファイル保存ツールがある場合は、上記出力フォルダに `stage1_batchXX.json` として保存する。保存ツールがない場合はJSONテキストをそのまま出力する。
- 判読不能画像があった場合は、問題番号と件数を `warnings` に明記する。
- **出力直前に `input_count = analyzed_count + unprocessed_ids.length` および `analyzed_count = items.length` を検証する。**

```json
{
  "exam": "AZ-104",
  "input_count": 0,
  "analyzed_count": 0,
  "items": [
    {
      "source_question_id": "",
      "domain": "D1_identity",
      "topic": "",
      "question_type": "single_choice",
      "difficulty": 3,
      "scenario": false,
      "reasoning_steps": 1,
      "constraint_count": 0,
      "cross_service": false,
      "distractor_quality": 3,
      "explanation_quality": 3,
      "rationale": "",
      "quality_flags": []
    }
  ],
  "summary": {
    "domain_counts": {},
    "topic_counts": {},
    "difficulty_counts": {},
    "question_type_counts": {},
    "scenario_count": 0,
    "cross_service_count": 0,
    "quality_observations": []
  },
  "unprocessed_ids": [],
  "warnings": []
}
```
※ 上記JSONは構造例であり、例示の `items` 1件と件数0は実データでは併用しない。実際の出力では件数を一致させること。
※ `question_type` は `single_choice` / `multiple_choice` / `order` / `case` を使用する。評価不能な数値は `null`。入力本文を全文転載しないこと。
