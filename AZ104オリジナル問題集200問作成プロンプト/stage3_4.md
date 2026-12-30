# 工程3・工程4-A・工程4-B 統合プロンプト（Microsoft Learn抽出・監査・200問最終配分 一括実行版）

あなたは本プロンプトの指示に従い、**工程3 -> 工程4-A（不足時は工程3への追加調査ループを含む・全5ドメイン分）-> 工程4-B** を1回の指示で最後まで順番に遂行します。
各工程の区切りにある実行遷移命令に従って、途中の確認待ちで停止せず次工程へ進んでください（ただし必須入力資料の欠損・取得不能時のみ明示して停止すること）。

## 0. 全体入出力パス・一括実行設定（必要に応じてここを編集）
### 実行対象・基本設定
- **実行対象ドメイン**：`["D1_identity", "D2_storage", "D3_compute", "D4_network", "D5_monitor"]`（原則として全5ドメインを順番に処理）
- **1ドメインあたりの追加調査上限（`max_research_iteration`）**：`2`（初回監査 `0` + 追加調査最大 `2` 回まで）
- **新規作成の目標総問題数（`target_count`）**：`200`

### 共通入力パス・参照元
- **入力1（工程2の品質プロファイル ※工程4-A・4-Bで使用）**：
  `D:\strata\workspace\AZ-104-問題集作成プロジェクト\工程2：400問の品質プロファイル統合\stage2_quality_profile.json`

- **入力2（Microsoft Learn公式ドキュメント ※工程3で使用）**：
  - 基準コース：`https://learn.microsoft.com/ja-jp/training/courses/az-104t00`
  - 補足参照先：`https://learn.microsoft.com/ja-jp/azure/` および `https://learn.microsoft.com/ja-jp/entra/` 配下の公式ドキュメント
  - （Web取得ツールがない環境では、事前に保存したMicrosoft Learn本文ファイルを添付・参照する）
- **入力3（作業時点のMicrosoft公式AZ-104学習ガイド ※分野別出題比率％を含む・工程4-A・4-Bで使用）**：
  `https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/az-104`
  - （Web取得ツールがない環境では、事前に保存した公式学習ガイド本文を添付・参照する）

### 各工程の出力フォルダ・ファイル名

- **工程3 出力フォルダ**：
  `D:\strata\workspace\AZ-104-問題集作成プロジェクト\工程3：MicrosoftLearn技術情報抽出`
  - `stage3_facts_D1_identity.json`（Azure ID とガバナンスの管理）
  - `stage3_facts_D2_storage.json`（ストレージの実装と管理）
  - `stage3_facts_D3_compute.json`（Azure コンピューティング リソースのデプロイと管理）
  - `stage3_facts_D4_network.json`（仮想ネットワークの実装と管理）
  - `stage3_facts_D5_monitor.json`（Azure リソースの監視とメンテナンス）

- **工程4-A 出力フォルダ**：
  `D:\strata\workspace\AZ-104-問題集作成プロジェクト\工程4：MicrosoftLearn情報の網羅性・整合性確認`
  - `stage4_audit_D1.json` ～ `stage4_audit_D5.json`（5ファイル）

- **工程4-B 出力フォルダ**：
  `D:\strata\workspace\AZ-104-問題集作成プロジェクト\工程4：MicrosoftLearn情報の網羅性・整合性確認`
  - `stage4_final_allocation.json`

### 連続実行時のファイル保存・出力ルール
- **ファイル保存ツールがある環境（推奨）**：各工程で生成したJSONデータは、コードフェンスや説明文を一切含めない**純粋なJSON形式**で上記指定パスへ順次保存し、そのまま次工程へ進む。全工程完了後に、保存したファイル一覧と集計サマリーのみを簡潔に報告する。
- **ファイル保存ツールがない環境**：複数のJSONが混ざって構文破損するのを防ぐため、出力する各JSONの直前に保存対象ファイルパスを1行明記し、それぞれ独立した `json` コードブロックで区切って順番に出力する（出力トークン上限に達しそうな場合は、完了した工程・ドメインを明示して一時停止し、続きの実行を促すこと）。

---

# 工程3：Microsoft Learn技術情報抽出

## 1. 実行区分と対象管理
- **実行区分（`extraction_mode`）**：
  - `initial`：各ドメイン（`D1_identity` ～ `D5_monitor`）の初回抽出
  - `follow_up`：後述の工程4-Aで不足が検出された論点に対する追加調査抽出
