---
name: pr
description: PR本文案の作成または許可されたPR作成。本文だけの場合は投稿しない。
argument-hint: "[関連Issue番号] [--draft]"
---

# PR 作成

`.github/PULL_REQUEST_TEMPLATE.MD` に沿って PR を作成する。Claude / Codex 共用スキル。
`docs/ai/ai-collaboration.md` に従う。本文だけなら既存の証跡と差分から手順3の案を会話に返して終了する。ブランチやファイルを変更せず、検証の再実行や投稿もしない。

## 引数

- `関連Issue番号`（省略可）: 省略時はブランチ名（例: `feature/120-...`）や会話の文脈から特定する。特定できなければユーザーに確認する
- `--draft`（省略可）: `gh pr create --draft` でドラフト PR として作成する

## 手順

### 1. 事前チェック

- カレントブランチが `main` でないことを確認する。`main` にいる場合は作業ブランチを切ってから進める
- 未コミットの変更がないか `git status` で確認する。あればユーザーに確認してからコミットする
- ベースブランチ（`main`）との差分（`git log main..HEAD --oneline` と `git diff main --stat`）で PR に載る内容を把握する

### 2. 検証

- `pnpm typecheck && pnpm lint && pnpm test` を実行する（`docs/development.md` の必須チェック。build は CI で確認）
- 失敗したまま PR を作らない

### 3. 本文の組み立て

`.github/PULL_REQUEST_TEMPLATE.MD` の全セクションを日本語で埋める:

- **Why / Background**: 関連 Issue の背景を要約
- **What / Summary**: ユーザー視点の箇条書き
- **Scope / Impact**: 影響する画面・API・データ / 影響しないもの / 破壊的変更の有無
- **Related Issues**: 関連 Issue 必須。完了範囲を満たす場合は `Closes #N`（1 Issue = 1 PR）
- **DB / Migration**: DB 変更があるときだけ記載。無ければセクションごと「変更なし」と明記
- **Test Plan**: 実施した検証を正直に書く。未実施項目は理由付きで「未実施」とする
  （実行していないテストを「通った」と書かない — `docs/development.md`）。
  新規実装は TDD 前提（`docs/development.md`）のため、追加・更新したテストを必ず記載する。
  テストを追加していない場合はその理由を書く
- **Screenshots**: UI 変更時のみ
- **Review Notes**: 見てほしい点を優先順に
- **Checklist**: 各項目を実際に確認してからチェックする
- 実際の担当や本人の確認状況と一致しないフッターは省く。受入条件別の証跡、独立レビュー履歴、マージ判定（初期値は保留）を補う

### 4. PR 作成

- push・作成の許可と既存 PR を確認し、未許可なら案まで、作成済みなら重複作成しない

- push 済みでなければ `git push -u origin <ブランチ名>`（force push はしない）
- 本文は scratchpad に書き出し、`gh pr create --title "<タイトル>" --body-file <ファイル>` で作成する
- タイトルはコミット規約に合わせた日本語（例: `feat: レコードにメディアを後から添付できるようにする`）
- 作成後は PR URL を提示し、CI と別セッションの独立レビューを確認する

## 完了条件

- typecheck / lint / test が通った状態で PR が作成されている
- 本文がテンプレートに準拠し、関連 Issue を含む
