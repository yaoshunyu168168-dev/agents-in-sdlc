---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI ワークフロー、2 件の pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフロー全体で GitHub Copilot CLI を使用しました。このワークショップでは、次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認してフィルター用 Issue を見つけた。
- 星評価を追加し、転送されたブラウザーで結果を確認し、最初の pull request (PR) を手動でマージした。
- フィルター用 Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで実装し、Interactive モードでレビューした。
- custom instructions でエージェントをガイドし、既存の `quality-checks` skill をカスタマイズして unit test、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実ブラウザーでフィルター機能を確認した。
- 要件、カバレッジ、skill の結果、ブラウザー検証を評価する quality assurance (QA) custom agent を作成して選択した。
- フィルター機能の完全な変更をレビューし、フィルター用 PR に対して Agent Merge を承認した。
- コンテキスト、モデル、共有、オプションの cloud delegation を扱うスラッシュコマンドを確認した。

## 作成した成果

ワークショップには 2 つの PR マイルストーンがあります。どちらも更新済みの `main` から作成した個別のブランチにあります。

1. **星評価:** ゲームカードに既存の `starRating` と、評価なしの明示的な状態を表示します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、instructions を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを追加します。

フィルターの計画から PR の作成まで、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、この作業を 1 つの PR にまとめました。

## 検証方法の違い

コードは複数の方法で確認しました。自動テスト、自分によるブラウザー確認、MCP を通じた Copilot によるブラウザー操作です。`quality-checks` skill は unit test、lint、型チェックを実行し、新しい形式で結果を報告しました。PR 前に、QA は要件とテストカバレッジのレビューと合わせてこれらの結果を統合しました。

追加するテストは実際の不足を埋めるものにします。新しいテストを追加する必要がない QA 実行は正しい場合があります。マージ承認前にコードと証拠をレビューし、変更後は影響を受ける証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが作業結果を左右します。このワークショップでは、instructions の更新、skill のカスタマイズ、QA プロファイルの作成、MCP サーバーの構成を行いました。これらのカスタマイズは会話間で再利用し、チームのニーズに合わせて調整してください。instructions は基準を設定し、skills は反復可能なタスクを定義し、custom agents は専門的な役割を定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選択します。構築前にアプローチを検討する場合は **Plan**、対象を絞った変更に参加し続ける場合は **Interactive**、スコープが明確なタスクには **Autopilot** を使用します。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選択します。

インフラストラクチャと同じくらいコンテキストも重要です。作りたいもの、理由、方法を明確に説明すると、生成結果に大きな影響があります。

## さらに確認する機能

主要ワークフローは完了です。ほかに確認するとよい CLI 機能を紹介します。

- `/review` でコードレビューエージェントに変更の分析を依頼します。
- `/rubber-duck` で問題を整理し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並列に調整します。
- `/worktree` で別タスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを委任します。

## 次のステップ

ツールを上達させる最良の方法は、使い続けることです。本番コード、趣味のコード、長年構想していてまだ作れていない小さなアプリに活用してください。チームと学びを共有し、チームから学びましょう。いつも通り、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張するには、オプションの [Foundry Backer Conciergeシリーズ][foundry]に進んでください。ほかの環境と比較する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud] を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