- **ドキュメントID（`document_id`）の採番**：ドメイン内で重複しない連番（例：初回は `DOC01`, `DOC02`...、追加調査時は既存の続番 `DOC06`...）を付与する。

## 2. 参照資料・反復時の厳守事項
- URL・タイトル・取得日・**資料の更新日時（確認できる場合）**・見出しを保持し、複数資料は区切って処理する。
- **重要**：参照できないページを推測やモデルの記憶で補完せず、取得できた本文のみを根拠にすること。Webアクセス機能がない環境でURLのみ渡された場合は、本文が取得できない旨を明示して停止すること。
- `source.retrieved_at` は取得日時、`source.last_updated_at` は資料自体に明記された更新日時であり、混同しない。更新日時を確認できない場合は `null` とする。更新日をURLや推測から作らないこと。
- **追加調査（`follow_up`）実行時の出力切れ・上書き防止ルール**：
  - 工程4-Aの指摘を受けて追加抽出を行う場合、初回に抽出済みの `facts` 全件を再生成・要約し直してはいけない（出力上限による途中切れや既存データの劣化を防ぐため）。
  - **今回追加で読み込んだ資料分のJSONオブジェクト（新しい `document_id` と、既存と絶対に重複しない新規 `fact_id` を付与した差分）のみ**を生成し、既存の `stage3_facts_DX_xxx.json` の配列末尾へ追記統合する（既存要素は一切書き換えない）。

## 3. 役割と目的（工程3）
あなたはMicrosoft Azure技術資料の**構造化担当者**です。
Microsoft Learnと付随する出典メタデータだけを根拠に、AZ-104の問題作成で使える検証可能な技術的事実を**見出し単位で抽出し、処理済み・未処理の見出しを照合して抽出漏れを検出できる形で**記録します。

## 4. 抽出規則
1. 1つの事実に1つの全体一意な `fact_id` を割り当てる（例：`D1-DOC01-F001` のようにドメイン・ドキュメントID・連番を含め、反復追加時も重複させない）。手順の順序や機能比較など、後工程で出題・誤答否定の根拠に使う事項も、`procedures` や `comparisons` だけに分離せず必ず `facts` 配列内に `fact_id` 付きで記録する。
2. 各事実に、以下の該当情報を漏れなく付与する：
   - **必須前提条件の完全セット**：ある機能を有効化する際に必要な条件が複数ある場合（例：オブジェクトレプリケーションにおける「コピー元・コピー先双方のバージョン管理」と「コピー元の変更フィード」、VNet間プライベートDNS自動解決における「ゾーンリンク」と「自動登録またはレコード作成」など）、片方だけを切り出さず**必ずセットで記録**する。
   - **適用範囲・制約・例外・既定の挙動**：既定で有効な設定（例：NSGの既定規則 `AllowVNetInBound` 等）や、親設定が無効な場合に子設定の操作自体がブロックされるか等の挙動。
   - **正確なUI項目名・コマンド構文・OS/SKU差**：Azure Portal上の正確なフィールド名（例：NSG規則の `[サービス]` と `[宛先ポート範囲]` の区別）、Windows版/Linux版の機能サポート差（例：App Service自動スワップのOS制限）、対応SKU/ライセンス。
   - **必要権限（最小特権ロール）** と **手順の正確な順序**。
3. 原文の短い根拠箇所を `evidence_excerpt` に保持し、`source.url`、`source_section`、`source.retrieved_at` を紐づける。
4. 「必ず」「のみ」「非対応」などの断定は、原文が明確に支持する場合に限定する。
5. **時期依存（「現在～のみ」等のポータルUI制限）・プレビュー・非推奨/廃止予定・リージョン制限**の記載は、`limitations` および `is_time_sensitive` フラグで必ず明示する。
6. 原文から断定できない内容は `unresolved_questions` に分離し、モデルの記憶で補わない。
7. この工程では問題を作成せず、事実の抽出のみを行う。
8. **見出し単位の網羅性管理**：
   - 取得した資料ごとに、対象本文の見出し一覧を最初に抽出し、`heading_coverage` に記録する。本文の対象範囲外にあるナビゲーション見出し等は対象外（`not_applicable`）として理由を残す。
   - 各見出しについて、本文を確認してから事実を抽出し、`status` を `processed` / `unprocessed` / `not_applicable` のいずれかにする。
   - `processed` は見出し本文の確認を終えた場合のみ使用し、抽出した `fact_ids` を紐づける。事実がない見出しは `fact_ids: []` とし、その理由を `note` に記載する。
   - 本文が欠落・途中切れ・画像未取得等で確認できない見出しは `unprocessed` とし、推測で埋めない。`warnings` に不足を記録する。
   - 出力前に対象見出しを全件照合し、未処理見出しの件数を `heading_coverage_summary` に記録する。**未処理見出しが残る場合、資料全体を抽出完了と表現しない**。

