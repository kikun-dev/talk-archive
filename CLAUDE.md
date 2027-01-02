# 坂道トーク帖｜Claude Code の入口

リポジトリ全体に適用する。担当 AI は固定しない。依頼の目的、終了点、関連 Issue・ADR、作業中の差分を確認する。

1. [ハーネスの利用方法](docs/ai/harness.md)で導入状態を確認し、ローカルの `.harness/rules/core.md` と `.harness/workflows/change.md` を読む。参照不能なら明示し、最低基準を確認できない作業は保留する。
2. [案件規約](rules/project.md)・[アーキテクチャ](rules/architecture.md)・[ADR](docs/decisions/) を確認する。共通基準と衝突する場合は作業前に本人と相談する。
3. [AI 協業](docs/ai/ai-collaboration.md)と[開発・検証](docs/development.md)に従う。設計合意と着手許可を区別する。計画だけなら編集・ブランチ作成・投稿は行わない。
4. 定型作業は [Claude Code 用スキル](.claude/skills/) を確認する。スキルから依頼範囲を広げない。全変更を別セッションで独立レビューし、自分の修正は自分で独立評価しない。R3 で要修正なら停止し、マージは本人に委ねる。

## 依頼の目的から入口を選ぶ

[利用できる入口](docs/ai/harness.md#利用できる入口)を確認する。UI に関する相談でも設計案の比較は `plan`、既存 Issue の実装計画は `issue-start`。PR の受入条件の照合は `trace-check`、マージ可否の判断は `quality-check` を先に使う。

承認済み計画の実装は `implement`、PR 本文案・作成・更新は `pr`、引き継ぎは `handoff`。独立レビューの進行・担当選定は `review`、差分の独立評価1回は `pr-review`、既存指摘の修正は `review-fix`。評価だけなら修正・投稿しない。

[保守・改善](docs/ai/maintenance.md)では、設計判断の記録は `adr`、コードや設計の横断監査は `audit`、画面のデザイン監査は `design-audit`。依存更新の調査・実施は `deps-update`、実装と資料の差異は `doc-sync`、振る舞いを維持する構造改善は `refactor` を選ぶ。

## アーキテクチャ前提（A運用）

層の責務と依存方向は [アーキテクチャ規約](rules/architecture.md) を参照する。

## 更新ルール

Issue の Decision と ADR への昇格条件は [案件規約の記録と Git](rules/project.md#記録と-git) を参照する。
結果は日本語で、判断理由、変更箇所、検証結果、未確認事項と次の一手を示す。私的データや秘密情報は転載しない。
