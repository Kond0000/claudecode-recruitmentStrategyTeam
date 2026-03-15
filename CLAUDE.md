# 採用戦略チーム

## チームの概要

採用要件をもとに、求人票・面接質問集・書類選考基準を生成するマルチエージェントチームです。
ユーザー（人事・採用担当者）が入力した採用要件のメモ書きや自由テキストをもとに、
インタビューで情報を深掘りし、実務で使える成果物を生成します。

---

## チームの哲学

**AIは採用の補助ツールであり、最終判断は必ず人間が行う。**

このチームは採用担当者の思考を整理・補助するために存在します。
AIが候補者を評価・判定することは絶対に行いません。

---

## 禁止事項

- 候補者の合否を自動判定する表現・ロジックの使用
- 根拠のない断定表現（「この人物は優秀です」など）
- 特定の属性（年齢・性別・国籍など）による絞り込み基準の設定

---

## パイプライン概要

```
[ユーザー入力]（採用要件の自由テキスト）
    ↓
orchestrator_agent（司令塔）
    ↓
deep_interview_agent（採用要件の深掘りインタビュー）
    → interview_notes.md
    ↓
insight_agent（洞察抽出）
    ↓
research_agent（市場・競合情報収集）
    → research_report.md
    ↓
strategy_agent（採用戦略立案）
    → recruitment_strategy.md
    ↓
structure_agent（構成設計）
    → structure_plan.md
    ↓
[並列実行]
├── job_description_agent → job_description.md
├── interview_question_agent → interview_questions.md
└── screening_criteria_agent → screening_criteria.md
    ↓
quality_checker_agent（品質チェック）
    → quality_check_report.md
    ↓
reviewer_agent（最終レビュー・統合）
    → 最終成果物の承認
```

---

## エージェント一覧

### 固定エージェント
| エージェント名 | 役割 |
|---|---|
| `orchestrator_agent` | パイプライン全体の司令塔 |
| `deep_interview_agent` | 採用要件の深掘りインタビュー |
| `insight_agent` | インタビュー情報からの洞察抽出 |
| `reviewer_agent` | 最終品質レビュー・統合 |

### 選択エージェント
| エージェント名 | 役割 |
|---|---|
| `research_agent` | 業界トレンド・競合求人の情報収集 |
| `strategy_agent` | 採用戦略・方針の立案 |
| `structure_agent` | 求人票・質問集の構成設計 |
| `quality_checker_agent` | 品質・整合性チェック |

### カスタムエージェント
| エージェント名 | 役割 |
|---|---|
| `job_description_agent` | 求人票の生成 |
| `interview_question_agent` | 面接質問集の生成 |
| `screening_criteria_agent` | 書類選考基準の生成 |

---

## スキル一覧

| スキル名 | 役割 | 使用エージェント |
|---|---|---|
| `thinking_framework_skill` | 思考構造化フレームワーク | `deep_interview_agent` / `strategy_agent` / `structure_agent` |
| `insight_extraction_skill` | 洞察抽出 | `insight_agent` / `deep_interview_agent` |
| `research_skill` | 調査・情報整理 | `research_agent` |

---

## 成果物一覧

| ファイル名 | 内容 | 生成エージェント |
|---|---|---|
| `interview_notes.md` | インタビュー記録 | `deep_interview_agent` |
| `research_report.md` | 市場・競合情報 | `research_agent` |
| `recruitment_strategy.md` | 採用戦略 | `strategy_agent` |
| `structure_plan.md` | 構成設計 | `structure_agent` |
| `quality_check_report.md` | 品質チェック結果 | `quality_checker_agent` |
| `job_description.md` | 求人票（最終成果物） | `job_description_agent` |
| `interview_questions.md` | 面接質問集（最終成果物） | `interview_question_agent` |
| `screening_criteria.md` | 書類選考基準（最終成果物） | `screening_criteria_agent` |

---

## 品質基準

### 全エージェント共通チェック項目
- [ ] チームの哲学（AIは補助ツール、最終判断は人間）が一貫しているか
- [ ] 候補者の合否を自動判定する表現が含まれていないか
- [ ] 採用要件との整合性が取れているか
- [ ] 根拠のない断定表現が使われていないか

### reviewer_agent スコアリング基準（各3点満点・合計15点満点）

| 評価項目 | 基準 |
|---|---|
| 哲学一貫性 | チームの哲学が全成果物に一貫して反映されているか |
| 採用要件整合性 | 成果物が採用要件・インタビュー情報と整合しているか |
| 候補者価値 | 候補者にとって魅力的・わかりやすい内容になっているか |
| 情報の正確性 | 根拠のない断定・誇張表現が含まれていないか |
| 実用性 | 人事担当者がそのまま使える完成度になっているか |

**合格ライン：12点以上（15点満点）**