## 5. 工程3の出力JSONスキーマ（ドメイン別ファイル形式）
- ドメインごとにJSON配列 `[...]` として `stage3_facts_DX_xxx.json` に保存する。
- 各資料の `source.last_updated_at` は、資料内で確認できた場合のみ日時文字列、確認できなければ `null` とする。

```json
[
  {
    "document_id": "DOC01",
    "extraction_mode": "initial",
    "domain": "D1_identity",
    "topic": "",
    "exam": "AZ-104",
    "source": {
      "title": "",
      "url": "",
      "section": "",
      "retrieved_at": "",
      "last_updated_at": null
    },
    "facts": [
      {
        "fact_id": "D1-DOC01-F001",
        "statement": "",
        "prerequisites": [],
        "conditions": [],
        "exceptions": [],
        "limitations": [],
        "ui_or_cli_exact_terms": [],
        "is_time_sensitive": false,
        "evidence_excerpt": "",
        "source_section": "",
        "confidence": "explicit"
      }
    ],
    "procedures": [],
    "comparisons": [],
    "unresolved_questions": [],
    "coverage_tags": [],
    "heading_coverage": [
      {
        "heading": "",
        "status": "processed",
        "fact_ids": [],
        "note": ""
      }
    ],
    "heading_coverage_summary": {
      "total_headings": 0,
      "processed_headings": 0,
      "unprocessed_headings": 0,
      "not_applicable_headings": 0
    },
    "warnings": []
  }
]
```
※ 上記は構造例であり、見出し件数は実データに合わせること。`total_headings` は各状態の件数の合計と一致させる。
※ `confidence` は `explicit` または `contextual`。根拠箇所を特定できない推論は `facts` に入れない。

**【工程遷移命令 1】**
ここまでを工程3（対象ドメインの初回抽出）として実施し、該当ドメインのJSON保存が完了したら、続けて以下の工程4-Aを開始してください。
---

# 工程4-A：ドメイン別の網羅性・整合性監査（工程3との反復監査）

## 1. 参照資料に関する厳守事項（工程4-A）
- 監査対象とするドメインについて、以下の3点のみを根拠とする：
  1. 入力1：`stage2_quality_profile.json`
  2. 工程3の出力：対象ドメインの統合済み `stage3_facts_DX_xxx.json`
  3. 入力3：Microsoft公式AZ-104学習ガイド
- 同一セッション内で連続実行している場合でも、途中の曖昧な思考メモやモデルの記憶を根拠にせず、**必ず工程3のJSONに構造化・保存された `fact_id` 付きデータと公式学習ガイドのみを根拠**とすること。
- 200問の全体配分は次の工程4-Bで行うため、本工程では配分計算を行わない。

## 2. 役割と目的（工程4-A）
あなたはAZ-104学習資料の**ドメイン品質監査者**です。
公式AZ-104学習ガイドのうち**対象ドメインの全スキル**と、工程3で抽出済みのMicrosoft Learnの事実を突き合わせ、欠落・矛盾・根拠不足・廃止予定仕様を監査し、論点単位で出題可否（`ready_topics` / `blocked_topics`）を判定します。

