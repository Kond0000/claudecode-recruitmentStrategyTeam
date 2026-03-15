# 採用戦略チーム — マルチエージェントシステム

採用要件のメモ書きを入力するだけで、**求人票・面接質問集・書類選考基準**を自動生成するマルチエージェントシステムです。

---

## チームの哲学

> **AIは採用の補助ツールであり、最終判断は必ず人間が行う。**

候補者の合否をAIが自動判定することは行いません。
生成された成果物はすべて「草案」であり、採用担当者が確認・修正した上で活用します。

---

## クイックスタート

1. 採用したいポジションのメモ書きを用意する
   ```
   例：「マーケティングのコンテンツ企画ディレクターを採用したい。マネジメント力の高い人材」
   ```
2. `orchestrator_agent` にメモを渡す
3. `deep_interview_agent` のインタビューに答える（5つの軸で深掘り）
4. `output/` フォルダに成果物3点が生成される

---

## ディレクトリ構成

```
claudecode-makeTeam/
├── CLAUDE.md                         # パイプライン全体の設計・哲学・品質基準
├── README.md                         # このファイル
│
├── agents/                           # 各エージェントの仕様書
│   ├── orchestrator_agent.md         # 司令塔（パイプライン管理）
│   ├── deep_interview_agent.md       # 採用要件の深掘りインタビュー
│   ├── insight_agent.md              # 洞察・本質ニーズの抽出
│   ├── research_agent.md             # 市場・競合情報の収集
│   ├── strategy_agent.md             # 採用戦略の立案
│   ├── structure_agent.md            # 成果物の構成設計
│   ├── quality_checker_agent.md      # 品質・整合性チェック
│   ├── job_description_agent.md      # 求人票の生成
│   ├── interview_question_agent.md   # 面接質問集の生成
│   ├── screening_criteria_agent.md   # 書類選考基準の生成
│   └── reviewer_agent.md             # 最終レビュー・スコアリング
│
├── skills/                           # 共通スキル（複数エージェントで共有）
│   ├── thinking_framework_skill.md   # 思考構造化フレームワーク
│   ├── insight_extraction_skill.md   # 洞察抽出
│   └── research_skill.md             # 調査・情報整理
│
├── workflows/
│   └── 採用戦略チーム_pipeline.md    # パイプラインの全体図・ファイル依存関係
│
├── templates/                        # 成果物のテンプレート
│   ├── job_description_template.md
│   ├── interview_questions_template.md
│   └── screening_criteria_template.md
│
└── output/                           # 生成された成果物（実行のたびに上書き）
    ├── interview_notes.md            # インタビュー記録
    ├── insight_report.md             # 洞察レポート
    ├── research_report.md            # 市場調査レポート
    ├── recruitment_strategy.md       # 採用戦略
    ├── structure_plan.md             # 構成設計
    ├── job_description.md            # ★ 求人票（最終成果物）
    ├── interview_questions.md        # ★ 面接質問集（最終成果物）
    ├── screening_criteria.md         # ★ 書類選考基準（最終成果物）
    └── review_report.md              # 最終レビューレポート
```

---

## パイプライン概要

```
[ユーザー入力]（採用要件のメモ書き）
        ↓
 orchestrator_agent（司令塔）
        ↓
 deep_interview_agent ───→ interview_notes.md
        ↓
 insight_agent ──────────→ insight_report.md
        ↓
 research_agent ─────────→ research_report.md
        ↓
 strategy_agent ─────────→ recruitment_strategy.md
        ↓
 structure_agent ────────→ structure_plan.md
        ↓
 ┌──────────────────────────────────────┐
 │ [並列実行]                            │
 │  job_description_agent    → job_description.md    │
 │  interview_question_agent → interview_questions.md │
 │  screening_criteria_agent → screening_criteria.md  │
 └──────────────────────────────────────┘
        ↓
 quality_checker_agent ──→ quality_check_report.md
        ↓
 reviewer_agent（15点満点・合格ライン12点以上）
        ↓
[OUTPUT] 承認済み成果物 3点
```

