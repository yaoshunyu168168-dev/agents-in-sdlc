---
title: "レッスン 2 - 星評価を追加する: 最初の小さな成果"
description: "Copilot CLI を使ってゲームカードに小さな変更を加え、転送されたブラウザーで確認し、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したので、次はプロジェクトに最初の変更を加えます。変更は小規模にします。ゲームのデータには星評価がありますが、ホームページのゲームカードにはまだ表示されていません。エージェントに表示を依頼し、変更をレビューし、最初の pull request としてマージします。

このレッスンでは、次の作業を行います。

- 機能ブランチで対象を絞った Copilot 会話を開始します。
- プロジェクトに小さな変更を依頼します。
- `/diff` を使って変更をレビューします。
- 転送されたブラウザーでアプリを実行し、変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかし、ホームページのゲームカードにはタイトル、カテゴリー、パブリッシャー、説明しか表示されません。ウォームアップとして、各カードに既存の評価を表示するようエージェントに依頼します。自己完結した小規模な変更で、最初のセッションに適しています。

## 会話の構造

**会話**は、Copilot CLI にタスクを依頼する場です。Copilot app と異なり、通常の CLI 会話では専用の worktree を作成せず、ターミナルで現在チェックアウトされているリポジトリと Git ブランチを使用します。保存した会話を再開すると以前のやり取りに戻れますが、ファイルとブランチはディスク上の通常の Git 状態です。

会話では主に、プロンプトとエージェントの応答、プロジェクトを調査および編集するツールアクティビティ、`/diff` で確認できる変更の 3 つを扱います。

## 会話を開始して変更を依頼する

新しい会話を開始し、機能の実装を始めます。

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. Copilot を次のコマンドで起動します。

   ```bash
   copilot --yolo
   ```

4. `/new` スラッシュコマンドを使用し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを調査し、ゲーム詳細の表示に使用するファイルを特定し、必要なコードを作成します。これで Copilot CLI を使って新機能を追加できました。

## 差分をレビューする

小規模な変更でも、AI が生成したすべての変更はマージ前にレビューする必要があります。ここで Copilot CLI 内の変更を確認します。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. 評価が存在する場合は数値、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェックの結果をレビューし、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含むすべての生成 AI は確率的に動作するため、実際のコードは例と完全には一致しない場合があります。特定の実装ではなく、動作をレビューしてください。

## 変更を確認する

コードを読むだけで動作を判断するのは避けましょう。Copilot に Web サイトを起動させ、Codespaces の転送ブラウザーで更新された UI を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. ゲームカードに評価が5点満点で表示されることを確認します。
4. Copilot に起動したサーバーを停止するよう依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の pull request を作成してマージする

機能の作成が完了したら、新しいコードをプロジェクトにマージする pull request (PR) を作成します。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は既存のコミットを push して PR を作成し、PR URL を表示します。
3. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、Copilot CLI が表示した URL を選択して PR を開きます。
4. 変更されたファイルとチェックをレビューします。
5. 準備ができたら **Merge pull request** を選択し、マージを確定します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

GitHub Copilot CLI を使って最初の変更を実装し、リリースしました。具体的には、次の作業を行いました。

- 機能ブランチで対象を絞った Copilot 会話を開始した。
- ゲームカードの変更をエージェントに依頼した。
- `/diff` を使って変更をレビューした。
- 転送されたブラウザーでアプリを実行し、星評価を確認した。
- 最初の pull request を作成してマージした。

次は、[フィルター用 Issue から開始し、Plan モードと Autopilot モードを使用して][next-lesson]、より大規模な機能を構築します。

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