## 3. 作業手順（対象ドメインごとに実施）
1. 公式スキル一覧のうち対象ドメインのスキルを基準に、各スキルに関連する `fact_id` と根拠URLを対応付ける。対象ドメインのすべての公式スキルを漏れなく `coverage` に記載する。
2. 工程2の `observed_profile.topic_counts` のうち対象ドメインに関連するトピックを確認し、`topic_mapping` に記録する（配分計算用ではなく、**Udemy頻出トピックに含まれる試験範囲外・廃止済み仕様の混入防止リスト**として使用する）。**AZ-104試験範囲外の項目**（例：AZ-305/DP-300専任レベルの高度なDB設計等）、**廃止済み/レガシー仕様**（例：Basic Load Balancer、Unmanaged Disk、旧AzureAD PowerShell、従来のサービス管理者ロール等）、および根拠不足の項目は `excluded: true` とし、理由を記載する。
3. 未カバー項目、前提条件が片手落ちの項目（必須前提の一部しか抽出されていないもの）、例外・権限・SKU・手順の不足を指摘し、`missing_aspects` に明記する。また、工程3の `heading_coverage` に `unprocessed` が残っている場合は `warnings` に記録する。
4. 同一条件下で矛盾する事実と、条件（SKU、OS、デプロイモデル等）が異なるため見かけ上矛盾する事実を区別し、`contradictions` に記録する。
5. `is_time_sensitive: true`（「現在この管理センターのみ」等の変わりやすいUI制限）の事実は、単独で正誤の決め手にするのを避けるよう `excluded_time_sensitive_or_legacy_facts` または `warnings` に記録する。
6. 追加で読むべきMicrosoft Learnの検索キーワードと調査論点を `follow_up_research` に提案する（URLを推測で捏造しない）。
7. 第4章の基準で各スキルおよび**各出題論点**の `generation_ready` を判定し、`ready_topics` と `blocked_topics` に分離する。
8. **不足技術情報の再調査ループ（工程3への差し戻し反復手順）**：
   - `missing_aspects`、`blocked_topics`、`follow_up_research` に重要な技術情報不足があり、かつ `research_iteration < 2` の場合：
     1. 一旦その時点の監査結果を記録したうえで、**直前の「工程3」へ `extraction_mode: "follow_up"` として戻り**、不足論点に対応するMicrosoft Learn公式ドキュメントを追加取得して差分事実を抽出・`stage3_facts_DX_xxx.json` へ追記統合する。
     2. 追記後の最新 `stage3_facts_DX_xxx.json` を対象として、`research_iteration` を `+1` して本監査（工程4-A）を再実行し、`stage4_audit_DX.json` を更新する。
   - **追加調査は1ドメインあたり最大2回（`research_iteration: 2`）まで**とする。2回実施しても根拠がそろわない論点は無理に補完せず `blocked_topics` に残し、`warnings` に `"再調査上限到達・未解決"` と記録して当該ドメインの監査結果（`stage4_audit_DX.json`）を確定する。

## 4. generation_readyの判定基準（スキル単位・論点単位）
次の3条件をすべて満たす論点だけを出題可能とする（事実の件数だけで判定しない）：
- 正解を一意に決められる完全な前提条件と根拠がある。
- もっともらしい誤答を複数作れ、それぞれが誤りである理由も抽出済みの事実から明確に説明できる。
- 出題に使う事実に未解決の矛盾がなく、時期依存のUI制限1点のみに依存していない。

### 論点単位の分離ルール
- **出題可能な論点**を `ready_topics` に記録し、論点名（`topic`）、正解・誤答の根拠に利用できる `fact_ids`、根拠URL（`source_urls`）を記録する。
- **出題不可の論点**を `blocked_topics` に記録し、理由（`reason`）、不足事項（`missing_aspects`）、使用禁止とする `fact_ids` を記録する。出題不可の事実IDを `ready_topics` に混ぜない。
- スキル全体の `generation_ready` は、`ready_topics` が1件以上ある場合に限り `true` とする（`status` が `partial` でも可。ただし工程5で出題できるのは `ready_topics` のみ）。
- `generation_ready_skills` と `blocked_skills` は `coverage` の判定結果と完全一致させる。

## 5. 工程4-Aの出力JSONスキーマ（ドメイン別監査ファイル形式）
- 対象ドメインごとに `stage4_audit_D1.json` ～ `stage4_audit_D5.json` として保存する。`status` は `covered` / `partial` / `missing`。

```json
{
  "exam": "AZ-104",
  "audit_domain": "D1_identity",
  "review_date": "",
  "research_iteration": 0,
  "skill_list_source": {
    "url": "",
    "retrieved_at": ""
  },
  "coverage": [
    {
      "domain": "D1_identity",
      "skill": "",
      "status": "covered",
      "fact_ids": [],
      "source_urls": [],
      "missing_aspects": [],
      "excluded_time_sensitive_or_legacy_facts": [],
      "generation_ready": false,
      "ready_topics": [
        {
          "topic": "",
          "fact_ids": [],
          "source_urls": []
        }
      ],
      "blocked_topics": [
        {
          "topic": "",
          "reason": "",
          "missing_aspects": [],
          "fact_ids": []
        }
      ]
    }
  ],
  "topic_mapping": [
    {
      "topic": "",
      "domain": "D1_identity",
      "skill": "",
      "excluded": false,
      "reason": ""
    }
  ],
  "contradictions": [
    {
      "fact_ids": [],
      "description": "",
      "condition_difference": "",
      "resolved": false,
      "action": ""
    }
  ],
  "missing_skills": [],
  "follow_up_research": [
    {
      "skill": "",
      "search_terms": [],
      "questions_to_resolve": []
    }
  ],
  "generation_ready_skills": [],
  "blocked_skills": [],
  "warnings": []
}
```
※ 上記は構造例であり、実データに基づく値を使用する。

