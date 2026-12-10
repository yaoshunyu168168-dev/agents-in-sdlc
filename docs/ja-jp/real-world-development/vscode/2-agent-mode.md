---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの単純な更新でも、通常は複数ファイルの変更とテスト実行を伴います。開発者は必要なファイルを探し、変更し、テストし、デバッグし、漏れたファイルを見つけて再度更新します。この作業は続きます。

ここで Copilot エージェントモードが役立ちます。

Copilot エージェントモードは IDE 内で自律的に動作します。既存のプロジェクト構成を調査し、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を修正します。エージェントモードを使ってサイトに新機能を追加する方法を確認します。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる体験向けに設計されています。エージェントモードは IDE 内でタスクを実行し、迅速なフィードバックと対話を可能にします。cloud agent はチームメンバーのように非同期で作業し、Issue と pull request を通じて対話するペアプログラマーです。

この演習では、次を学習します。

- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定し、調整された変更を行う方法。
- GitHub Copilot エージェントモードが UI とデータ層にまたがる新機能を実装する方法。
- マージ前に Copilot エージェントモードが生成した変更とテストをレビューする方法。

## シナリオ

ゲーム数が増えるにつれて、ユーザーがカテゴリーとパブリッシャーで絞り込めるようにしたいと考えています。前の演習ですでにパブリッシャーヘルパーを追加しているため、ここでは残りのデータ層、UI、テスト作業を Copilot エージェントモードで完了します。

## Tailspin Toys Web サイトを実行する

変更を始める前に、Tailspin Toys Web サイトを確認し、現在の機能を理解します。

この Web サイトは、開発者をテーマにしたボードゲーム用クラウドファンディングプラットフォームです。ゲーム一覧と詳細を表示します。単一の Astro appとして実装され、ビルド時に静的 HTMLをレンダリングします。ページは frontmatter内で Drizzle ORM を介してローカル SQLite データベースを直接参照します。別のバックエンド APIやクライアントサイドフレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、標準 DOM API を使ったスコープ付き Astro `<script>` で操作性を追加します。

### Web サイトを起動する

実行を簡単にするため、単一の Astro dev server を起動する `npm run dev` タスクがあります。

1. Codespace に戻ります。前の演習で `main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. フィルター用ブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備が完了すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> ブラウザーウィンドウを開く確認ダイアログが表示された場合は、**x** を選択して閉じてください。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながらターミナルの `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace を使用する場合、ターミナルの localhost リンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace と Web サーバーへ接続するプライベートトンネルです。

### Web サイトを確認する

Web サイトを起動したら機能を確認します。

- **Home Page:** タイトル、画像、説明付きのボードゲーム一覧を表示します。
- **Game Details Page:** ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの詳細ページに移動します。

## Copilotでバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。

新機能を追加する前に、バックログを確認します。テンプレートからプロジェクトをセットアップすると Issue のバックログが自動作成されるため、Copilot に一覧表示を依頼します。

1. Chat view のエージェントドロップダウンから **Agent** を選択します。
2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップ作成時に Claude Sonnet 4.5 を使用したため、このモデルを例として示しています。作成者は特定のモデルを推奨しているわけではありません。LLM は確率的に動作するため、提案がワークショップと異なる場合があります。

3. 次のプロンプトを Copilot に送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して Issue 一覧を取得します。
5. 生成された Issue 一覧を確認します。

## instruction ファイルを確認する

エージェントにコード生成を開始させる前に、Copilot のコンテキストとして使用する instruction ファイルを確認します。[UI][ui-instructions] instruction ファイルには、サイトへの機能追加方法に関するコンテキストがあります。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 構成、コンポーネント設計、テスト、アクセシビリティの方針を確認します。
3. Astro、Tailwind CSS、Drizzleなど、ファイル種類ごとの instructionへのリンクを確認します。

> [!TIP]
> instruction ファイルは、ほかの instruction ファイルやプロジェクトファイルを参照できます。パスは instruction ファイルの場所を基準にします。

## フィルター機能を実装する

フィルターを完成させるには、少なくとも次の3つの更新が必要です。

- データ層（`src/lib/`）のフィルター処理を追加または改善する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページのフィルター UI を更新する。

テストはマージ前に実行して成功させる必要があります。Copilot エージェントモードでこれらの作業を実行します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を選択し、UI instruction ファイルを追加します。
3. エージェントドロップダウンで **Agent** を選択したままにします。
4. モデルで **Claude Sonnet 4.5** を選択したままにします。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、関連ファイルを特定し、データ層、UI、テストを更新する様子を確認します。
7. テスト実行を求められたら **Continue** を選択します。
8. テスト失敗があっても Copilot はコード生成とテストを反復し、エラーを解消します。
9. 生成されたコードをレビューします。

> [!CAUTION]
> Copilot またはほかの AIツールが生成したコードは必ずレビューしてください。

10. 実行中の Web サイトをブラウザーで開き、新機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、Copilot エージェントモードを使って Tailspin Toys サイトに新機能を追加する方法を確認しました。

- Copilot エージェントモードが UI とデータ層にまたがる新機能を実装できる。
- プロジェクトを調査し、関連ファイルを特定し、調整された変更を行える。
- マージ前に生成された変更とテストをレビューできる。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、pull request を作成します。

### ボーナス演習 — ページネーションを実装する

ゲーム数が増えるため、ページネーションが必要になります。この演習で学んだ方法を使って、Copilot にページネーションの実装を依頼してください。

## リソース

- [Copilot の ask、edit、agentモードと使い分け][choose-mode]
- [VS Code の agentモード][vs-code-agent-mode]

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
