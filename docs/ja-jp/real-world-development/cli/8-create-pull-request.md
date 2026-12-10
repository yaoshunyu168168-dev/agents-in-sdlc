---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルター、instruction、skill の更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルターの実装、instruction の更新、skill の更新、quality assurance (QA) プロファイル、テストは 1 つのブランチに保存されています。まとめてレビューし、pull request を作成します。星評価の pull request (PR) は自分でマージしました。今回は、**Agent Merge** にマージ処理を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA エージェントを複数の PR に分割します。ワークショップを簡潔にするため、フィルター機能と品質ワークフローの作業は 1 つの会話とブランチにまとめ、この PR に含めています。

このレッスンでは、次の作業を行います。

- Agent Merge と、merge lifecycle を自動化する仕組みを理解します。
- 機能変更全体と検証結果を確認します。
- フィルター用 PR を作成します。
- レビュー後にのみ Agent Merge を有効化し、PR がマージされたことを確認します。

## シナリオ

フィルター機能のワークフローでは、Copilot を使って機能の計画、実装、検証を行いました。Tailspin Toys では、開発者がマージを承認する統制を維持しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge を紹介

**Agent Merge** は、pull request をマージするために必要な残りの作業を自動化します。有効にすると、Copilot は PR をブロックしている要因を処理します。たとえば、失敗している continuous integration (CI) チェックの修正、レビューコメントへの対応、必要に応じたリベースなどです。その後、リポジトリで許可されている場合は GitHub auto-merge を有効化します。

これまでの演習では、自分で **Merge pull request** を選択していました。Agent Merge にその責任を任せることもできます。作業を確認し、準備ができていると判断してから Agent Merge を有効化してください。

## Agent Merge を使って PR を管理する

コードを作成したら、まとめてレビューし、PR を作成し、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドを使用して、新しい PR を作成します。
5. `/pr agentmerge` を使用して Agent Merge を有効化します。
6. Copilot は PR の continuous integration の進行状況を監視します。すべて成功すると、マージを実行します。
7. 「PR #14 was squash-merged successfully」のような成功メッセージが Copilot から表示されることを確認します。

> [!IMPORTANT]
> Agent Merge は、必要な承認、ブランチ保護、merge queue、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合は、レビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コード生成、テスト、検証、pull request の処理など、開発プロセスの複数の部分を自動化しました。このレッスンでは、次の作業を行いました。

- Agent Merge と merge lifecycle の自動化を理解した。
- 機能変更全体と検証結果を確認した。
- フィルター用 PR を作成した。
- レビュー後に Agent Merge を有効化し、PR がマージされたことを確認した。

次は、コンテキスト、モデル、セッション共有、オプションの cloud delegation を扱う、[Copilot CLI の便利なスラッシュコマンド][next-lesson] を確認します。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