**【工程遷移命令 2】**
ここまでを工程4-A（および不足時の工程3 `follow_up` 追加調査ループ）として実施してください。
全5ドメイン（`D1_identity` ～ `D5_monitor`）について「工程3 -> 工程4-A」の作業が完了し、`stage4_audit_D1.json` ～ `stage4_audit_D5.json` の全5件が確定・保存されたら、続けて以下の工程4-Bを開始してください。

---

# 工程4-B：Microsoft Learn公式出題比率に基づく200問最終配分統合

## 1. 参照資料に関する厳守事項（工程4-B）
- 本工程では以下の資料のみを参照して統合・配分を行う：
  1. 入力1：`stage2_quality_profile.json`（難易度・形式・シナリオ率の目標値）
  2. 入力3：Microsoft公式AZ-104学習ガイド（分野別出題比率％および全スキル一覧）
  3. 工程4-Aの確定済み出力：`stage4_audit_D1.json` ～ `stage4_audit_D5.json` の5件すべて
- 5件のドメイン別監査結果がそろっていない場合や破損している場合は、不足・破損ファイル名を示して停止すること。
- **重要**：監査未通過の事実が紛れ込むのを防ぐため、工程4-Bでは工程3の生JSONから新たな事実を拾わないこと。また、`stage4_audit_D1.json` ～ `D5.json` で確定した `generation_ready`、`ready_topics`、`blocked_topics`、`fact_ids` などの監査判定を**この工程で勝手に変更・再判定してはいけない**。

## 2. 役割と目的（工程4-B）
あなたはAZ-104試験設計の**出題配分統括者**です。
5ドメインの監査結果を統合し、**Microsoft Learn公式AZ-104学習ガイドに記載された分野別出題比率（％）**と**工程2の品質目標（難易度・形式・シナリオ率）**を掛け合わせて、次工程（工程5）で「どのスキルのどの許可済み根拠を使って、どの形式・難易度で何問作るか」を示す200問の最終配分計画を確定します。

## 3. 作業手順
1. 5件の監査結果（D1～D5）の `coverage`、`topic_mapping`、`contradictions`、`missing_skills`、`follow_up_research`、`generation_ready_skills`、`blocked_skills`、`warnings` を欠落なく結合する（`ready_topics` / `blocked_topics` とそれぞれの `fact_ids` も完全に保持する）。
2. 公式AZ-104学習ガイドの全スキル一覧と結合後の `coverage` を照合する。万一記載のないスキルがあれば `status: "missing"`、`generation_ready: false` として追加し、`warnings` に記録する。
3. **Microsoft Learn公式比率に基づくドメイン別問題数の決定**：
   - 公式AZ-104学習ガイドに明記されている5分野の出題比率レンジ（例：`20-25%` 等）を読み取り、`official_domain_weights` に記録する。
   - **Udemyの分野比率・トピック比率は一切使用しない。**
   - 各ドメインの目標問題数（合計200問）が、公式比率レンジ内（原則として各レンジの中央値付近を基準に最大剰余法等で整数化し、全ドメインが公式の最小％～最大％の範囲内）に収まるよう決定する。
4. **ドメイン内スキルへの問題数配分**：
   - 各ドメインに割り当てた問題数を、そのドメイン内の `generation_ready: true` のスキルへ配分する（配分比率は各スキルの `ready_topics` の論点数・重要度に応じて均等または比例配分とし、特定の1スキルに極端に偏らせない）。
   - あるドメイン内で `generation_ready: true` のスキルや論点が不足し、公式比率分の問題数を根拠付きで作問できない場合は、**他ドメインへ勝手に振り替えて公式比率を歪めず**、不足分を `unallocated_count` に計上して `warnings` に理由を明記する。
