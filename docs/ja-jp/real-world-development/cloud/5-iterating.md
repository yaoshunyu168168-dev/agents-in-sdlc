---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザーエクスペリエンスの改善と機能追加に関する複数のタスクで GitHub Copilot と作業しました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、ハイコントラストモードとライトモードの切り替えを含むアクセシビリティ機能を Copilot に依頼しました。コードの変更を確認し、必要に応じて Copilot に改善フィードバックを送ります。

### シナリオ

繰り返し説明したとおり、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスを適用します。この方針に従い、チームにレビューを開始する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認します。

## Security と Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全性を維持するためのセキュリティ制約があります。主な制約は次のとおりです。

- Copilot のリポジトリ権限は読み取り専用です。書き込み権限はコードを使用するブランチだけに付与されます。
- cloud agent は GitHub Actions 内で実行され、作業用に分離された一時的な環境を作成します。
- GitHub Actions ワークフローの実行には、人による承認が必要です。
- MCP サーバーを含む外部リソースへのアクセスはデフォルトで制限されています。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が生成した最初の pull request (PR)、コードへのドキュメント追加を確認します。github.com の標準 PR インターフェイスを使用します。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。これは想定済みです。Copilot はデフォルトで外部リソースへのアクセスが制限されているためです。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.comでリポジトリに戻ります。
2. **Pull Requests** を選択して PR 一覧を開きます。
3. **Add missing documentation** のようなタイトルの pull request を開きます。

> [!NOTE]
> Copilot がまだタスクを処理中の場合、PRには **[WIP]** フラグが付いています。その場合は Copilot が作業を完了するまで待ちます。完了まで数分かかるため、休憩や振り返りに使ってください。

4. 準備ができたら **Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc doc comments などの更新されたコードを確認します。正確な変更内容は異なる場合があります。

   TSDoc doc comments、TypeScript 規約、コメントヘッダーを確認します。これらは演習2の開始時に確認した custom instruction ファイルから得られます。

6. 更新内容を確認し問題なければ、**Conversation** タブに戻ってスクロールします。
7. ワークフローの承認待ちであることを示すインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)
9. チェックセクションにワークフローがキューされます。問題がなければ、単一の Astro app のプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR 上で Copilot と連携することは一方通行ではありません。ほかのチームメンバーと同様に、PR のコメントやコードのインラインコメントで Copilot をメンションできます。Copilot はコメントを検出し、別セッションを開始して対応します。結果は非決定的なので、依頼する文面を一律に指定することはできません。更新を依頼する例は次のとおりです。

- 各コードファイルの先頭に、目的を簡潔に説明するコメントヘッダーを追加します。
- TypeScript ファイルと Astro ファイルに TSDoc doc comments を追加します。
- Astro app の構成を説明する README を作成します。

1. `@copilot` をメンションして、生成されたドキュメントの変更を依頼します。
2. **View Session** を選択し、Copilot の作業を確認します。
3. **Back to pull request** を選択して PR に戻ります。
4. Copilot が変更を完了すると、新しいコミットが PR に追加されます。
5. **Files changed** タブで変更をレビューします。

満足するまで反復できます。準備ができたら、PR を draft から ready に変更し、`main` ブランチへマージします。

![PR を ready に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対応して Copilot が生成した PR を確認します。

1. GitHub.comでリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** に類似したタイトルの PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題なければ **Conversation** タブに戻り、スクロールします。
6. ワークフローの承認待ちインジケーターを確認します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。
8. プロジェクトチェックの成功を確認します。
9. **省略可能:** Codespaceでこのブランチに切り替えて関連ゲーム機能を手動テストできます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同様に、cloud agent と反復して更新を依頼できます。

## アクセシビリティ機能をレビューする

最後に、custom accessibility agent を使って実装されたアクセシビリティ機能を確認します。この PR には、演習3で割り当てたハイコントラストモードと、演習4で mission controlから依頼したライトモードの両方が含まれます。

1. GitHub.comでリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** に類似したタイトルの PR を開きます。
4. **Files changed** タブで生成されたコードをレビューします。
5. 特に次の点を確認します。
   - モード切り替え用 UI コンポーネント。
   - ユーザー設定を保持するための local storage。
   - ハイコントラストモードとライトモードの CSS またはスタイル変更。
   - ARIA ラベル、キーボードナビゲーションなどのアクセシビリティ属性。
   - モード切り替えを管理する JavaScript/TypeScript コード。
6. 問題なければ **Conversation** タブで承認待ちワークフローを確認します。
7. 必要に応じて **Approve and run workflows** を選択します。
8. プロジェクトチェックが成功するまで待ちます。
9. **省略可能:** このブランチに切り替えて、ブラウザーでハイコントラストモードとライトモードをテストし、ページ再読み込み後も設定が保持されることを確認します。

アクセシビリティ custom agentが、アクセシビリティのベストプラクティスに沿って Copilot の実装をガイドしたことが分かります。

## 省略可能な演習 — 委任を継続する

cloud agent は実際のバックログ項目を任せ、ほかの作業に集中できる場合に最も効果的です。リポジトリにさらに Issue を作成し、Copilot に割り当てる習慣を作りましょう。

- ゲーム詳細ページに支援者向けフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agentハーネスを完了しました。このレッスン全体で、次の作業を行いました。

- cloud agent の出力への影響を確認できるよう、このリポジトリの custom instruction ファイルを確認した。
- Issue を Copilot cloud agent に割り当て、環境構築、計画、非同期実行を確認した。
- アクセシビリティ用 custom agent を作成して使用し、ハイコントラストモードとライトモードの切り替えを追加した。
- Copilot agents ページを mission controlとして使用し、アクセシビリティセッションを監視・操作した。
- cloud agent の pull request をレビューして反復改善し、`@copilot` をメンションして変更を依頼し、ワークフローを承認した。

## レビューと次のステップ

Cloud agentハーネスを完了しました。ほかのハーネスと組み合わせることで、ここで実践した内容を補完できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDEから Copilot Chat エージェントモードと MCP統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan モード、Autopilot モード、agent skills、QA custom agent、Playwright MCP、Agent Merge、cloud agentへの省略可能な `/delegate` ブリッジを使って、レビュー済みの変更を2件作成します。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングまたはテストカバレッジの Issue を cloud agent に割り当てます。
- 別の領域向け custom agent を作成します。
- 別のスタック向けに `copilot-setup-steps.yml` を構成します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agentsについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent setup workflow のベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの構成][agent-firewall]

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