---

## エージェント一覧

### 固定エージェント（常に実行）

| エージェント | 役割 | 入力 | 出力 |
|---|---|---|---|
| `orchestrator_agent` | パイプライン全体の制御 | ユーザー入力 | 各エージェントへの指示 |
| `deep_interview_agent` | 採用要件の深掘り | ユーザー入力 | `interview_notes.md` |
| `insight_agent` | 本質ニーズの抽出 | `interview_notes.md` | `insight_report.md` |
| `reviewer_agent` | 最終品質レビュー | 全成果物 | `review_report.md` |

### 情報収集・戦略系エージェント

| エージェント | 役割 | 入力 | 出力 |
|---|---|---|---|
| `research_agent` | 市場・競合情報収集 | `interview_notes.md` | `research_report.md` |
| `strategy_agent` | 採用戦略の立案 | `interview_notes.md` + `research_report.md` | `recruitment_strategy.md` |
| `structure_agent` | 成果物の構成設計 | `interview_notes.md` + `recruitment_strategy.md` | `structure_plan.md` |
| `quality_checker_agent` | 品質・整合性チェック | 成果物3点 | `quality_check_report.md` |

### 成果物生成エージェント（並列実行）

| エージェント | 役割 | 入力 | 出力 |
|---|---|---|---|
| `job_description_agent` | 求人票の生成 | `structure_plan.md` + `recruitment_strategy.md` | `job_description.md` |
| `interview_question_agent` | 面接質問集の生成 | `structure_plan.md` + `recruitment_strategy.md` | `interview_questions.md` |
| `screening_criteria_agent` | 書類選考基準の生成 | `structure_plan.md` + `recruitment_strategy.md` | `screening_criteria.md` |

---

## スキル一覧

| スキル | 役割 | 使用エージェント |
|---|---|---|
| `thinking_framework_skill` | MECE・優先順位・ピラミッド構造等の思考フレームワーク | `deep_interview_agent` / `strategy_agent` / `structure_agent` |
| `insight_extraction_skill` | 氷山モデル・5 Whys等で本質を抽出 | `insight_agent` / `deep_interview_agent` |
| `research_skill` | 市場トレンド・競合求人・スキル希少性の調査 | `research_agent` |

---

## 品質基準

### 全エージェント共通チェック項目
- チームの哲学（AIは補助ツール・最終判断は人間）が一貫しているか
- 候補者の合否を自動判定する表現が含まれていないか
- 採用要件との整合性が取れているか
- 根拠のない断定表現が使われていないか

### reviewer_agent スコアリング（各3点・15点満点）

| 評価項目 | 内容 |
|---|---|
| 哲学一貫性 | チームの哲学が全成果物に反映されているか |
| 採用要件整合性 | インタビュー情報と成果物が整合しているか |
| 候補者価値 | 候補者にとって魅力的な内容になっているか |
| 情報の正確性 | 根拠のない断定・誇張がないか |
| 実用性 | そのまま使える完成度か |

**合格ライン：12点以上**

---

## インタビューの軸（deep_interview_agent）

| 軸 | 目的 |
|---|---|
| 必須スキル軸 | 絶対に必要なスキル・経験を明確にする |
| カルチャー軸 | どんな価値観・人柄の人が活躍するかを引き出す |
| 業務軸 | 具体的な業務内容を明確にする |
| 成果軸 | 入社後に期待するミッション・成果を言語化する |
| チーム軸 | チーム構成・組織環境を明確にする |

**終了条件：** 採用ターゲットの人物像が具体的に描けた状態

---

## 禁止事項

- 候補者の合否を自動判定する表現・ロジックの使用
- 根拠のない断定表現（「この人物は優秀です」など）
- 特定の属性（年齢・性別・国籍など）による絞り込み基準の設定
