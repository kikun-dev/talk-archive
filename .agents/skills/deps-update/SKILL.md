---
name: deps-update
description: 依存パッケージの更新候補を調べる、承認された版に更新して検証する。
argument-hint: "[--major]"
---

# 依存パッケージの更新

[導入状態](../../../docs/ai/harness.md)を確認し、欠損・版不一致なら不足を報告して停止する。[依頼の範囲](../../../docs/ai/ai-collaboration.md)を守り、マージは本人に委ねる。

[共通手順](../../../.harness/skills/deps-update/procedure.md)と[案件の保守手順](../../../docs/ai/maintenance.md)の[該当項目](../../../docs/ai/maintenance.md#依存パッケージの更新)に従う。

調査だけならインストール・更新しない。固定版と破壊的変更を確認し、許可範囲でのみ更新する。
