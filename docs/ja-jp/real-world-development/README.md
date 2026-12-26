---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成版アプリケーション、共有バックログを使用して、ソフトウェア開発ライフサイクル全体でGitHub Copilotを活用します。計画、コード作成、動作テスト、プルリクエストのレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

ボードゲーム向けクラウドファンディングを開発者テーマで提供する架空の企業、Tailspin Toysの新しい開発者になったつもりで作業します。チームのバックログはGitHub Issueとして登録済みで、フィルターやページネーションなどの機能追加に加えて、アクセシビリティやコーディング規約などの品質改善項目も含まれています。

## 環境を選択する

GitHub Copilotは、作業場所に関係なく利用できます。使用したい環境に合わせて、構築方法に適したワークショップを選択してください。各ワークショップは独自のセットアップから始まり、共通のTailspin Toysシナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Planモード、Autopilotモード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを扱います。

### [GitHub Copilot app][app]

デスクトップアプリで並列エージェントセッションを実行し、セッションモードを切り替え、キャンバスで共同作業を行い、GitHub Issueとプルリクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issueを非同期エージェントに割り当て、作業を案内し、進捗を監視し、エージェントが作成するプルリクエストを確認します。

### [Visual Studio Code][vscode]

Visual Studio CodeとGitHub CodespacesでGitHub Copilotを使用します。エディターを離れることなく、Copilot Chatのエージェントモード、MCPサーバー、カスタムエージェントを使います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
