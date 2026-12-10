---
title: "実開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完全なアプリケーション、共有バックログを使用して、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。計画、コード作成、動作テスト、pull request のレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

ボードゲームをクラウドファンディングで支援する架空の会社「Tailspin Toys」の新しい開発者として作業します。チームのバックログは GitHub Issue として登録済みで、フィルタリングやページネーションなどの機能追加や、アクセシビリティ、コーディング規約などの品質改善を取り組むことができます。

## 環境を選択する

GitHub Copilot は作業場所を問わず利用できます。利用方法に合った環境を選択してください。各ワークショップは専用のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モード、Autopilot モード、instruction、skills、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを扱います。

### [GitHub Copilot app][app]

エージェントセッションを並行実行し、セッションモードを切り替え、キャンバスで共同作業し、GitHub Issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業をガイドし、進捗を監視し、エージェントが作成した pull request をレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れることなく、Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを活用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
