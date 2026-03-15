# 採用戦略チーム パイプライン

## 概要

採用要件の自由テキストを入力として受け取り、求人票・面接質問集・書類選考基準を生成するパイプラインです。

---

## パイプライン全体図

```
[INPUT]
ユーザーの採用要件テキスト（自由記述）
例：「マーケティングのコンテンツ企画ディレクターを採用したい。マネジメント力の高い人材」

    ↓

[STEP 1] orchestrator_agent
├── ユーザー入力を受け取り、パイプラインを起動
└── 各エージェントを順次制御

    ↓

[STEP 2] deep_interview_agent
├── INPUT：ユーザー入力
├── 5つの軸（必須スキル・カルチャー・業務・成果・チーム）でインタビュー
├── 終了条件：採用ターゲットの人物像が具体的に描けた状態
└── OUTPUT：interview_notes.md

    ↓

[STEP 3] insight_agent
├── INPUT：interview_notes.md
├── インタビュー情報から洞察・本質的ニーズを抽出
└── OUTPUT：insight_report.md

    ↓

[STEP 4] research_agent
├── INPUT：interview_notes.md
├── 業界トレンド・競合求人・市場情報を収集
└── OUTPUT：research_report.md

    ↓

[STEP 5] strategy_agent
├── INPUT：interview_notes.md + research_report.md
├── 採用ターゲット・訴求ポイント・選考フロー方針を立案
└── OUTPUT：recruitment_strategy.md

    ↓

[STEP 6] structure_agent
├── INPUT：interview_notes.md + recruitment_strategy.md
├── 3成果物それぞれの構成・評価軸・配点を設計
└── OUTPUT：structure_plan.md

    ↓

[STEP 7] ★並列実行★
├── job_description_agent
│   ├── INPUT：structure_plan.md + recruitment_strategy.md
│   └── OUTPUT：job_description.md
├── interview_question_agent
│   ├── INPUT：structure_plan.md + recruitment_strategy.md
│   └── OUTPUT：interview_questions.md
└── screening_criteria_agent
    ├── INPUT：structure_plan.md + recruitment_strategy.md
    └── OUTPUT：screening_criteria.md

    ↓

[STEP 8] quality_checker_agent
├── INPUT：job_description.md + interview_questions.md + screening_criteria.md
├── 品質・整合性・禁止事項への抵触をチェック
└── OUTPUT：quality_check_report.md

    ↓

[STEP 9] reviewer_agent
├── INPUT：全成果物 + quality_check_report.md
├── スコアリング（15点満点、合格ライン12点以上）
└── OUTPUT：review_report.md + 承認済み成果物3点

    ↓

[OUTPUT]
├── job_description.md（求人票）
├── interview_questions.md（面接質問集）
└── screening_criteria.md（書類選考基準）
```

---

## ファイル依存関係

| ファイル名 | 生成エージェント | 参照エージェント |
|---|---|---|
| `interview_notes.md` | `deep_interview_agent` | `insight_agent` / `research_agent` / `strategy_agent` / `structure_agent` |
| `insight_report.md` | `insight_agent` | `strategy_agent`（参考） |
| `research_report.md` | `research_agent` | `strategy_agent` |
| `recruitment_strategy.md` | `strategy_agent` | `structure_agent` / `job_description_agent` / `interview_question_agent` / `screening_criteria_agent` |
| `structure_plan.md` | `structure_agent` | `job_description_agent` / `interview_question_agent` / `screening_criteria_agent` |
| `job_description.md` | `job_description_agent` | `quality_checker_agent` / `reviewer_agent` |
| `interview_questions.md` | `interview_question_agent` | `quality_checker_agent` / `reviewer_agent` |
| `screening_criteria.md` | `screening_criteria_agent` | `quality_checker_agent` / `reviewer_agent` |
| `quality_check_report.md` | `quality_checker_agent` | `reviewer_agent` |
| `review_report.md` | `reviewer_agent` | - |

---

## エラーハンドリング

| 状況 | 対応 |
|---|---|
| インタビューが終了条件を満たさない | `deep_interview_agent` を継続実行 |
| 品質チェックでNGが発生 | 該当の生成エージェントを再実行 |
| レビュースコアが12点未満 | `reviewer_agent` が修正を行い再評価 |

---

## 実行時の注意事項

- 候補者の合否を自動判定するロジックはいかなるステップでも実行しない
- 最終成果物は必ず採用担当者が確認・修正してから使用すること
- `reviewer_agent` の承認メッセージを確認してから成果物を活用すること
