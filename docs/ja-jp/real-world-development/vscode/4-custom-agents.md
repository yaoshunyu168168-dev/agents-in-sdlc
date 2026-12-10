---
title: "演習 4 - Custom agents"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agentsとは

GitHub Copilot の [custom agents][custom-agents-concept]を使うと、開発ワークフロー内の特定タスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルとしてエージェントを定義すると、特定の作業をより効果的に実行するための明確な instruction、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に与えられます。チームは専門知識を再利用可能なエージェントに組み込めます。[WCAG][wcag]準拠を強制するアクセシビリティエージェント、安全なコーディングを実践するセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなどがあります。

custom agent は、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAML frontmatter があり、その後にエージェントの動作、専門知識、instruction を定義する Markdown プロンプトがあります。

### Custom agentsと agent skillsの比較

custom agentsと [agent skills][agent-skills-concept]には一部重なる部分があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。分け方は、**custom agent** は作業者、**skills** はツールです。

custom agentsには独自のコンテキストウィンドウがあり、作業の一環として skills やほかのエージェントをオーケストレーションできます。このラボでは、アクセシビリティ custom agent がアクセシビリティガイドラインに照らしてサイトをレビューおよび更新します。その一環として、pull request ワークフローの skill やテストを実行・管理する skill を呼び出す場合があります。

> [!NOTE]
> custom agent を作成する唯一の正解はありません。AI と同様、環境やシナリオに合う方法をテストして反復してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにすることを目標にしています。最近のフィードバックでは、テキストと背景のコントラストが不足しているため、現在のダークテーマを読みづらいと感じるユーザーがいることが分かりました。このアクセシビリティ課題に対応するため、デザインチームはユーザーがオン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。custom agent を使って機能を生成します。

この演習では、次の作業を行います。

- 既存のアクセシビリティ custom agent を確認する。
- Copilot Chatでアクセシビリティエージェントを使い、ハイコントラストモードを実装する。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent がすでに作成されています。内容を確認し、Copilot をどのようにガイドするか理解します。

Codespace に戻り、ターミナルを開いて、アクセシビリティ作業用に `main` から新しいブランチを切ります（演習3のフィルター PRは別に保ちます）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> custom agentには、`name` と `description` を含む frontmatter が必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトを生成する際の主な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴とミスの一覧。

## Copilot Chatで custom agent を使用する

VS Code は、`.github/agents` に定義されたすべての custom agentを Copilot Chatビュー下部のエージェントドロップダウンに表示します。custom agentを選択すると、チャットセッションのスコープがエージェントの instruction とツールに限定されます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに指定します。

1. Chat view のエージェントドロップダウンから **Agent** を選択します。

   ![Chat view のエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. チャットビュー下部のエージェントドロップダウンを開きます（アクティブエージェントを表示し、既定では **default** です）。
3. 利用可能なエージェント一覧から **Accessibility agent** を選択します。
4. アクセシビリティエージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを調査し、変更案を提示し、プロジェクトファイルへ編集を適用します。各編集はチャット内にファイルパスと差分とともに表示されます。
6. 編集が反映されると、**Files changed** インジケーターが更新され、エージェントが変更したファイルを確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリに実際の変更を加えます。作業中に Astroコンポーネント、CSS、関連テストなどの既存ファイルを編集します。

この進行中の作業は次の演習でレビューして操作します。

## まとめと次のステップ

このレッスンでは、GitHub Copilot の [custom agents][custom-agents]と、特定タスクや領域に合わせた専門 AI アシスタントを確認しました。custom agents を使うと、チームの専門知識と基準を再利用可能なエージェントに組み込み、特定の作業をより効果的に実行させられます。

次の概念を確認しました。

- custom agentsの定義方法。
- Copilot Chatのエージェントモードで custom agent を使用する方法。

次は、[エージェントの作業を監視し操作][next-lesson]します。変更を発生時にレビューし、同じセッションにライトモード切り替えを追加します。

## リソース

- [Custom agentsについて][custom-agents]
- [IDEで custom agentsを作成する][creating-custom-agents-ide]
- [VS Code の custom agents][custom-agents-vscode]
- [Custom agents configuration][custom-agents-config]
- [awesome-copilot の custom agents][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
