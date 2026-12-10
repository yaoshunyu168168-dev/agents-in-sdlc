---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードで Issue からフィルター機能を構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初は、プロジェクトに小規模な機能を追加しました。しかし、規模の大きい変更には、より堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存ワークフローに適合するよう設計されており、正しい方法で正しいものを構築できます。ここからは、Issue を使って機能を作成し、コードの妥当性を確認し、動作を検証し、プロジェクトへマージする、エージェント主導の開発プロセスを順に学びます。

> [!NOTE]
> 機能ワークフローを続ける間は、同じ会話とブランチを使用します。通常は作業対象ごとに異なるブランチや PR を使用しますが、このワークショップでは主要な概念に集中するため簡略化しています。

このレッスンでは、次の作業を行います。

- GitHub Issue から新しい Copilot 会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

## シナリオ

Tailspin Toys のカタログは拡大しており、ユーザーはカテゴリーとパブリッシャーでゲームを絞り込む必要があります。バックログの Issue に機能の概要はありますが、カテゴリーの組み合わせ方などの詳細は、コーディング前に合意が必要です。Plan モードで決定事項を整理し、Autopilot で範囲を限定した実装を承認します。

## 開発フローの背景

AI コーディングエージェントを開発フローに導入しても、基本的な流れは変わりません。むしろ、その重要性が高まります。多くの開発者は、次のような流れに従います。

1. 何をする必要があるかを記した Issue から開始します。
2. 作成する機能の計画を立てます。
3. コードを作成してレビューします。
4. テストを実行してコードを検証します。
5. 新機能を手動で検証します。
6. pull request (PR) を作成します。
7. コードレビューと continuous integration が成功したらマージします。

> [!NOTE]
> チームや organization により詳細は異なりますが、多くは上記の基本的な流れに沿います。

この標準的なアプローチに従えば、AI が生成したコードは要件を満たし、手動で作成したコードと同じ検証を受けます。

## 会話モード

**会話モード**は、エージェントに与える自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押してモードを切り替えます。

- **Interactive:** エージェントと協力して作業します。変更を提案し、次に進む前に入力を待ちます。
- **Plan:** まず計画を作成し、プロジェクトファイルの編集をブロックします。
- **Autopilot:** コード作成、テスト実行、タスク完了までの反復をエージェントが自律的に行います。

まず Plan モードで計画を確認し、その後 Autopilot モードで実装します。

## Issue から開始する

フィルター機能の作業を始める前に、Codespace に戻り、リポジトリとターミナルの準備を確認します。

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルター用ブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を2回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** という Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトが `#7` などで始まることに注目してください。`#` を使うと GitHub Issue または PR をコンテキストに追加できます。

## フィルター機能を計画する

計画によって、Copilot に任せる前に機能の実装方法やタスクの進め方を定義できます。複雑な作業では、計画に時間をかけることをお勧めします。Plan モードに切り替えて、計画の作成を依頼します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプト下のモード表示が **Plan** になっていることを確認します。
2. 前の手順で追加した Issue 参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot が計画を作成します。まずプロジェクトを調査し、最適なアプローチを決定します。

3. 必要に応じてフィルターの動作について質問される場合があります。希望する動作に基づいて回答します。正解は1つではありません。
4. 計画が完了したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 上下にスクロールして計画をレビューします。
6. 決定事項と一致しない部分があれば、修正を依頼します。

## Autopilot を承認する

計画を作成してレビューしたら、実装を始めます。Copilot に処理を任せるため Autopilot を使用します。

1. **Accept plan and build on autopilot (recommended)** または、使用中のバージョンで似た名前のオプションを選択します。
2. プロンプト下のモード表示が **Autopilot** になっていることを確認します。
3. Copilot が計画に沿って反復し、コードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認すると直ちに実装が始まる場合があります。承認前に計画を確認してください。依存関係の不足やポート競合が報告された場合は、チェック完了として扱う前にセットアップの問題を解決します。

## 実装をレビューして検証する

生成されたコードは、ほかのコードと同様にマージ前にレビューする必要があります。コードを確認し、サイトを実行して動作を検証します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示に **Plan** または **Autopilot** が表示されていないことを確認します。
2. `/diff` を入力し、フィルターの実装とテストを確認します。
3. 結果を Issue と計画中に決定した事項と比較します。
4. コードレビューが完了したら、<kbd>Esc</kbd> を押して diff 表示を終了します。
5. プロジェクトのチェック出力を確認し、失敗があれば Copilot に解決を依頼します。

## 新機能を確認する

コードは問題なさそうですが、実際に動作しますか。前回と同様にアプリを起動し、Codespaces の転送ポート経由でサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. カテゴリーフィルター、パブリッシャーフィルター、計画で合意した組み合わせを確認します。
4. リセット動作と結果ゼロ件の動作が Issue および決定事項と一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

異なる会話モードを使って機能を構築・レビューしました。このレッスンでは、次の作業を行いました。

- GitHub Issue から新しい Copilot 会話を開始した。
- Plan モードで要件を定義した。
- Autopilot モードで新機能を実装した。
- コードをレビューした。
- 転送ブラウザーで機能を手動検証した。

次は、[custom instructions を使って][next-lesson]コード生成方法を詳しく理解し、文書化された規約に従うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
