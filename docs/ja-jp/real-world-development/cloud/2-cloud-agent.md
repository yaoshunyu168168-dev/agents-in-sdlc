---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instructions][previous-lesson] |
|:--|

技術的負債に悩まない organization はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残っている機能要求などがあります。GitHub Copilot cloud agent は、コード更新や機能追加などを自律的に実行できます。エージェントが作業を完了すると、人間の開発者がレビューできる draft PR を作成します。これにより、単純作業を任せられ、開発を加速し、開発者はより大局的な課題に集中できます。

Copilot cloud agentでは、次を確認します。

- コード生成のための環境をカスタマイズする。
- 操作を安全に実行する。
- スコープが明確な Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toysには解消したい技術的負債があります。当初サイトを作成した請負業者はドキュメントを不十分な状態で残し、実際にはほぼありません。最初のステップとして、アプリケーション内のすべての exported functions に TSDoc doc comments を追加してほしいと考えています。

また、デザインチームはゲームの発見性を高める準備を進めています。各ゲームの詳細ページに、同じカテゴリーのほかのタイトルなど関連ゲームを表示し、ユーザーがブラウジングを続けられるようにしたいと考えています。現時点では洗練した実装は不要で、UX の受け入れテストに使える状態が必要です。これはブロッカーですが、ほかの優先度の高い Issue があるため後回しになっています。

どちらも優先度を下げられがちなタスクで、Copilot cloud agent に割り当てるのに適しています。cloud agent は非同期で作業し、開発者はほかのタスクに集中できます。完了後に Copilot の作業をレビューし、期待どおりか確認します。

## GitHub Copilot cloud agent を紹介する

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で利用できます。割り当て後、Copilot は進捗を追跡する draft pull request を作成し、環境をセットアップして作業を開始します。作業中または完了後に Copilot のセッションを確認できます。提案された解決策をレビューできる状態になると、pull requestでメンションされます。

## スコープが明確な instruction の重要性

GitHub Copilotには魔法はありません。考える作業を省略できるわけではありません。一見単純な操作でも、詳細を確認すると複雑になる場合があります。[Copilot cloud agentにタスクを渡すスコープを慎重に設計][cloud-agent-best-practices]してください。AI ペアプログラマーとして扱い、段階的に作業し、学習し、試行しながら調整します。生成 AI を導入してもソフトウェア開発の基本は変わりません。

## このリポジトリの Custom instructions

前の演習で custom instructions と Copilot をガイドする仕組みを確認しました。すでに hands-on 演習を完了している場合は、`.github/copilot-instructions.md` の動作を確認できます。完了していない場合は、ここで簡単に確認します。Copilot cloud agentに作業を割り当てる前に、このリポジトリに含まれる instruction ファイルを読み取り専用で確認し、後で実際の影響を確認できるようにします。

リポジトリの GitHub Web UI または実行中の Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` - 特に TypeScript規約と TSDoc doc comments の **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md` - instruction の適用範囲を `**/*.test.ts` ファイルに限定する `applyTo` frontmatter を確認します。

次のセクションで `Code lacks documentation` Issue を cloud agentに割り当てるときは、生成された pull requestで TSDoc doc comments、TypeScript規約、コメントヘッダーを確認します。これらはこれらの instruction ファイルから得られます。後の演習で PR をレビューするときにも再度説明します。

## Copilot cloud agent の開発環境をセットアップする

コード作成には、参加者に関係なく特定の環境とセットアップスクリプトが必要です。これにより依存関係やツールが適切な状態になります。Copilot にタスクを割り当てる場合も同様です。

cloud agent は作業環境として [GitHub Actions][github-actions]を使用します。[setup workflow][setup-workflow]を作成して環境をカスタマイズできます。作業前に実行される `.github/workflows/copilot-setup-steps.yml` ファイルで構成します。必要な開発ツールと依存関係へのアクセスを提供します。ラボでは事前構成されており、Node.js、プロジェクトの依存関係、end-to-end test用ブラウザーバイナリ、単一の Astro app 用に移行・シードされた SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

このワークフローはほかの GitHub workflow と似ていますが、重要な点があります。

- `copilot-setup-steps` という単一ジョブを含みます。
- Copilot が pull request の作業を開始する前に GitHub Actions で実行します。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動実行できます。

## ドキュメントを追加する

ドキュメントの重要性は理解されていますが、プロジェクトでは古くなっているか、存在しないことがあります。これは対処されずに生産性を下げ、コードベースの保守や新しい開発者の参加を難しくする技術的負債です。Copilot はドキュメント作成に優れているため、Copilot cloud agent に割り当てるのに適した Issueです。バックグラウンドで必要なドキュメントを生成します。後の演習で作業をレビューします。

1. 新しいブラウザータブで github.comのリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次に設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択します。

  ![Issueへの Copilot 割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot 割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. タイトルが `[WIP]: Code lacks documentation` に似た新しい PR を開きます。
12. 数分後、Copilot が todo リストを作成します。

> [!NOTE]
> PR に todo リストが表示されるまで数分かかる場合があります。Copilot は環境を作成し、プロジェクトを分析し、問題解決の最適な方法を決定します。

13. リストと実行予定のタスクを確認します。
14. PR タイムラインを下にスクロールし、Copilot が Issue の作業を開始したという更新を確認します。
15. **View session** を選択します。

  ![Copilot セッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ウィンドウを更新する必要があります。

16. ライブセッションをスクロールして、Copilot がコード調査、状態把握、計画、コード作成を行う様子を確認します。

この処理には数分かかります。Copilot cloud agent の主な目的は、タスクを非同期に実行し、ほかの作業に集中できるようにすることです。別タスクを割り当てることで、この機能を活用します。

## ゲーム詳細ページに関連ゲームセクションを追加する

GitHub Copilot cloud agent の利点の一つは作業を分割できることです。デザインチーム向けの関連ゲームセクションは時間がかかる作業ではありませんが、その時間をほかの作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.comでリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** を `Show related games on the game details page` に設定します。
6. **Description** を次に設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択します。
9. **Assign** を選択します。

作業が開始されると、Issue の最初のコメントに目の絵文字 `👀` が表示されます。

![Issue で作業中であることを示す Copilot の目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot が2つ目のリクエストに取り組みます。cloud agent は SWE と同様に作業するため、常に監視する必要はありません。完了後にレビューします。次は custom agentsの作成と使用に進みます。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent を使うと、非同期に実行する Issue を Copilot に割り当てられます。技術的負債への対応、新機能の作成、フレームワーク間の移行支援にも利用できます。

確認した概念は次のとおりです。

- コード生成環境のカスタマイズ。
- 操作の安全性。
- スコープが明確な Issue の重要性。
- Issue を Copilot に割り当てる方法。

cloud agent がバックグラウンドで作業している間、custom agentsの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも使用][cloud-agent-mcp]でき、custom instructions を利用できます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent setup workflow のベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agents →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
