---
title: "レッスン 7 - QA エージェントの作成と使用"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動チェックを実行し、Playwright MCP を使ってブラウザーでフィルターの操作感を確認しました。次は、明確に定義された QA プロセスを持つ custom agent にこれらの機能を統合します。

このレッスンでは、次の作業を行います。

- custom agent が instruction、skill、MCPツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルター Issue に対する結果をレビューします。

## シナリオ

Tailspin Toys は pull request (PR) を作成する前に、要件、コード品質、自動チェック、テストカバレッジ、ブラウザー動作を一貫してレビューしたいと考えています。custom agent は QA プロセスを調整し、再利用可能なレポートを提供できます。

## Custom agentとは

custom agent は Markdown プロファイルで定義する、Copilot の専門化されたバージョンです。プロファイルには目的、instruction、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

カスタマイズにはそれぞれ異なる役割があります。リポジトリ instruction はチームの基準を記述し、`quality-checks` skill は反復可能なチェックをまとめ、Playwright MCP はブラウザーツールを提供します。QA プロファイルは、これらの機能を使って要件を評価し、結果を報告する方法を Copilot に指示します。これらを置き換えるものではなく、追加の会話も必要ありません。

## QA プロファイルを作成する

機能 PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルには QA が実行するチェックと、守るべき境界を定義します。

1. Codespace に戻り、フィルター会話が Interactive モードになっていることを確認します。
2. デフォルトエージェントに新しい custom agent の作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、プロファイルを確認し、意図した QA ワークフローと境界が取得されていることを確認します。これにより、検証だけが目的なのに機能を変更する不完全または過度に広いエージェントを防げます。

1. `/diff` を入力して `.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、指定するとエージェントの表示名を明確にできます。
3. プロファイルの instruction を読み、QA が要件から開始し、リポジトリ instruction に従い、`quality-checks` skill を実行し、Playwright MCP を使用することを確認します。
4. QA が証拠付きで結果を報告し、実装コードを変更する前に確認し、コミットや PR 作成を行わないことを確認します。
5. 責務または境界が不足している場合は、続行前にデフォルトエージェントに修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトエージェントを読み込みます。プロファイル作成後に同じフィルター会話を再開し、QA を選択して、コンテキストにある Issue と計画の決定事項を使用できるようにします。

1. 次のプロンプトを使ってエージェントを有効化します。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりの場合は、利用可能なエージェント一覧に表示されないことがあります。エージェントは存在するので、上記のコマンドで有効化できます。

2. 次のプロンプトで QA エージェントに機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提供されたレポートを確認します。

## まとめと次のステップ

再利用可能な専門エージェントをワークフローに追加し、その作業をレビューしました。このレッスンでは、次の作業を行いました。

- custom agent が instruction、skill、MCPツールと連携する仕組みを確認した。
- 再利用可能な品質保証プロファイルを作成して確認した。
- QA エージェントを選択し、フィルター Issue に対する結果をレビューした。

実装、skill の更新、QA プロファイル、テスト、検証レポートの準備が整いました。次は、[機能 PR と Agent Mergeでまとめます][next-lesson]。

## リソース

- [Copilot CLI 用 custom agents の作成][create-agents]
- [Custom agent configuration][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
