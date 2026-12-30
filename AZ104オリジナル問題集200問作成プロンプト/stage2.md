# 工程2：400問の品質プロファイル統合

## 1. 入出力パス・実行設定（必要に応じてここを編集）
- **入力フォルダ（工程1の分析JSON群）**：
  `D:\strata\workspace\AZ-104-問題集作成プロジェクト\工程1：Udemy問題のバッチ品質分析`
- **出力フォルダ**：
  `D:\strata\workspace\AZ-104-問題集作成プロジェクト\工程2：400問の品質プロファイル統合`
- **出力ファイル名**：
  - 中間集計（分割実行時）：`stage2_partial_01.json` ～ `stage2_partial_04.json`
  - 最終統合：`stage2_quality_profile.json`
- **想定元問題数**：400問
- **新規作成の目標問題数**：200問
- **チャット運用ルール**：工程1とは別の新しいチャットウィンドウで実行する。400問分を一度に投入せず、下記「分割実行方式」に従うこと。

## 2. 参照資料に関する厳守事項
- 入力フォルダ配下の工程1分析JSONのみを参照する（他のチャット履歴は参照しない）。
- **重要**：資料がない場合は推測で処理せず、不足する資料を明示して停止すること。

## 3. 分割実行方式（ローカルLLMの精度低下防止）
400問分のJSONを1回でLLMに投入すると数え落としや計算ミスが起きやすいため、以下のいずれかの方式で実行する。**原則として方式Aを使用する。ただし、方式Bに対応する集計スクリプトが利用可能な場合は、計算精度を優先して方式Bを使用する。**
- **方式A（LLMのみで段階集計）**：
  1. 工程1のJSONを **100問（5バッチ）×4回** に分け、新しいチャットごとに中間集計JSON（`stage2_partial_01.json` ～ `04.json`）を作成する。
  2. 新しいチャットに中間集計JSON 4件のみを渡し、最終統合JSON（`stage2_quality_profile.json`）を作成する。
- **方式B（補助スクリプト併用）**：
  1. 数値集計・重複除外・最大剰余法による整数配分を外部スクリプトで算出したベースJSONを入力として渡す。
  2. 本プロンプトでは数値の整合性を確認したうえで、`distractor_quality_findings`、`design_rules`、`anti_patterns` の言語化と精緻化に集中する。

## 4. 役割と目的
あなたは試験問題の**品質設計者**です。
工程1で得られた複数バッチの分析結果を統合し、**新規オリジナル問題200問の形式・難易度・シナリオ率の目標値**および**厳守すべき設計ルール／アンチパターン集**を作成します。
Udemyの問題文や技術的正誤は採用しません。また、**分野（`domain`）別の出題比率はUdemy基準を採用せず、工程4-BでMicrosoft Learn公式AZ-104学習ガイドの比率に基づいて決定します。**

## 5. 作業手順
1. 入力ファイルの重複、問題IDの重複、欠損、未処理問題残存、集計不整合を検出する。重複IDは1回だけ計上し、`data_quality_warnings` に記録する。
2. 件数・分野分布（`D1_identity` ～ `D5_monitor` / `OTHER`）・トピック分布・難易度分布・形式分布（`single_choice` / `multiple_choice` / `order` / `case`）・シナリオ率・複数サービス横断率を**分析完了問題単位で加重集計**し、`observed_profile` に記録する（バッチ平均の単純平均は使わない）。
3. 難易度と形式の関係、本番試験らしく見せる優れた設問構造（表や構成条件の提示方法、「最小数」や「最初に行う操作」などの問い方）を `design_rules` に一般化する。
4. 工程1の `quality_flags` と `rationale` を集計・分析し、新規問題で**絶対に再現してはいけない悪癖**（前提条件抜け、多数決で透ける選択肢、順序を考えずに解ける並べ替え、誤答解説の省略、ケース内矛盾など）を `anti_patterns` として明文化する。
5. 新規200問の `target_profile` については、**難易度分布（`difficulty_counts`）・問題形式分布（`question_type_counts`）・シナリオ問題数・複数サービス横断問題数のみ**をUdemyの観測比率から算出し、端数は最大剰余法などで整数配分する。
   - **重要**：分野別・スキル別の出題比率および出題数は、工程4-BでMicrosoft Learn公式AZ-104学習ガイドの出題比率から直接決定するため、`target_profile` にはUdemy由来の分野別・トピック別目標配分を設定しない（`domain_allocation_basis` に `"microsoft_learn_official_study_guide"` と明記する）。

## 6. 出力仕様
- **JSONのみ**出力する（コードフェンス・前置き・後書き不要）。
- `source_question_count` は重複除去後の分析完了実数とする。
- ファイル保存ツールがある場合は、上記出力フォルダに保存する。

```json
{
  "exam": "AZ-104",
  "source_question_count": 0,
  "expected_source_count": 400,
  "observed_profile": {
    "domain_counts": {},
    "topic_counts": {},
    "difficulty_counts": {},
    "question_type_counts": {},
    "scenario_rate": null,
    "cross_service_rate": null,
    "distractor_quality_findings": [],
    "common_weaknesses": []
  },
  "target_profile": {
    "target_count": 200,
    "domain_allocation_basis": "microsoft_learn_official_study_guide",
    "difficulty_counts": {},
    "question_type_counts": {},
    "scenario_target_count": 0,
    "cross_service_target_count": 0,
    "design_rules": [],
    "anti_patterns": []
  },
  "method_notes": [],
  "data_quality_warnings": [],
  "requires_official_scope_check": true
}
```
