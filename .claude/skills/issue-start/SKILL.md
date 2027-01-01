---
name: issue-start
description: GitHub Issueを読み、設計判断・着手可否と層ごとの実装計画を会話で提示する。読み取り専用。
argument-hint: "<Issue番号>"
---

# Issue 着手（実装前作業計画）

「Plan → Design → Implement → Verify」（`CLAUDE.md` / `AGENTS.md` 共通の基本スタイル）の入口部分を実行する。Claude / Codex 共用スキル。
編集・投稿・ブランチの作成や切替は行わない。実装依頼の場合も、計画を呼び出し元に返す。

## 手順

### 1. Issue の読解と文脈収集

- `gh issue view <N> --json title,body,labels,comments` で本文・ラベル・決定コメントを読む
- 本文が参照するドキュメント（`docs/` 配下、ADR）と関連 Issue（前提・後続）を読む
- 前提 Issue が未完了の場合は、着手可能かユーザーに確認する

### 2. 設計の確認（Design notes / Decision）

- Issue に Design notes（Options / Recommendation / Trade-offs）があり **Decision が空欄**の場合:
  - 推奨案と根拠を提示し、ユーザーに決定を求める
  - 決定済みなら Issue の Decision 欄への追記案を示す
- Design notes が無いが設計判断が必要な変更（新規ライブラリ・層構造・データモデル・重要 UX）の場合:
  - 設計提案フォーマット（`rules/project.md`）で Options を整理し、Issue の追記案を示す
- 設計判断が不要な単純な変更なら、このステップはスキップする

### 3. 実装パターンの下調べ

- `rules/architecture.md`（層責務・依存方向・命名規則）と `rules/project.md` の実装ガイドラインを確認する
- 類似の既存実装を探し、従うべきパターンを特定する
  （例: CRUD 追加なら既存ドメインの `src/types/` → `src/repositories/` → `src/usecases/` →
  `src/app/` の Server Actions / フォームの一式、
  DB 変更なら `/migration` スキルの手順、メディア扱いなら signed URL + attachment のパターン）

### 4. 実装計画の提示

`docs/development.md` の「受入条件の追跡」に従い、今回の条件を機能資料や承認済みの範囲と照合する。既存 Issue に ID がない場合は同じ条件の ID を検索し、なければ採番案を会話で示す。重複・矛盾・期待値の不足は未決として明示し、勝手に Issue を編集しない。

以下を含む計画を会話で提示する。条件ごとに ID、期待結果、先行テスト、CI で確認できる範囲と追加確認、更新対象の資料を示す。

- **実装順序**: 依存方向に沿って下から（migration → types → repository → usecase → UI/actions）
- **テスト計画（TDD 前提）**: 原則 TDD で実装する（`docs/development.md` のテスト方針）。
  自動化できる条件は Vitest / Testing Library 等で意図した失敗 → 実装 → 整理の順に進める。
  テスト先行が難しい場合は理由と代替手段を示す。仕様を変えない文書では Issue と PR で追跡できる。
- **変更ファイル一覧**（見込み）と各変更の要点
- **検証計画**: typecheck / lint / test + 手動確認手順（Issue の Acceptance Criteria と対応させる）
- **PR 分割方針**: 差分が大きくなる場合はどこで切るか（1 Issue = 1 PR、PRは小さく — `docs/development.md`）
- 計画に対する仮定・不確定要素を明示する

## 完了条件

- Decision の確定・不要の根拠または未決事項と保留理由を示している
- 計画承認・着手許可・許可された操作を別々に示し、未決なら保留理由を提示している
- Acceptance Criteria と対応した実装計画が提示されている
