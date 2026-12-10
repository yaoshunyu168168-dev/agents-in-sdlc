---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: Custom agents →][next-lesson]

エージェントモードでフィルター機能を構築しました。pull request を作成する前に、ブラウザーで実際に動作することを確認します。自分で操作する代わりに、**Playwright MCP サーバー**を接続して Copilot に実ブラウザーで機能をテストさせます。

この演習では、次の作業を行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot に新しいツールを提供する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストさせます。
- ブランチを公開し、フィルター作業の pull request を作成します。

## MCPとは

エージェントモードはエディターの外部ツールへアクセスできると、より強力になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスと通信する標準的な方法です。

![エージェントモードの内部構成と、MCP サーバーおよび VS Code 拡張機能から提供されるツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[MCP](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する方法を提供します。リソースから最新情報を取得し、ツールを使って操作を代行できます。

MCP サーバーは AI エージェントと外部ツールやサービスの橋渡しをします。各 MCP サーバーは、エージェントがアクセスできる異なるツールやリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server):** GitHubリポジトリ、Issue、pull request を管理する APIへのアクセスを提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp):** Playwright を使ったブラウザー自動化を提供します。

GitHub は多様なツールを発見しやすくするため [MCP registry](https://github.com/mcp) を提供しています。

> [!CAUTION]
> MCP サーバーはプロジェクトのほかの依存関係と同様に扱ってください。ソースコードを確認し、公開元を検証し、セキュリティへの影響を考慮してください。

## MCP構成を確認する

VS Code ワークスペースで利用可能な MCP サーバーは `.vscode/mcp.json` に構成されています。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーが構成済みであることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクトテンプレートに含まれているため、前の演習で Copilot がバックログを読めました。Copilot は VS Code を介してリモート GitHub MCP サーバーに接続し、初回利用時に GitHub 認証を行います。

## Playwright MCP サーバーを追加する

次に2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が制御できるブラウザーを提供します。

1. `.vscode/mcp.json` に次の `playwright` エントリを `github` と並べて追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` はローカルサーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーをウィンドウなしで実行するためのオプションです。

> [!NOTE]
> Tailspin Toys プロジェクトではすでに Playwright を end-to-end testに使用しています。ブラウザーが不足していると Copilot が報告した場合は、`npx playwright install chromium` を実行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーをオンデマンドで起動します。Copilot がサーバーのツールを必要とすると、VS Code がサーバーを起動し、信頼確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリ上に表示される **Start** を選択し、構成が正しいことを確認します。
2. VS Code がサーバーを信頼するか確認を求めたら、構成を確認して信頼を選択します。

手動起動は省略可能です。省略した場合、次のステップで Copilot がツールを必要とするときにサーバーが起動します。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は Copilot に実ブラウザーを提供します。エージェントがページを開き、移動し、フィルターを適用し、結果を報告できます。

サーバーを接続し、アプリを実行した状態で、次のプロンプトを Copilot に送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot が Playwright MCP サーバー経由でブラウザーを起動し、各ステップを実行し、結果を報告します。Issue の受け入れ基準と照合し、問題があれば修正を依頼します。

> [!NOTE]
> テストではアプリが `http://localhost:4321` で実行されている必要があります。dev server を停止している場合は、プロンプト送信前に再起動してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認できたら、チームがレビューできる pull request (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルで Copilot の変更をレビューします。
2. **+** アイコンを選択して変更をステージングします。
3. **Sparkle** ボタンでコミットメッセージを生成します。
4. **Publish** を選択してブランチをリポジトリへ pushします。

## pull request を作成する

github.comや GitHub CLIなど複数の方法で PR を作成できます。Copilot を使って関連 Issue を見つけ、関連付けた PR を作成します。

1. Copilot Chat パネルで **New Chat** を選択します。
2. エージェントドロップダウンで **Agent** を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot に操作を許可します。
5. Copilot が Issue を検索し、正しい Issue を特定して PR を作成します。
6. Copilot が生成したリンクを選択して PR をレビューします。**まだマージしないでください**。

## まとめと次のステップ

この演習では、次の作業を行いました。

- Model Context Protocol (MCP) と MCP サーバーが Copilot に新しいツールを提供する仕組みを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーでフィルター機能を手動テストしました。
- ブランチを公開し、フィルター作業の pull request を作成しました。

次は、アクセシビリティレビューなどの対象を絞ったタスクを効率化する [custom agent を作成][next-lesson]します。

## リソース

- [MCPとは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
