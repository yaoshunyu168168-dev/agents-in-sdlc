---
title: "演習 3 - custom agents"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agentsとは

GitHub Copilot の [Custom agents][custom-agents-concept]を使うと、開発ワークフロー内の特定タスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルとしてエージェントを定義すると、特定の作業をより効果的に実行するための明確な instruction、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に与えられます。[WCAG][wcag] に準拠するアクセシビリティエージェント、安全なコーディングを実践するセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなど、チームの専門知識を再利用可能なエージェントに組み込めます。

custom agent は、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには最低限 `name` と `description` を含む YAML frontmatter があり、その後にエージェントの動作、専門知識、instruction を定義する Markdown プロンプトを記述します。

### Custom agentsと agent skillsの比較

custom agentsと [agent skills][agent-skills-concept]には一部重なる部分があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。分け方は、**custom agent** は作業者、**skills** はツール、という理解が明確です。

custom agent は独自のコンテキストウィンドウを持ち、作業の一環として skills やほかのエージェントのオーケストレーションを行います。このラボでは、アクセシビリティ custom agent がアクセシビリティガイドラインに照らしてサイトをレビューおよび更新します。その過程で pull request ワークフローの skill やテストを実行・管理する skill を呼び出す場合があります。

> [!NOTE]
> Custom agent を作成する唯一の正解はありません。AI と同様、環境やシナリオに合う方法をテストと反復で見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、custom agentについて次を確認します。

- custom agent の定義方法。
- custom agent にタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにすることを目標にしています。最近のフィードバックでは、テキストと背景のコントラストが不足しているため、現在のダークテーマを読みづらいと感じるユーザーがいることが明らかになりました。このアクセシビリティ課題に対応するため、デザインチームはオン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。custom agent を使って機能を生成します。

## アクセシビリティ custom agent を確認する

アクセシビリティ向けの custom agent がすでに作成されています。Copilot をどのようにガイドするか理解するため、内容を確認します。

Codespace に戻り、アクセシビリティ custom agent ファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> custom agentには、`name` と `description` を含む frontmatter が必須です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトを生成する際の主な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴とミスの一覧。

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作するための中心的な場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加のガイドラインを与えたり方向を修正できます。ハイコントラストモードを作成するタスクを割り当てて開始しましょう。

1. リポジトリに移動します。
2. **issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して新しい Issue を作成します。
5. **Title** を `Add high contrast mode to website` に設定します。
6. **Description** を次に設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。
9. custom agents一覧から **Accessibility agent** を選択します。

    ![custom agentと Accessibility が強調された cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを実行します。

## まとめと次のステップ

このレッスンでは、特定タスクや領域に合わせた専門 AI アシスタントである GitHub Copilot の [custom agents][custom-agents]を確認しました。custom agentsを使うと、チームの専門知識と基準を再利用可能なエージェントに組み込み、特定の作業をより効果的に実行させられます。

次の概念を確認しました。

- custom agentsの定義方法。
- custom agentにタスクを割り当てる方法。

Copilot がハイコントラストモードの実装を進めている間、mission controlから [エージェントセッションの監視と操作][next-lesson]に進みます。

## リソース

- [Custom agentsについて][custom-agents]
- [Organizationで custom agentsを使用する準備][org-custom-agents]
- [Enterpriseで custom agentsを使用する準備][enterprise-custom-agents]

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
