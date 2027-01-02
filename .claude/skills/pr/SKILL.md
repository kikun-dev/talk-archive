---
name: pr
description: PR本文案の作成、Draftを含むPR作成・更新の依頼。
argument-hint: "[関連Issue番号] [--draft]"
---

# PR の準備と更新

[導入状態](../../../docs/ai/harness.md)を確認し、欠損・版不一致なら不足を報告して停止する。[依頼の範囲](../../../docs/ai/ai-collaboration.md)を守り、マージは本人に委ねる。

[共通手順](../../../.harness/skills/pr/procedure.md)と案件の[手順](../../../docs/development.md#pr-の準備と更新)に従う。

本文だけなら既存の証跡から案を返し、変更・検証再実行・投稿はしない。公開操作は個別に許可と既存 PR を照合し、URL・対象 SHA・検証結果と残件を返す。
