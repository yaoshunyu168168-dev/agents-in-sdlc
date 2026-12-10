---
title: "レッスン 12 - GitHub Pages を使ってサイトをデプロイする"
description: "GitHub Copilot app を使用して Pages ワークフローを構成し、pull request をレビューし、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開し、一般のユーザーが利用できるようにします。Copilot はワークフローの準備とデプロイ手順を案内できますが、変更をレビューし、サイトが公開されていることを確認する責任は学習者にあります。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages のデプロイを構成するよう依頼します。
- マージ前にワークフローと pull request をレビューします。
- デプロイの進捗を確認し、公開サイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が簡単に試せる公開方法が必要です。GitHub Pages を使って単一ファイルのサイトを公開すると、サーバーやランタイム依存関係を追加せずにパブリック URL で利用できます。

## Copilot にデプロイを準備してもらう

> [!WARNING]
> pull request を作成すると、コードのコミットと push が行われる場合があります。このプロンプトを送信する前に、承認設定と移行先リポジトリを確認してください。**すべて承認** が設定されている場合、別の確認プロンプトは表示されないことがあります。

Copilot app の `space-quiz` セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. README が存在しない場合にのみ追加されることを確認します。
2. ワークフローのビルドおよびデプロイ手順、トリガー、権限を含む pull request の変更をレビューします。
3. ワークフローが未マージの pull request ではなく、デフォルトブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要な pull request チェックがすべて成功するまで待機します。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みの pull request のマージ、リポジトリの Pages 設定変更、サイト公開をエージェントに承認します。レビューを完了し、リポジトリと pull request を確認した後にのみ送信してください。承認設定によっては、追加の確認なしでこれらの操作が実行される場合があります。

`<PR_NUMBER>` を、レビューした pull request の番号に置き換えて、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz pull request、Build website、Upload artifact、Deploy to Pages の各ステップを含む GitHub Actions の Deploy website 実行成功画面、公開された yourname.github.io/space-quiz/ の 3 段階を示す図](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行を追跡し、成功するまで確認します。
2. エージェントが報告した URL を開き、Space Quiz が読み込まれることを確認します。

Pages の有効化またはマージができない場合は、エージェントの指示に従って必要な操作を行います。デプロイが成功し、公開サイトが読み込まれるまで、タスクは完了したものとして扱わないでください。

## まとめと次のステップ

Space Quiz を公開サイトとして利用できるようになり、エージェントの報告だけでなく実際のデプロイを確認しました。続けて、[レッスン 13: レビューと次のステップ][next-lesson] に進みます。

[next-lesson]: ../13-review/
