---
title: "レッスン 6 - Playwright MCP を使って機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または構成し、ブラウザーでフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、開発には多くの作業があります。データや外部サービスを扱い、Copilot が利用できる追加の自動化を用意する必要があります。ここで MCP サーバーが役立ちます。MCP サーバーは Copilot を CLI に組み込まれた機能の範囲から拡張し、ツールやサービスへのアクセスを広げます。

このレッスンでは、次の作業を行います。

- Model Context Protocol (MCP) と Copilot CLI における使用方法を理解します。
- Playwright MCP サーバーがまだ利用できない場合は追加します。
- エージェントにブラウザーを操作させ、フィルター機能を確認します。

## シナリオ

unit test と end-to-end test は重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。Copilot に、作業中の Web サイトをユーザーのように操作させることで、変更の検証をさらに自動化し、更新が期待どおりに動作する信頼性を高めます。

## Model Context Protocol (MCP)とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うことで、AI エージェントはリアルタイムで外部ツールやサービスと通信し、最新情報へのアクセスや操作の代行を行えます。

これらのツールとリソースは MCP サーバー経由で利用します。MCP サーバーは AI エージェントと外部ツールおよびサービスの橋渡しをします。各 MCP サーバーは、エージェントがアクセスできる異なるツールやリソースを提供します。

代表的な MCP サーバーには次があります。

- **[GitHub MCP Server][github-mcp]:** リポジトリ、Issue、pull request を管理する APIへのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]:** Playwright を使ったブラウザー自動化機能を提供します。

ほかにも多くの MCP サーバーがあります。GitHub は発見性とエコシステムへの貢献を目的として [MCP registry][mcp-registry] を提供しています。

> [!CAUTION]
> MCP サーバーはプロジェクトのほかの依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は追加し、Copilot がユーザーと同様に Web サイトを操作できるようにします。

> [!NOTE]
> Playwright MCP がすでに Copilot CLI に構成済みの場合は、セットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLIで次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> を押してサーバー種類 **STDIO** を確認し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Copilot に Playwright を使って機能を確認させる

これまで機能の動作を手動で確認しました。ここでは、Copilot に Playwright MCP サーバーを使って同じ確認を行わせます。

1. Copilot に Playwright MCP を使って機能を検証するよう、次のプロンプトを送信します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は MCP サーバーを自動的に検出して使用することが多いため、明示的に指示する必要はありません。しかし、使用すべきツールが分かっている場合は指示してもかまいません。結果の一貫性を高め、不要なトークン消費を減らせます。

2. Copilot がブラウザーで実行する手順を確認します。
3. レポートを読み、すべて期待どおりに動作することを確認します。

Copilot はサーバーを起動し、Playwright で Web サイトを操作し、サーバーを停止し、レポートを返します。

## まとめと次のステップ

Copilot CLIから実ブラウザーで Playwright MCP を使い、機能を確認しました。おさらいすると、次の作業を行いました。

- Model Context Protocol (MCP) と Copilot CLI における使用方法を学びました。
- 利用できない場合は Playwright MCP サーバーを追加しました。
- エージェントにブラウザーを操作させ、フィルター機能を確認しました。

次は、skill とブラウザーツールを専門的な役割として統合する [QA custom agent][next-lesson] を作成します。

## リソース

- [MCPとは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
