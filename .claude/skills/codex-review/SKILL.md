---
name: codex-review
description: PRの指摘と履歴を確認し、許可範囲で修正・検証し、独立再レビューへ渡す。
argument-hint: "[PR番号]"
---

# レビュー対応サイクル

担当 AI を問わず `docs/ai/ai-collaboration.md` に従う。修正前に対象 SHA・ラウンド・対応履歴・許可範囲を照合する。R3 で要修正、回数不明、重要な変更や未解消の対立があれば修正前に止める。確認だけなら評価を返して終了する。

## 引数

- `PR番号`（省略可）: 省略時はカレントブランチの PR を `gh pr view --json number,url` で特定する

## 手順

### 1. PR とレビューコメントの取得

```bash
# PR特定（引数がない場合）
gh pr view --json number,url,title,headRefName

# レビューコメント（コードに紐づくもの）
gh api repos/{owner}/{repo}/pulls/{PR番号}/comments

# レビュー本体・PR全体コメント
gh api repos/{owner}/{repo}/pulls/{PR番号}/reviews
gh api repos/{owner}/{repo}/issues/{PR番号}/comments
```

- 対応済みの指摘（過去の対応サマリーで言及済み）と未対応の指摘を区別する
- 未対応の指摘を優先度順に整理してから着手する

### 2. 指摘への対応

- 各指摘を `rules/architecture.md`・`rules/project.md` の実装ガイドライン・ADR（`docs/decisions/`）に照らして妥当性を判断する
- 妥当な指摘は修正する。妥当でない・見送る指摘は理由を明確にする（サマリーに書く）
- 振る舞いが変わる修正は TDD で進める（`docs/development.md`）: 先に指摘を再現する失敗テストを書き、修正で通す
- 指摘の意図が不明瞭な場合は、推測で大きく変更せず、サマリーで確認を返す

### 3. 検証

- `pnpm typecheck && pnpm lint && pnpm test` を実行する（`docs/development.md` の必須チェック）
- 失敗したまま次の手順へ進まない

### 4. commit & push

- 許可された操作だけを行い、修正後の独立再レビューを別セッションに引き継ぐ

- コミットメッセージは簡潔に要約（例: `fix: レビュー指摘対応（null安全化・命名修正）`）
- force push はしない

### 5. 対応サマリーコメント

投稿が許可されていれば PR に日本語で記録し、それ以外は会話で案を返す。

```markdown
## レビュー対応サマリー

| 指摘 | 優先度 | 対応 |
|------|--------|------|
| <指摘の要約> | P0/P1/P2 | ✅ 修正済み: <内容> |
| <指摘の要約> | P2 | ⏭️ 見送り: <理由> |
```

## 完了条件

- 未対応の指摘がすべて「修正済み」か「見送り（理由付き）」になっている
- typecheck / lint / test が通っている
- 対応サマリーと再検証結果を進行役に返し、許可時は PR に記録している
