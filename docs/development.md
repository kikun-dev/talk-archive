# 開発手順

## 環境と着手

WSL では必要に応じて nvm を読み込み、`.nvmrc` の Node.js 24 と pnpm 9.15.5 を確認する。開発は `pnpm dev`、Docker は `pnpm docker:up` / `pnpm docker:down`。Compose は案件ルートをマウントするため、ビルド時の除外と実行時の参照範囲は異なる。

[共通手順](ai/harness.md)、[案件規約](../rules/project.md)、[AI 協業](ai/ai-collaboration.md)に従い、Plan → Design → Implement → Verify で進める。1 Issue = 1 PR。承認と着手許可の確認後、既存ブランチ・PR・未コミット変更を調べ、新規なら最新の origin/main から `feature/<番号>-<slug>`（修正は fix、構造改善は refactor、保守は chore）を作る。

## テスト方針

- 振る舞い単位で受入条件、検証方法、TDD の適用範囲を計画する。機能資料・Issue・該当するテスト名・PR で同じ ID を使う。仕様変更のない文書は Issue と PR で完結できる。
- Vitest + Testing Library で単体・コンポーネントを検証する。期待値を自動確認できる変更は原則、意図した失敗 → 実装で成功 → 整理。不具合は再現テストを残し、リファクタは現状の保護が足りない箇所を先に補う。
- 目視・実機・文書などは先行テストが難しい理由と代替手段を着手前に示す。期待値の無断緩和や失敗テストの削除・スキップは禁止。

## 必須チェックと本番反映

| 時点 | 確認内容 |
| --- | --- |
| ローカル | 変更アプリで `pnpm typecheck`、`pnpm lint`、`pnpm test`。必要に応じ `pnpm build`。依存変更時は `pnpm generate:licenses` と差分も確認 |
| 全 PR | [web](../.github/workflows/ci.yml) でライセンス生成差分、lint、typecheck、test、build。[dependency-review](../.github/workflows/dependency-review.yml) で依存の脆弱性・ライセンスを確認。両ジョブの成功が必要 |
| 影響に応じて | 呼び出し元、DB・外部連携、操作経路の結合・E2E・手動確認。DB 変更はローカル対象とデータ消去の影響を確認し、migration-check を使う |
| main 更新後 | web が再実行される。Vercel は別に自動デプロイするため、重要経路はマージ前に検証する |

規約上の必須条件と GitHub の強制設定は別に確認する。PR の対象 SHA と各結果を照合し、未起動・スキップ・実行中・マージ後の結果を事前合格にしない。専用のフォーマット検査とカバレッジ比較は未整備。適用可能な書式を差分と目視で確認し、未確認の必須事項は保留する。

PR には受入条件ごとの実装箇所・証跡・合否と合格数 / 総数を示す。失敗や未実施は理由と影響を残す。独立レビュー後に本人が手動マージする。

## DB型生成（`src/types/database.ts`）

`pnpm db:gen-types`（`scripts/generate-db-types.mjs`）でローカル Supabase のスキーマから
`src/types/database.ts` を再生成する。マイグレーションを追加・変更したら必ず実行する
（`.claude/skills/migration/SKILL.md` 参照）。

### Supabase CLI はバージョン固定（devDependency）

`supabase` を `package.json` の devDependencies にキャレットなしで固定しており、
`npx supabase ...` は常にこの固定版を解決する（`npx supabase --version` で確認できる）。
バージョンを上げる際は `pnpm add -D -E supabase@<version>` で明示的に固定し直す。

### RPC引数のnullable後処理（既知のCLIリグレッション対応）

Issue #123 で確認した通り、現行の `supabase gen types typescript` は Postgres 側で NOT NULL
制約を持たない RPC 引数（そもそも Postgres の関数引数に NOT NULL という概念はない）を
一律で non-nullable（`string`）として生成する。これは 2026-07 時点で入手できたどのバージョン
（PostgreSQL 17 ローカルスタックと互換性のある範囲）でも再現し、CLI バージョン固定だけでは
解決できなかった。

そのため `scripts/generate-db-types.mjs` は生成直後の出力に対して、決定的な後処理
（関数名・引数名を明示したマップ `NULLABLE_RPC_ARGUMENTS`）を適用し、実際に `null` を渡している
呼び出し元（`src/repositories/*.ts`）や対象カラムのnullable制約に合わせて `| null` を復元する。
マップにはそれぞれの根拠をコメントで記載している。対象の関数・引数がスキーマ変更で見つからなく
なった場合はスクリプトがエラーで停止するため、マイグレーションでRPCの引数を変更したときは
このマップも合わせて更新すること。

`pnpm db:gen-types` を2回連続で実行しても差分が出ないこと（冪等であること）を、
このスクリプトを変更した際は必ず確認する。