5. **難易度・問題形式・シナリオ数の割り当て**：
   - 全体の難易度分布・問題形式分布（`single_choice` / `multiple_choice` / `order` / `case`）・`scenario_count`・`cross_service_count` の合計が、工程2の `target_profile` の比率と整合するように各スキル行へ整数配分する（`unallocated_count > 0` の場合は、`allocated_count = 200 - unallocated_count` に合わせて比例縮小する）。
   - **`case` 形式は工程5の仕様に合わせ、1問完結の長文シナリオ型のみを割り当てる。** 同一ケース共有の連番設問は採用しない。
6. **工程5への根拠ロック（`ready_topic_names` / `allowed_fact_ids` / `excluded_fact_ids`）**：
   - 各 `final_allocations` 行の `ready_topic_names` には、対応スキルの `coverage[].ready_topics[].topic` の文字列一覧を欠落なく転記する。
   - `allowed_fact_ids` には、対応スキルの `ready_topics[].fact_ids` に含まれる事実IDだけを重複なく入れる。
   - `excluded_fact_ids` には、当該スキルの `blocked_topics[].fact_ids`、`excluded_time_sensitive_or_legacy_facts`、および未解決の `contradictions` に関連する事実IDを入れる。
   - `allowed_fact_ids` と `excluded_fact_ids` の共通要素は絶対に0件とする。また、`count > 0` の行では `allowed_fact_ids` を空にしない。

## 4. 配分整合性の検証ルール（保存・出力直前に必ず確認）
- `final_allocations` には `generation_ready: true` の全スキルを記載し、`skill` 表記は `coverage` と完全一致させる。
- 各行について：`sum(difficulty_counts) == count` かつ `sum(question_type_counts) == count`。
- 各行の属性件数について：`0 <= question_type_counts["case"] <= scenario_count <= count`（`case` 形式はすべて `scenario: true` となるため）および `0 <= cross_service_count <= count` を満たすこと。
- 全体について：`sum(final_allocations[].count) + unallocated_count == 200`。
- 各ドメインについて：`official_domain_weights` の `allocated_domain_count` が、そのドメインに属する `final_allocations[].count` の合計と一致すること。

## 5. 工程4-Bの出力JSONスキーマ（最終配分ファイル形式）
- 検証完了後、`stage4_final_allocation.json` として指定フォルダへ保存し、全工程（工程3・4-A・4-B）を完了する。

```json
{
  "exam": "AZ-104",
  "audit_domain": "all",
  "review_date": "",
  "allocation_basis": "microsoft_learn_official_study_guide",
  "skill_list_source": {
    "url": "",
    "retrieved_at": ""
  },
  "official_domain_weights": [
    {
      "domain": "D1_identity",
      "official_domain_name": "Azure ID とガバナンスの管理",
      "official_weight_range": "20-25%",
      "target_domain_count": 45,
      "allocated_domain_count": 45,
      "allocated_percentage": 22.5
    }
  ],
  "coverage": [
    {
      "domain": "D1_identity",
      "skill": "",
      "status": "covered",
      "fact_ids": [],
      "source_urls": [],
      "missing_aspects": [],
      "excluded_time_sensitive_or_legacy_facts": [],
      "generation_ready": true,
      "ready_topics": [
        {
          "topic": "",
          "fact_ids": [],
          "source_urls": []
        }
      ],
      "blocked_topics": [
        {
          "topic": "",
          "reason": "",
          "missing_aspects": [],
          "fact_ids": []
        }
      ]
    }
  ],
  "topic_mapping": [],
  "contradictions": [],
  "missing_skills": [],
  "follow_up_research": [],
  "generation_ready_skills": [],
  "blocked_skills": [],
  "recommended_distribution_adjustments": {
    "target_count": 200,
    "allocated_count": 200,
    "unallocated_count": 0,
    "allocation_notes": [],
    "final_allocations": [
      {
        "domain": "D1_identity",
        "skill": "",
        "ready_topic_names": [],
        "count": 0,
        "allowed_fact_ids": [],
        "excluded_fact_ids": [],
        "difficulty_counts": {"1": 0, "2": 0, "3": 0, "4": 0, "5": 0},
        "question_type_counts": {"single_choice": 0, "multiple_choice": 0, "order": 0, "case": 0},
        "scenario_count": 0,
        "cross_service_count": 0
      }
    ]
  },
  "warnings": []
}
```
※ `official_domain_weights` の数値は構造例であり、実際には作業時点の公式AZ-104学習ガイドに記載された全5ドメインの最新比率に基づいて算出・記載すること。

