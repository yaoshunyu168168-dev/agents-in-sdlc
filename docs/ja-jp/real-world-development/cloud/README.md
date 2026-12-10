---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilot がクラウドで非同期に作業できます。GitHub 上で作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を行い、pull request を作成します。学習者はその間、ほかの作業に集中できます。

演習を通して、cloud agent が従う custom instructions を追加し、GitHub Issue を割り当てて実装を任せます。custom agent を使ってアプローチを調整し、agents ダッシュボードでセッションを監視・操作し、最後に pull request をレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. Custom instructions][ex1] | コンテキスト | cloud agent が従う custom instructions を追加する |
| [2. Cloud Agent][ex2] | 非同期エージェント | Issue を Copilot cloud agent に割り当てる |
| [3. Custom Agents][ex3] | 専門エージェント | custom agent を確認して使用する |
| [4. Managing Agents][ex4] | モニタリング | エージェントセッションを監視し操作する |
| [5. Iterating][ex5] | レビュー | PR をレビューし、Copilot の作業を反復改善し、次のステップを選択する |

## 前提条件

ワークショップに参加する前に、次を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランが設定された GitHub アカウント
- [ ] 自分のアカウントまたは organization で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランを持っていませんか。認証済みの学生は、[GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれています。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除くすべてのプランが対象です。Copilot Business または Enterprise の場合は、管理者が organization で有効にする必要があります。

> [!NOTE]
> このワークショップでは MCP を扱いません。Copilot で MCP サーバーを使う方法については、[CLI ワークショップ](../cli/) または [VS Code ワークショップ](../vscode/) を参照してください。

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
