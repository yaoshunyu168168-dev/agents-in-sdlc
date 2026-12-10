---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、ユーザーエクスペリエンスの改善と機能追加に関連する3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることは重要です。

GitHub.com の [agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。この mission controlでは、pull request (PR) が開いているすべてのエージェンタスクを確認できます。実行された操作を確認でき、進行中のセッションに追加のガイドラインを与えたり方向を修正できます。

このレッスンでは、次の作業を行います。

- agents ページを確認して cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

エージェントにハイコントラストモードを作成させたあと、チームはライトモードも追加した方がよいと判断しました。サイトのスタイル更新とモード切り替え機能の実装が進行中なので、ライトモードも含めるのが自然です。エージェントにハイコントラストモードに加えてライトモードも追加するよう指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左ペインのタスク一覧を確認します。割り当てた次のタスクが表示されます。
   - コードベースのドキュメント更新。
   - ゲーム変更用 API の生成。
   - Web サイトへのハイコントラストモード追加。
3. 実行中のタスクを1つ選択し、Copilot が実行した内容を確認します。次のような手順が含まれます。
   - リポジトリからコードをチェックアウト。
   - Copilot の作業環境を作成。
   - MCP サーバーをセットアップ。
   - 割り当てられたタスクを完了するためにさまざまなステップを実行。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状態と採用したアプローチによって異なります。

4. 右側に表示される PR ペインにも注目してください。追加の監視に必要な PR と変更ファイルを確認できます。

## cloud agent を操作する

アクティブなタスクを確認できたので、ハイコントラストモードの作業中にライトモードの切り替えも含めるよう Copilot に依頼します。

1. ハイコントラストモードの追加に関連するセッションを選択します。Copilot が使用する名前や現在の作業状態によって、タイトルは異なる場合があります。

    ![mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セッションを数分間確認し、セットアップが完了して作業を開始したことを示すまで待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![cloud agent タスクと Steer active session while copilot is working ダイアログを示す agents ページのスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業フローに追加することを確認します。

## Copilot に作業を任せる

前と同様に、Copilot は更新されたタスクに取り組みます。メッセージ送信時に実行中だったステップが完了した後、新しいリクエストを作業フローに組み込みます。

完了まで数分かかるため、ここまで学び確認した内容を振り返るよいタイミングです。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent タスクを監視・操作する中央ハブである Copilot agents ページを確認しました。mission controlでは、アクティブなタスクと完了済みタスクを追跡し、実行中の作業をレビューし、進行中のタスクのスコープ変更や追加ガイドラインを与えられます。

次の概念を確認しました。

- mission controlと agents ページで cloud agent タスクを監視した。
- 進行中のセッションに追加機能を依頼するよう方向を修正した。

アクセシビリティ機能の作業が完了したら、[Copilot が作成した pull request を反復改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [Custom agentsについて][custom-agents]

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
