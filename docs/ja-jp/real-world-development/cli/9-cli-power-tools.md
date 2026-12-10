---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、およびオプションのクラウド委任を行うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様、GitHub Copilot CLI には操作用の多くのスラッシュコマンドがあります。これらのコマンドは高度な機能、内部情報、追加の構成オプションを提供します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使用しました。ここでは、ほかの便利なコマンドをいくつか確認します。

このレッスンでは、次の作業を行います。

- `/context` と `/compact` を使って Copilot の会話コンテキスト管理を確認します。
- `/model` を使って利用可能なモデルを確認します。
- `/share` によるセッションのエクスポートまたは共有方法を学びます。
- 並列作業、worktree、cloud agent への委任のオプションコマンドを確認します。

## シナリオ

CLI の基本ワークフローを完了しました。次に、コンテキスト管理、モデル切り替え、セッション共有、必要に応じた [Copilot cloud agent][about-cloud-agent] への作業委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

規模や複雑さが大きいタスクでは、モデルの最大コンテキストウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動的に圧縮します。また、スラッシュコマンドでコンテキストを確認したり、自分で圧縮したりできます。

1. Codespace に戻り、まだ開いていない場合はリポジトリのルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、system instructions、ツール、メッセージ、空き領域によるコンテキストの内訳を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力し、結果を比較します。会話が小規模な場合は大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI はコンテキストウィンドウが埋まると会話を自動的に圧縮します。圧縮のタイミングを選択するには `/compact` を使用します。関連のない別タスクに切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルによって得意分野が異なり、開発者ごとに好みも異なります。Copilot CLI では、利用可能なモデルを一覧表示し、使用するモデルを選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを維持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学習内容を共有すると、AI ツールの活用を改善できます。`/share` コマンドは、セッションを Markdown または HTML ファイルにエクスポートしたり、共有可能なリンクを作成したり、GitHub gist に公開したりできます。

1. `/help` を入力し、使用中のバージョンで利用可能な `/share` オプションを確認します。
2. セッションを共有する場合は、目的に合った宛先を選択します。たとえば、ローカルの Markdown エクスポートには `/share file` を使用します。
3. 誰かに送信または公開する前に、エクスポート内容を確認します。セッションのエクスポートには、プロンプト、応答、プロジェクト詳細が含まれる場合があります。

リンクや gist の公開はオプションです。チームが共有する予定のないリポジトリまたは会話の内容は公開しないでください。

## オプション: 拡張または委任する

ワークショップの主要部分は完了です。Copilot CLI は規模の大きいタスク向けに次のコマンドも提供しています。

- `/fleet` は独立したサブタスクを subagent に分割し、並列実行できます。
- `/worktree` は別タスク用に分離された Git worktree を作成できます。
- `/delegate` は Copilot cloud agent にタスクを委任できます。cloud agent は非同期で作業し、pull request を作成する場合があります。

これらのコマンドは、追加の worktree またはリモート作業を作成する可能性があるためオプションです。使用する前に、スコープが明確で新しいタスクを開始し、通常のワークフローで結果をレビューしてください。非同期エージェントの作業について詳しく学ぶには、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使うと、構成、セッション共有、内部で起きている処理を確認できます。このレッスンでは、次の作業を行いました。

- `/context` と `/compact` を使って Copilot の会話コンテキスト管理を確認した。
- `/model` を使って利用可能なモデルを確認した。
- `/share` によるセッションのエクスポートまたは共有方法を学んだ。
- 並列作業、worktree、cloud agent への委任のオプションコマンドを確認した。

Copilot CLI にはほかにも多くのスラッシュコマンドがあります。続けて[学習内容を振り返り][next-lesson]、次の学習ステップを確認しましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
